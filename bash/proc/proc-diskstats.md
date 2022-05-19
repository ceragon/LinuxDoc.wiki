# proc diskstats

## 数据样例

```bash
$ cat /proc/diskstats 
   7       0 loop0 14 0 34 1 0 0 0 0 0 20 1 0 0 0 0 0 0
   7       1 loop1 45 0 702 46 0 0 0 0 0 72 46 0 0 0 0 0 0
   7       2 loop2 1123 0 48088 263 0 0 0 0 0 2676 263 0 0 0 0 0 0
   7       3 loop3 61 0 2208 45 0 0 0 0 0 64 45 0 0 0 0 0 0
   7       4 loop4 3465 0 106416 634 0 0 0 0 0 6288 634 0 0 0 0 0 0
   7       5 loop5 2926 0 356756 907 0 0 0 0 0 4128 907 0 0 0 0 0 0
   7       6 loop6 3153 0 16442 137 0 0 0 0 0 1120 137 0 0 0 0 0 0
   7       7 loop7 43 0 700 14 0 0 0 0 0 28 14 0 0 0 0 0 0
   8       0 sda 795 24 11305 143450 108 15 154792 4470 0 13432 148450 0 0 0 0 30 529
   8       1 sda1 370 24 8714 133638 108 15 154792 4470 0 4092 138108 0 0 0 0 0 0
   8      16 sdb 321538 85929 15917616 133118 96261 489238 21298746 418453 0 568976 579014 0 0 0 0 13306 27442
   8      17 sdb1 26 0 208 364 0 0 0 0 0 384 364 0 0 0 0 0 0
   8      18 sdb2 147 23 10992 486 2 0 2 0 0 544 486 0 0 0 0 0 0
   8      19 sdb3 320822 85906 15900258 131753 96259 489238 21298744 418453 0 568312 550207 0 0 0 0 0 0
  11       0 sr0 10 0 4 7 0 0 0 0 0 28 7 0 0 0 0 0 0
   7       8 loop8 1102 0 28980 216 0 0 0 0 0 1984 216 0 0 0 0 0 0
   7      11 loop11 43 0 694 11 0 0 0 0 0 44 11 0 0 0 0 0 0
   7       9 loop9 145 0 8316 49 0 0 0 0 0 376 49 0 0 0 0 0 0
   7      10 loop10 29 0 378 7 0 0 0 0 0 60 7 0 0 0 0 0 0
   7      12 loop12 73 0 2216 3 0 0 0 0 0 48 3 0 0 0 0 0 0
```

## 源码

### 显示

```c
struct hd_struct {
    struct disk_stats __percpu *dkstats;
};
struct disk_stats {
    unsigned long sectors[NR_STAT_GROUPS];
	unsigned long ios[NR_STAT_GROUPS];
};
enum stat_group {
	STAT_READ,
	STAT_WRITE,
	STAT_DISCARD,

	NR_STAT_GROUPS
};
static int diskstats_show(struct seq_file *seqf, void *v) {
    struct gendisk *gp = v;
    struct disk_part_iter piter;
    struct hd_struct *hd;
    while ((hd = disk_part_iter_next(&piter))) {
        seq_printf(seqf, "%4d %7d %s "
			   "%lu %lu %lu %u "
			   "%lu %lu %lu %u "
			   "%u %u %u "
			   "%lu %lu %lu %u\n",
               disk_name(gp, hd->partno, buf),
               part_stat_read(hd, ios[STAT_READ]),
               part_stat_read(hd, sectors[STAT_READ]),
               part_stat_read(hd, ios[STAT_WRITE]),
               part_stat_read(hd, sectors[STAT_WRITE]),
               part_stat_read(hd, ios[STAT_DISCARD]),
               part_stat_read(hd, sectors[STAT_DISCARD]),
            );
    }
    return 0;
}
```

### ios 的赋值

