# semaphore

## 结构定义

```c
struct semaphore {
    // 自旋锁
	spinlock_t		lock;
    // 信号量
	unsigned int		count;
    // 等待列表
	struct list_head	wait_list;
};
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
struct spinlock {
    struct raw_spinlock {
        struct arch_spinlock {
            unsigned int slock;
        } raw_lock;
    } rlock;
} spinlock_t;
```

## 初始化

```c
struct lock_class_key { };
static inline void sema_init(struct semaphore *sem, int val) {
    // 一个空的结构体
	static struct lock_class_key __key;
//	*sem = (struct semaphore) __SEMAPHORE_INITIALIZER(*sem, val);
    *sem = (struct semaphore) {
        .lock = (spinlock_t){{ 
            .rlock = {
                .raw_lock = {0},
            } 
        }},
        .count = val, 
        .wait_list = {
                // next
                &((*sem).wait_list),
                //prev 
                &((*sem).wait_list)
        },
    }
//	lockdep_init_map(&sem->lock.dep_map, "semaphore->lock", &__key, 0);
    do {
        (void)("semaphore->lock");
        (void)(&__key);
    } while (0)
}
```

## down

```c
void down(struct semaphore *sem) {
	unsigned long flags;
//	spin_lock_irqsave(&sem->lock, flags);
    do {
        do {
            ({
                unsigned long __dummy;
                typeof(flags) __dummy2;
                (void)(&__dummy == &__dummy2);
                1;
            });
            flags = _raw_spin_lock_irqsave(spinlock_check(&sem->lock));
        } while (0);
    } while (0)
	if (likely(sem->count > 0))
		sem->count--;
	else
		__down(sem);
	spin_unlock_irqrestore(&sem->lock, flags);
}
```

```c
static inline unsigned long __raw_spin_lock_irqsave(raw_spinlock_t *lock) {
	unsigned long flags;
//	local_irq_save(flags);
    do {
      do {
        ({
          unsigned long __dummy;
          typeof(flags) __dummy2;
          (void)(&__dummy == &__dummy2);
          1;
        });
        flags = arch_local_irq_save();
      } while (0);
      do {
      } while (0);
    } while (0)
//	preempt_disable();
    do {
    } while (0)
//	spin_acquire(&lock->dep_map, 0, 0, _RET_IP_);
    do {
    } while (0)
	/*
	 * On lockdep we dont want the hand-coded irq-enable of
	 * do_raw_spin_lock_flags() code, because lockdep assumes
	 * that interrupts are not re-enabled during lock-acquire:
	 */
	do_raw_spin_lock_flags(lock, &flags);
	return flags;
}
```

```c
static inline unsigned long arch_local_irq_save(void) {
//    unsigned long flags = arch_local_save_flags();
    unsigned long flags;
	/*
	 * "=rm" is safe here, because "pop" adjusts the stack before
	 * it evaluates its effective address -- this is part of the
	 * documented behavior of the "pop" instruction.
	 */
	asm volatile("# __raw_save_flags\n\t"
		     "pushf ; pop %0"
		     : "=rm" (flags)
		     : /* no input */
		     : "memory");
//    arch_local_irq_disable();
    // 关中断
    asm volatile("cli": : :"memory");
	return flags;
}
```

```c
static inline void do_raw_spin_lock_flags(raw_spinlock_t *lock, unsigned long *flags) __acquires(lock) {
//	__acquire(lock);
    (void)0;
//	arch_spin_lock_flags(&lock->raw_lock, *flags);
    short inc = 0x0100;
	asm volatile (
//		LOCK_PREFIX "xaddw %w0, %1\n"
        "lock; xaddw %w0, %1\n"
		"1:\t"
		"cmpb %h0, %b0\n\t"
		"je 2f\n\t"
		"rep ; nop\n\t"
		"movb %1, %b0\n\t"
		/* don't need lfence here, because loads are in-order */
		"jmp 1b\n"
		"2:"
		: "+Q" (inc), "+m" (lock->slock)
		:
		: "memory", "cc");
    /**
     * lock; xaddw 0x0100， lock->slock
     * 1:
     * cmpb 0x0100, 0x0100
     * je 2f
     * rep ; nop
     * movb lock->slock, 0x0100
     * jmp 1b
     * 2:
     */
}
```