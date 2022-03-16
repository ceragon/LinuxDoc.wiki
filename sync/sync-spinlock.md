# spinlock

## 自旋互斥锁

### 结构体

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

### lock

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

### unlock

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

## 自旋读写锁

### 结构体

```c
typedef struct {
	arch_rwlock_t raw_lock;
    
} rwlock_t;
```

```c
typedef struct {
    
} arch_rwlock_t;
```

### read lock

```c
void __lockfunc _raw_read_lock(rwlock_t *lock) {
//	__raw_read_lock(lock);
//    preempt_disable();
//    rwlock_acquire_read(&lock->dep_map, 0, 0, _RET_IP_);
    
//    LOCK_CONTENDED(lock, do_raw_read_trylock, do_raw_read_lock);
//    do_raw_read_lock(rwlock);
    arch_read_lock(&(lock)->raw_lock);
}
```

```c
static inline void arch_read_lock(arch_rwlock_t *rw) {
	asm volatile(LOCK_PREFIX " subl $1,(%0)\n\t"
		     "jns 1f\n"
		     "call __read_lock_failed\n\t"
		     "1:\n"
		     :
             :LOCK_PTR_REG (rw)  // "D" (rw)
             : "memory");
}
```

%rdi 中存储了 *rw

```c
ENTRY(__read_lock_failed)
	CFI_STARTPROC
	LOCK_PREFIX
	incl (%rdi)
1:	rep
	nop
	cmpl $1,(%rdi)
	js 1b
	LOCK_PREFIX
	decl (%rdi)
	js __read_lock_failed
	ret
	CFI_ENDPROC
END(__read_lock_failed)
```
