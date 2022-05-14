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

#### 栈空间的增长

```c
static int acct_stack_growth(struct vm_area_struct *vma, unsigned long size,
        unsigned long grow) {
    struct mm_struct *mm = vma->vm_mm;
    mm->total_vm += grow;
}
```

#### 分配匿名空间

```c
unsigned long do_brk(unsigned long addr, unsigned long len) {
    struct mm_struct * mm = current->mm;
    mm->total_vm += len >> PAGE_SHIFT;
}
```

#### ELF文件 映射

```c
static unsigned long elf_map(struct file *filep, unsigned long addr,
		struct elf_phdr *eppnt, int prot, int type,
		unsigned long total_size) {
    unsigned long off = eppnt->p_offset - ELF_PAGEOFFSET(eppnt->p_vaddr);
    addr = ELF_PAGESTART(addr);
    size = ELF_PAGEALIGN(size);
    if (total_size) {
        map_addr = do_mmap(filep, addr, total_size, prot, type, off);
    }
    return(map_addr);
}
```

```c
static inline unsigned long do_mmap(struct file *file, unsigned long addr,
        unsigned long len, unsigned long prot,
        unsigned long flag, unsigned long offset) {
    unsigned long ret = -EINVAL;
    ret = do_mmap_pgoff(file, addr, len, prot, flag, offset >> PAGE_SHIFT);
    return ret;
}
```

```c
unsigned long do_mmap_pgoff(struct file *file, unsigned long addr,
			unsigned long len, unsigned long prot,
			unsigned long flags, unsigned long pgoff) {
    unsigned int vm_flags;
    vm_flags = calc_vm_prot_bits(prot) | calc_vm_flag_bits(flags) |
			mm->def_flags | VM_MAYREAD | VM_MAYWRITE | VM_MAYEXEC;
    return mmap_region(file, addr, len, flags, vm_flags, pgoff);
}
```

```c
unsigned long mmap_region(struct file *file, unsigned long addr,
			  unsigned long len, unsigned long flags,
			  unsigned int vm_flags, unsigned long pgoff) {
    mm->total_vm += len >> PAGE_SHIFT;
}
```

### shared_vm

```c
void vm_stat_account(struct mm_struct *mm, unsigned long flags,
						struct file *file, long pages) {
    if (file) {
        mm->shared_vm += pages;
    }
}
```

```c
unsigned long mmap_region(struct file *file, unsigned long addr,
			  unsigned long len, unsigned long flags,
			  unsigned int vm_flags, unsigned long pgoff) {
    struct mm_struct *mm = current->mm;
//    mm->total_vm += len >> PAGE_SHIFT;
    // 调用增加 shared_vm 的逻辑
    vm_stat_account(mm, vm_flags, file, len >> PAGE_SHIFT);
}
```

### rss_stat

```c

```