# proc pid statm

## 源码

```c
int proc_pid_statm(struct seq_file *m, struct pid_namespace *ns,
			struct pid *pid, struct task_struct *task) {
    unsigned long size = 0, resident = 0, shared = 0, text = 0, data = 0;
    struct mm_struct *mm = get_task_mm(task);
    if (mm) {
		size = task_statm(mm, &shared, &text, &data, &resident);
		mmput(mm);
	}
    seq_printf(m, "%lu %lu %lu %lu 0 %lu 0\n",
			size, resident, shared, text, data);
    return 0;
}
```

### get_task_mm

```c
struct mm_struct *get_task_mm(struct task_struct *task) {
    struct mm_struct *mm;
    mm = task->mm;
    return mm;
}
```

### task_statm

```c
unsigned long task_statm(struct mm_struct *mm,
			 unsigned long *shared, unsigned long *text,
			 unsigned long *data, unsigned long *resident) {
    // 所谓的共享内存，就是内存和文件产生映射的部分。
    *shared = get_mm_counter(mm, MM_FILEPAGES);
    // text 是代码段
    *text = (PAGE_ALIGN(mm->end_code) - (mm->start_code & PAGE_MASK))
								>> PAGE_SHIFT;
    // data 是数据段. 总的虚拟内存去掉共享的部分，剩下的就是数据部分了。
    *data = mm->total_vm - mm->shared_vm;
    // 物理内存占用就是：共享内存+匿名内存页的部分
    *resident = *shared + get_mm_counter(mm, MM_ANONPAGES);
    return mm->total_vm;
}
```

### get_mm_counter

```c
enum {
	MM_FILEPAGES,
	MM_ANONPAGES,
	MM_SWAPENTS,
	NR_MM_COUNTERS
};

static inline unsigned long get_mm_counter(struct mm_struct *mm, int member) {
	return mm->rss_stat.count[member];
}
```

## mm_struct 中各种值的赋值

### total_vm

```c

```