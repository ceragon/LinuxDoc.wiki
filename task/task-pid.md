# task pid

## 结构体

```c
struct upid {
    /* Try to keep pid_chain in the same cacheline as nr for find_vpid */
    int nr;
    struct pid_namespace *ns;
    // 
    struct hlist_node pid_chain;
};
```

```c
struct pid
{
    atomic_t count;
    unsigned int level;
    /* lists of tasks that use this pid */
    struct hlist_head tasks[PIDTYPE_MAX];
    struct rcu_head rcu;
    struct upid numbers[1];
};
```

```c
enum pid_type
{
    PIDTYPE_PID,
    PIDTYPE_PGID,
    PIDTYPE_SID,
    PIDTYPE_MAX
};
```

```c
struct task_struct {
	struct pid_link pids[PIDTYPE_MAX];
};
```

```c
struct pid_link
{
	struct hlist_node node;
	struct pid *pid;
};
```

## 关于 pid->numbers

- number[0]: 表示 0 号命令空间对应的 upid
- number[1]: 表示 1 号命令空间对应的 upid

number数组的具体长度取决于 pid->level 的值

## 根据 task_struct 获取 pid

```c
pid_t __task_pid_nr_ns(struct task_struct *task, enum pid_type type,
			struct pid_namespace *ns) {
    pid_t nr = 0;

    rcu_read_lock();
    if (!ns)
        // 先得拿到进程对应的 ns
        ns = current->nsproxy->pid_ns;
    if (likely(pid_alive(task))) { // task 的 pid 大概率存在
        if (type != PIDTYPE_PID)
            // 因为其他两个值需要从 leader 获取
            task = task->group_leader;
        // 调用下面的方法获取 pid
        nr = pid_nr_ns(task->pids[type].pid, ns);
    }
    rcu_read_unlock();
    return nr;
}
```

```c
pid_t pid_nr_ns(struct pid *pid, struct pid_namespace *ns) {
    struct upid *upid;
    pid_t nr = 0;
    // pid 不为空， 且指定的 ns 的level 不能大于 pid 设置的 level
    if (pid && ns->level <= pid->level) {
        // level 是从 0 开始
        upid = &pid->numbers[ns->level];
        if (upid->ns == ns)
            // 找到了指定的 ns
            nr = upid->nr;
    }
    return nr;
}
```

## 关于 pid -> tasks

pid -> tasks 的数组大小是3，且每个元素对应的是 task_struct -> pids -> node 这个值。通过这个 node 又可以反查出 task_struct。

- tasks[0] = pid 对应的进程
- tasks[1] = 进程组对应的进程
- tasks[2] = session id 对应的进程

## 根据 pid 获取 task_struct

```c
struct task_struct *get_pid_task(struct pid *pid, enum pid_type type)
{
	struct task_struct *result;
	rcu_read_lock();
    // 尝试查找 task
	result = pid_task(pid, type);
	if (result)
        // 使用次数 +1
		get_task_struct(result);
	rcu_read_unlock();
	return result;
}
```

```c
struct task_struct *pid_task(struct pid *pid, enum pid_type type)
{
	struct task_struct *result = NULL;
	if (pid) {
		struct hlist_node *first;
        // 其实就是获取第一个 tasks[type] 的头元素
		first = rcu_dereference_check(hlist_first_rcu(&pid->tasks[type]),
					      rcu_read_lock_held() ||
					      lockdep_tasklist_lock_is_held());
		if (first)
			result = hlist_entry(first, struct task_struct, pids[(type)].node);
	}
	return result;
}
```

## 根据 pid 值和命名空间，查找 pid 实例

```c
struct pid *find_pid_ns(int nr, struct pid_namespace *ns) {
    struct hlist_node *elem;
    struct upid *pnr;

//    hlist_for_each_entry_rcu(pnr, elem,
//                             &pid_hash[pid_hashfn(nr, ns)], pid_chain)
    for (elem = hlist_first_rcu(head); elem 
            && elem -> next && pnr = hlist_entry(elem, upid, pid_chain);
            elem = hlist_next_rcu(elem)) {
        if (pnr->nr == nr && pnr->ns == ns)
            return container_of(pnr, struct pid, numbers[ns->level]);    
    }

    return NULL;
}
```