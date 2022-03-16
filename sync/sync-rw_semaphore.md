# rw_semaphore

## 结构体

```c
struct rw_semaphore {
	long			count;
	spinlock_t		wait_lock;
	struct list_head	wait_list;
};
```

## 初始化

```c
void __init_rwsem(struct rw_semaphore *sem, const char *name, struct lock_class_key *key) {
//    sem->count = RWSEM_UNLOCKED_VALUE;
    sem->count = 0x00000000L;
//    spin_lock_init(&sem->wait_lock);
    do {
//        spinlock_check(&sem->wait_lock);
        &lock->rlock;
        do { 
            *(&(&sem->wait_lock)->rlock) = (raw_spinlock_t) {
                .raw_lock={0},
            }; 
        } while (0);
    } while (0);
    // wait_list 初始化    
    INIT_LIST_HEAD(&sem->wait_list);
}
```

```c
static inline void INIT_LIST_HEAD(struct list_head *list) {
	list->next = list;
	list->prev = list;
}
```

## read lock

```c
void __sched down_read(struct rw_semaphore *sem) {
//	might_sleep();
//	rwsem_acquire_read(&sem->dep_map, 0, 0, _RET_IP_);

//	LOCK_CONTENDED(sem, __down_read_trylock, __down_read);
//    __down_read(sem)
    asm volatile("# beginning down_read\n\t"
//		     LOCK_PREFIX _ASM_INC "(%1)\n\t"
                "lock;" "incq (%1) \n\t"
		     /* adds 0x00000001 */
		     "  jns        1f\n"
		     "  call call_rwsem_down_read_failed\n"
		     "1:\n\t"
		     "# ending down_read\n\t"
		     : "+m" (sem->count)
		     : "a" (sem)
		     : "memory", "cc");
}
```