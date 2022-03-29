# pthread mutex

## 结构体

```c
typedef union
{
    struct __pthread_mutex_s __data;
    char __size[__SIZEOF_PTHREAD_MUTEX_T];
    long int __align;
} pthread_mutex_t;
```

```c
struct __pthread_mutex_s
{
    int __lock;
    unsigned int __count;
    int __owner;
    unsigned int __nusers;
    int __kind;
    short __spins;
    short __elision;
    __pthread_list_t __list;
};
```

```c
typedef struct __pthread_internal_list
{
    struct __pthread_internal_list *__prev;
    struct __pthread_internal_list *__next;
} __pthread_list_t;
```

## lock

```c
int
PTHREAD_MUTEX_LOCK(pthread_mutex_t *mutex) {
    /* See concurrency notes regarding mutex type which is loaded from __kind
       in struct __pthread_mutex_s in sysdeps/nptl/bits/thread-shared-types.h.  */
//    unsigned int type = PTHREAD_MUTEX_TYPE_ELISION (mutex);
    unsigned int type = atomic_load_relaxed(&(mutex->__data.__kind)) & (127 | PTHREAD_MUTEX_ELISION_NP));
//    LIBC_PROBE (mutex_entry, 1, mutex);

    if (__builtin_expect(type & ~(PTHREAD_MUTEX_KIND_MASK_NP
                                  | PTHREAD_MUTEX_ELISION_FLAGS_NP), 0))
        return __pthread_mutex_lock_full(mutex);

    if (__glibc_likely (type == PTHREAD_MUTEX_TIMED_NP)) {
        FORCE_ELISION (mutex, goto elision);
    simple:
        /* Normal mutex.  */
        LLL_MUTEX_LOCK_OPTIMIZED (mutex);
    }
#if ENABLE_ELISION_SUPPORT
    else if (__glibc_likely (type == PTHREAD_MUTEX_TIMED_ELISION_NP)) {
        elision:
        __attribute__((unused))
        /* This case can never happen on a system without elision,
           as the mutex type initialization functions will not
       allow to set the elision flags.  */
        /* Don't record owner or users for elision case.  This is a
           tail call.  */
        return LLL_MUTEX_LOCK_ELISION (mutex);
    }
#endif
    else if (__builtin_expect(PTHREAD_MUTEX_TYPE (mutex)
                              == PTHREAD_MUTEX_RECURSIVE_NP, 1)) {
        /* Recursive mutex.  */
        pid_t id = THREAD_GETMEM (THREAD_SELF, tid);

        /* Check whether we already hold the mutex.  */
        if (mutex->__data.__owner == id) {
            /* Just bump the counter.  */
            if (__glibc_unlikely (mutex->__data.__count + 1 == 0))
                /* Overflow of the counter.  */
                return EAGAIN;

            ++mutex->__data.__count;

            return 0;
        }

        /* We have to get the mutex.  */
        LLL_MUTEX_LOCK_OPTIMIZED (mutex);

        assert (mutex->__data.__owner == 0);
        mutex->__data.__count = 1;
    } else if (__builtin_expect(PTHREAD_MUTEX_TYPE (mutex)
                                == PTHREAD_MUTEX_ADAPTIVE_NP, 1)) {
        if (LLL_MUTEX_TRYLOCK (mutex) != 0) {
            int cnt = 0;
            int max_cnt = MIN (max_adaptive_count(),
                               mutex->__data.__spins * 2 + 10);
            do {
                if (cnt++ >= max_cnt) {
                    LLL_MUTEX_LOCK (mutex);
                    break;
                }
                atomic_spin_nop ();
            } while (LLL_MUTEX_READ_LOCK (mutex) != 0
                     || LLL_MUTEX_TRYLOCK (mutex) != 0);

            mutex->__data.__spins += (cnt - mutex->__data.__spins) / 8;
        }
        assert (mutex->__data.__owner == 0);
    } else {
        pid_t id = THREAD_GETMEM (THREAD_SELF, tid);
        assert (PTHREAD_MUTEX_TYPE(mutex) == PTHREAD_MUTEX_ERRORCHECK_NP);
        /* Check whether we already hold the mutex.  */
        if (__glibc_unlikely (mutex->__data.__owner == id))
            return EDEADLK;
        goto simple;
    }

    pid_t id = THREAD_GETMEM (THREAD_SELF, tid);

    /* Record the ownership.  */
    mutex->__data.__owner = id;
#ifndef NO_INCR
    ++mutex->__data.__nusers;
#endif

    LIBC_PROBE (mutex_acquired, 1, mutex);

    return 0;
}
```