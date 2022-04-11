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

```c
typedef union
{
    char __size[__SIZEOF_PTHREAD_MUTEXATTR_T];
    int __align;
} pthread_mutexattr_t;
```

```c
struct pthread_mutexattr
{
    int mutexkind;
};
```

## init

```c

static const struct pthread_mutexattr default_mutexattr =
{
    .mutexkind = PTHREAD_MUTEX_NORMAL
};

// mutex 初始化后通过 mutex 指针返回锁对象，mutexattr 用于配置 mutex 的属性
int __pthread_mutex_init (pthread_mutex_t *mutex, const pthread_mutexattr_t *mutexattr) {
    const struct pthread_mutexattr *imutexattr;
    // 如果没有传入 mutexattr 参数，使用默认参数。默认是 PTHREAD_MUTEX_NORMAL 类型
    imutexattr = ((const struct pthread_mutexattr *) mutexattr ?: &default_mutexattr);
    // 把 mutex 的所有值就变为 0 值
    memset (mutex, '\0', __SIZEOF_PTHREAD_MUTEX_T);
    //  PTHREAD_MUTEXATTR_FLAG_BITS = 1111_0000_1111_1111_1111_0000_0000_0000
    // ~PTHREAD_MUTEXATTR_FLAG_BITS = 0000_1111_0000_0000_0000_1111_1111_1111
    // PTHREAD_MUTEX_NORMAL 对应的类型是 0
    int mutex_kind = imutexattr->mutexkind & ~PTHREAD_MUTEXATTR_FLAG_BITS;
    // PTHREAD_MUTEXATTR_FLAG_ROBUST = 0100_0000_0000_0000_0000_0000_0000_0000
    if ((imutexattr->mutexkind & PTHREAD_MUTEXATTR_FLAG_ROBUST) != 0) {
        // PTHREAD_MUTEX_ROBUST_NORMAL_NP = 1_0000
        mutex_kind |= PTHREAD_MUTEX_ROBUST_NORMAL_NP;
    }
    // 和上面很类似，都是在处理 mutex_kind 应该是什么值
//    switch (imutexattr->mutexkind & PTHREAD_MUTEXATTR_PROTOCOL_MASK) {
//        case PTHREAD_PRIO_INHERIT << PTHREAD_MUTEXATTR_PROTOCOL_SHIFT:
//            mutex_kind |= PTHREAD_MUTEX_PRIO_INHERIT_NP;
//            break;
//
//        case PTHREAD_PRIO_PROTECT << PTHREAD_MUTEXATTR_PROTOCOL_SHIFT:
//            mutex_kind |= PTHREAD_MUTEX_PRIO_PROTECT_NP;
//
//            int ceiling = (imutexattr->mutexkind
//                           & PTHREAD_MUTEXATTR_PRIO_CEILING_MASK)
//                    >> PTHREAD_MUTEXATTR_PRIO_CEILING_SHIFT;
//            if (!ceiling) {
//                if (atomic_load_relaxed (&__sched_fifo_min_prio) == -1)
//                    __init_sched_fifo_prio();
//                if (ceiling < atomic_load_relaxed (&__sched_fifo_min_prio))
//                    ceiling = atomic_load_relaxed (&__sched_fifo_min_prio);
//            }
//            mutex->__data.__lock = ceiling << PTHREAD_MUTEX_PRIO_CEILING_SHIFT;
//            break;
//        default:
//            break;
//    }
//    if ((imutexattr->mutexkind & (PTHREAD_MUTEXATTR_FLAG_PSHARED
//                                  | PTHREAD_MUTEXATTR_FLAG_ROBUST)) != 0)
//        mutex_kind |= PTHREAD_MUTEX_PSHARED_BIT;
    // 修改 mutex 对应的 __kind 值
    atomic_store_relaxed (&(mutex->__data.__kind), mutex_kind);
    /* Default values: mutex not used yet.  */
    // mutex->__count = 0;	already done by memset
    // mutex->__owner = 0;	already done by memset
    // mutex->__nusers = 0;	already done by memset
    // mutex->__spins = 0;	already done by memset
    // mutex->__next = NULL;	already done by memset
    // 宏对应的是空实现
//    LIBC_PROBE (mutex_init, 1, mutex);
}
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