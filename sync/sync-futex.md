# futex

## 说明

- futex() 系统调用提供了一种等待某个条件成立的方法。
- 它通常用作共享内存同步上下文中的阻塞构造。
- 使用 futex 时，大多数同步操作都是在用户空间中执行的。
- 用户空间程序仅在程序可能必须阻塞更长的时间直到条件变为真时才使用 futex() 系统调用。
- 其他 futex() 操作可用于唤醒任何等待特定条件的进程或线程。
- futex 是一个 32 位的值——下面称为 futex 字——它的地址被提供给 futex() 系统调用。
- （Futex 在所有平台上都是 32 位大小，包括 64 位系统。）所有 futex 操作都受此值控制。
- 为了在进程之间共享 futex，将 futex 放置在共享内存区域中，使用（例如）mmap(2) 或 shmat(2) 创建。
- （因此，futex 字在不同进程中可能有不同的虚拟地址，但这些地址都指向物理内存中的同一位置。）
- 在多线程程序中，将 futex 字放在所有线程共享的全局变量中就足够了.
- 当执行请求阻塞线程的 futex 操作时，仅当 futex 字具有调用线程提供的值（作为 futex() 调用的参数之一）作为 futex 字的预期值时，内核才会阻塞.
- futex 字的值的加载、该值与预期值的比较以及实际的阻塞将自动发生，并且将相对于其他线程在同一个 futex 字上执行的并发操作完全排序。
- 因此，futex 字用于连接用户空间的同步和内核的阻塞实现。
- 类似于可能更改共享内存的原子比较和交换操作，通过 futex 阻塞是原子比较和阻塞操作。
- futexes 的一种用途是实现锁。锁的状态（即获得或未获得）可以表示为共享内存中的原子访问标志。
- 在无竞争的情况下，线程可以使用原子指令访问或修改锁定状态，例如使用原子比较和交换指令将其从未获取原子地更改为已获取。
- （这些指令完全在用户模式下执行，内核不维护有关锁状态的信息。）
- 另一方面，一个线程可能无法获取锁，因为它已经被另一个线程获取。
- 然后它可以将锁的标志作为 futex 字和表示获取状态的值作为预期值传递给 futex() 等待操作。
- 当且仅当锁仍被获取时（即 futex 字中的值仍与“获取状态”匹配），此 futex() 操作才会阻塞。
- 释放锁时，线程必须首先将锁状态重置为未获取，然后执行 futex 操作，唤醒在用作 futex 字的锁定标志上阻塞的线程（这可以进一步优化以避免不必要的唤醒）。
- 有关如何使用 futex 的更多详细信息，请参阅 futex(7)。
- 除了基本的等待和唤醒 futex 功能外，还有更多 futex 操作旨在支持更复杂的用例。
- 请注意，使用 futex 不需要显式初始化或销毁；内核维护一个 futex（即内核内部实现工件），仅当下面描述的 FUTEX_WAIT 等操作正在对特定 futex 字执行时。

## 系统调用

```c
SYSCALL_DEFINE6(futex, u32 __user *, uaddr, int, op, u32, val,
		struct timespec __user *, utime, u32 __user *, uaddr2,
		u32, val3)
{
    // 省略
    return do_futex(uaddr, op, val, tp, uaddr2, val2, val3);
}
```

```c
long do_futex(u32 __user *uaddr, int op, u32 val, ktime_t *timeout,
		u32 __user *uaddr2, u32 val2, u32 val3)
{
    switch (cmd) {
        case FUTEX_WAIT:
            // 
            break;
        case FUTEX_WAKE:
            // 
            break;
    }
}
```

## wait

```c
static int futex_wait(u32 __user *uaddr, unsigned int flags, u32 val,
		      ktime_t *abs_time, u32 bitset)
{
retry:
    ret = futex_wait_setup(uaddr, val, flags, &q, &hb);
    if (ret) // ret == 0 才表示成功
		goto out;
    futex_wait_queue_me(hb, &q, to);
    ret = 0;
	/* unqueue_me() drops q.key ref */
	if (!unqueue_me(&q))
		goto out;
	ret = -ETIMEDOUT;
	if (to && !to->task)
		goto out;
    if (!signal_pending(current))
		goto retry;
    ret = -ERESTARTSYS;
	if (!abs_time)
		goto out;
    restart = &current_thread_info()->restart_block;
	restart->fn = futex_wait_restart;
	restart->futex.uaddr = uaddr;
	restart->futex.val = val;
	restart->futex.time = abs_time->tv64;
	restart->futex.bitset = bitset;
	restart->futex.flags = flags | FLAGS_HAS_TIMEOUT;

	ret = -ERESTART_RESTARTBLOCK;
out:
	if (to) {
		hrtimer_cancel(&to->timer);
		destroy_hrtimer_on_stack(&to->timer);
	}
	return ret;
}
```

```c
static int futex_wait_setup(u32 __user *uaddr, u32 val, unsigned int flags,
			   struct futex_q *q, struct futex_hash_bucket **hb)
{
retry:
	ret = get_futex_key(uaddr, flags & FLAGS_SHARED, &q->key);
	if (unlikely(ret != 0))
		return ret;
retry_private:
	*hb = queue_lock(q);
	ret = get_futex_value_locked(&uval, uaddr);
	if (ret) {
		queue_unlock(q, *hb);
		ret = get_user(uval, uaddr);
		if (ret)
			goto out;
		if (!(flags & FLAGS_SHARED))
			goto retry_private;
		put_futex_key(&q->key);
		goto retry;
	}

	if (uval != val) {
		queue_unlock(q, *hb);
		ret = -EWOULDBLOCK;
	}

out:
	if (ret)
		put_futex_key(&q->key);
	return ret;    
}
```