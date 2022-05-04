# top second line

## 完整日志

```text
top - 10:49:30 up 4 days, 13:08,  1 user,  load average: 0.10, 0.28, 0.20
任务: 306 total,   1 running, 304 sleeping,   0 stopped,   1 zombie
%Cpu(s):  3.5 us,  1.4 sy,  0.0 ni, 95.1 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :  15897.9 total,    235.3 free,   8007.0 used,   7655.7 buff/cache
MiB Swap:   2048.0 total,   1687.5 free,    360.5 used.   7403.8 avail Mem 

 进程号 USER      PR  NI    VIRT    RES    SHR    %CPU  %MEM     TIME+ COMMAND                                                                                              
 446465 ceragon   20   0   11.7g   5.1g 535188 S  25.0  33.0  38:23.92 ld-linux-x86-64                                                                                      
 517659 ceragon   20   0   15112   3984   3204 R  12.5   0.0   0:00.02 top                                                                                                  
    452 root     -51   0       0      0      0 S   6.2   0.0   0:52.38 irq/168-iwlwifi                                                                                      
 328018 ceragon   20   0   11.7g   2.4g 465028 S   6.2  15.2  69:05.34 ld-linux-x86-64                                                                                      
      1 root      20   0  169256  11512   6604 S   0.0   0.1   0:09.36 systemd                                                                                              
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.09 kthreadd                                                                                             
      3 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 rcu_gp                                                                                               
      4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 rcu_par_gp
```

## 信息概览

```text
任务: 306 total,   1 running, 304 sleeping,   0 stopped,   1 zombie
```

## 调用链

```c
int main (int dont_care_argc, char **argv) {
    for (;;) {
        frame_make();
    }
}
```
```c
static void frame_make (void) {
    if (Pseudo_row == PROC_XTRA) {
        procs_refresh();
    }
}
```

## 进程信息刷新

```c

static void procs_refresh (void) {
    static proc_t **private_ppt;
    PROCTAB* PT;
    proc_t *(*read_something)(PROCTAB*, proc_t *);
    procs_hlp(NULL);
    PT = openproc(Frames_libflags, Monpids
    read_something = Thread_mode ? readeither : readproc;
    for (;;) {
        if (!(ptask = read_something(PT, private_ppt[n_used]))) break;
        procs_hlp((private_ppt[n_used] = ptask));  // tally this proc_t
    }
}
```