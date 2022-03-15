# spinlock

## 结构体

```c
typedef struct spinlock {
    union {
        struct raw_spinlock rlock;
    };
} spinlock_t;
```

```c
typedef struct raw_spinlock {
    arch_spinlock_t raw_lock;
} raw_spinlock_t;
```

```c
typedef struct arch_spinlock {
    unsigned int slock;
} arch_spinlock_t;
```

## lock

```c
static inline void spin_lock(spinlock_t *lock){
//  raw_spin_lock(&lock->rlock);
//  _raw_spin_lock(&lock->rlock);
    __raw_spin_lock(lock);
}
```

```c
static inline void __raw_spin_lock(raw_spinlock_t *lock) {
//  preempt_disable();
//  spin_acquire(&lock->dep_map, 0, 0, _RET_IP_);
//  LOCK_CONTENDED(lock, do_raw_spin_trylock, do_raw_spin_lock);
//  do_raw_spin_lock(lock)
//  __acquire(lock);
//    arch_spin_lock(&lock->raw_lock);
//    arch_spin_lock(lock);
//    __ticket_spin_lock(lock);
    short inc = 0x0100;
	asm volatile (
		LOCK_PREFIX "xaddw %w0, %1\n"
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
}
```

## unlock

```c
static inline void spin_unlock(spinlock_t *lock){
//	raw_spin_unlock(&lock->rlock);
    __raw_spin_unlock(lock);
}
```

```c
static inline void __raw_spin_unlock(raw_spinlock_t *lock) {
//	spin_release(&lock->dep_map, 1, _RET_IP_);
//	do_raw_spin_unlock(lock);
    arch_spin_unlock(&lock->raw_lock);
//	__release(lock);
    
//	preempt_enable();
}
```

```c
static __always_inline void arch_spin_unlock(arch_spinlock_t *lock) {
//	__ticket_spin_unlock(lock);
    asm volatile(UNLOCK_LOCK_PREFIX "incb %0"
		     : "+m" (lock->slock)
		     :
		     : "memory", "cc");
}
```