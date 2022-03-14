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
	mutex_clear_owner(lock);

	debug_mutex_init(lock, name, key);
}
```