# top fifth line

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

## 信息显示

### 内容

```text
 进程号 USER      PR  NI    VIRT    RES    SHR    %CPU  %MEM     TIME+ COMMAND                                                                                              
 446465 ceragon   20   0   11.7g   5.1g 535188 S  25.0  33.0  38:23.92 ld-linux-x86-64                                                                                      
 517659 ceragon   20   0   15112   3984   3204 R  12.5   0.0   0:00.02 top                                                                                                  
```

## header 显示

### 显示内容

其中 columnhdr 就是 header 的名称，下面代码用于显示

```c
static int window_show (WIN_t *q, int wmax) {
    PUFF("\n%s%s%s", q->capclr_hdr, q->columnhdr, Caps_endline);
}
```

### 赋值逻辑

```c
const char *Head_nlstab[EU_MAXPFLGS];
const char *Desc_nlstab[EU_MAXPFLGS];
static void build_two_nlstabs (void) {
    Head_nlstab[EU_PID] = _("PID");
    Desc_nlstab[EU_PID] = _("Process Id");
    Head_nlstab[EU_UEN] = _("USER");
    Desc_nlstab[EU_UEN] = _("Effective User Name");
    Head_nlstab[EU_PRI] = _("PR");
    Desc_nlstab[EU_PRI] = _("Priority");
    Head_nlstab[EU_NCE] = _("NI");
    Desc_nlstab[EU_NCE] = _("Nice Value");
    Head_nlstab[EU_VRT] = _("VIRT");
    Desc_nlstab[EU_VRT] = _("Virtual Image (KiB)");
    Head_nlstab[EU_RES] = _("RES");
    Desc_nlstab[EU_RES] = _("Resident Size (KiB)");
    Head_nlstab[EU_SHR] = _("SHR");
    Desc_nlstab[EU_SHR] = _("Shared Memory (KiB)");
    Head_nlstab[EU_CPU] = _("%CPU");
    Desc_nlstab[EU_CPU] = _("CPU Usage");
    Head_nlstab[EU_MEM] = _("%MEM");
    Desc_nlstab[EU_MEM] = _("Memory Usage (RES)");
    Head_nlstab[EU_TM2] = _("TIME+");
    Desc_nlstab[EU_TM2] = _("CPU Time, hundredths");
    Head_nlstab[EU_CMD] = _("COMMAND");
    Desc_nlstab[EU_CMD] = _("Command Name/Line");
}
```

```c
static WIN_t *Curwin;
static void build_headers (void) {
    FLG_t f;
    char *s;
    WIN_t *w = Curwin;
    // 重置 columnhdr，且将指针赋值给 s
    memset((s = w->columnhdr), 0, sizeof(w->columnhdr));
    for (i = 0; i < w->maxpflgs; i++) {
        f = w->procflgs[i];
        if (EU_MAXPFLGS <= f) continue;
        // 将 f 对应的列名称追加到 s 后面
        s = scat(s, utf8_justify(N_col(f) // 作用是从 Head_nlstab 中取出对应的值
               , VARcol(f) ? w->varcolsz : Fieldstab[f].width // 取出列宽
               , CHKw(w, Fieldstab[f].align))); // 对齐
    }
}
```

## 进程信息显示

```c
static int window_show (WIN_t *q, int wmax) {
    int i, lwin;
    // 进程排序，截取前 Frame_maxtask 个
    qsort(q->ppt, Frame_maxtask, sizeof(proc_t *), Fieldstab[q->rc.sortindx].sort);
    while (i < Frame_maxtask && lwin < wmax) {
        if ((CHKw(q, Show_IDLEPS) || isBUSY(q->ppt[i]))
                && wins_usrselect(q, i) // 过滤掉当前用户不可见的进程
                && *task_show(q, i)){   // 显示进程信息
            ++lwin;
        }
        ++i;
    }
}
```

```c
static const char *task_show (const WIN_t *q, const int idx) {
    static char rbuf[ROWMINSIZ];
    char *rp;
    proc_t *p = q->ppt[idx];
    *(rp = rbuf) = '\0';
    for (x = 0; x < q->maxpflgs; x++) {
        FLG_t       i = q->procflgs[x];
        switch (i) {
            case EU_PID:
                cp = make_num(p->tid, W, Jn, AUTOX_NO, 0);
                break;
            case EU_UEN:
                cp = make_str_utf8(p->euser, W, Js, EU_UEN);
                break;  
            case EU_PRI:
                if (-99 > p->priority || 999 < p->priority) {
                   cp = make_str("rt", W, Jn, AUTOX_NO);
                } else
                   cp = make_num(p->priority, W, Jn, AUTOX_NO, 0);
                break;
            case EU_NCE:
                cp = make_num(p->nice, W, Jn, AUTOX_NO, 1);
                break;
            case EU_VRT:
                cp = scale_mem(S, pages2K(p->size), W, Jn);
                break;
            case EU_RES:
                cp = scale_mem(S, pages2K(p->resident), W, Jn);
                break;
            case EU_SHR:
                cp = scale_mem(S, pages2K(p->share), W, Jn);
                break;  
            case EU_CPU:
            {  float u = (float)p->pcpu;    
                u *= Frame_etscale;
                if (p->pad_2 != 'x' && u > 100.0 * p->nlwp) u = 100.0 * p->nlwp;
                if (u > Cpu_pmax) u = Cpu_pmax;
                cp = scale_pcnt(u, W, Jn);
            }   break;
            case EU_MEM:
                cp = scale_pcnt((float)pages2K(p->resident) * 100 / kb_main_total, W, Jn);
                break;
            case EU_TM2:
            case EU_TME:
            {  TIC_t t = p->utime + p->stime;
                if (CHKw(q, Show_CTIMES)) t += (p->cutime + p->cstime);
                cp = scale_tics(t, W, Jn);
            }
                break;    
            case EU_CMD:
                makeVAR(forest_display(q, p));
                break;
        }
    }
}
```