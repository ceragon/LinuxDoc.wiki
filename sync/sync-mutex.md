# mutex

## 结构体

```c
struct mutex {
    /* 1: unlocked, 0: locked, negative: locked, possible waiters */
	atomic_t		count;
	spinlock_t		wait_lock;
	struct list_head	wait_list;
//    struct thread_info	*owner;
};
```

```c
typedef struct {
	int counter;
} atomic_t;
```

```c
typedef struct spinlock {
    union {
		struct raw_spinlock rlock;
    }
} spinlock_t;

typedef struct raw_spinlock {
    arch_spinlock_t raw_lock;
} raw_spinlock_t;

typedef struct arch_spinlock {
	unsigned int slock;
} arch_spinlock_t;
```

```c
struct list_head {
	struct list_head *next, *prev;
};
```

## 初始化

```c
void __mutex_init(struct mutex *lock, const char *name, struct lock_class_key *key) {
    // 将 count 设为 1
	atomic_set(&lock->count, 1);
//	spin_lock_init(&lock->wait_lock);
    do {
        spinlock_check(&lock->wait_lock);
        do { 
            *(&(&lock->wait_lock)->rlock) = (raw_spinlock_t) {
                .raw_lock={0},
            }; 
        } while (0);
    }
    while (0)
        
	INIT_LIST_HEAD(&lock->wait_list);
        
//	mutex_clear_owner(lock);
    lock->owner = NULL;

	debug_mutex_init(lock, name, key);
}
```

```c
static inline void INIT_LIST_HEAD(struct list_head *list) {
	list->next = list;
	list->prev = list;
}
```

## lock

```c
void __sched mutex_lock(struct mutex *lock) {
    //	might_sleep();
    do { _cond_resched(); } while (0);
	/*
	 * The locking fastpath is the 1->0 transition from
	 * 'unlocked' into 'locked' state.
	 */
//	__mutex_fastpath_lock(&lock->count, __mutex_lock_slowpath);
    do {
        unsigned long dummy;
        ({
            atomic_t *__dummy;
            typeof(&lock->count) __dummy2;
            (void) (&__dummy == &__dummy2);
            1;
        });
        ({
            typeof(
            void(*)
            (atomic_t * ))__tmp = __mutex_lock_slowpath;
            (void) __tmp;
        });
        asm volatile(".section .smp_locks,\"a\"\n" ".balign 4\n" ".long 671f - .\n" ".previous\n" "671:" "\n\t"
                        "lock; "
                        "decl (%%rdi)\n"
                        "jns 1f     \n"
                        "call " "__mutex_lock_slowpath" "\n"
                        "1:"
                        :"=D"(dummy)
                        :"D"(&lock->count)
                        :"rax", "rsi", "rdx", "rcx", "r8", "r9", "r10", "r11", "memory");
    }while (0);
    
//	mutex_set_owner(lock);
    lock->owner = current_thread_info();
}
```

```c
static __used noinline void __sched __mutex_lock_slowpath(atomic_t *lock_count){
//	struct mutex *lock = container_of(lock_count, struct mutex, count);
    struct mutex *lock = ({
        const typeof(((struct mutex *) 0)->count) *__mptr = (lock_count);
        (struct mutex *) ((char *) __mptr - ((size_t) &((struct mutex *) 0)->count));
    });
	__mutex_lock_common(lock, TASK_UNINTERRUPTIBLE, 0, _RET_IP_);
}
```

## unlock

```c
void __sched mutex_unlock(struct mutex *lock) {
	/*
	 * The unlocking fastpath is the 0->1 transition from 'locked'
	 * into 'unlocked' state:
	 */
#ifndef CONFIG_DEBUG_MUTEXES
	/*
	 * When debugging is enabled we must not clear the owner before time,
	 * the slow path will always be taken, and that clears the owner field
	 * after verifying that it was indeed current.
	 */
//	mutex_clear_owner(lock);
    lock->owner = NULL;
#endif
//	__mutex_fastpath_unlock(&lock->count, __mutex_unlock_slowpath);
    do {
        unsigned long dummy;
        ({
            atomic_t *__dummy;
            typeof(&lock->count) __dummy2;
            (void) (&__dummy == &__dummy2);
            1;
        });
        ({
            typeof(
            void(*)
            (atomic_t * ))__tmp = __mutex_unlock_slowpath;
            (void) __tmp;
        });
        asm volatile(".section .smp_locks,\"a\"\n" ".balign 4\n" ".long 671f - .\n" ".previous\n" "671:" "\n\t"
                     "lock; "
                     "incl (%%rdi)\n"
                     "jg 1f\n"
                     "call " "__mutex_unlock_slowpath" "\n"
                     "1:"
                     :"=D"(dummy)
                     :"D"(&lock->count)
                     :"rax", "rsi", "rdx", "rcx", "r8", "r9", "r10", "r11", "memory");
    }while (0);
}
```