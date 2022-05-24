# elf 的 header

```c
#define EI_NIDENT	16
typedef struct elf64_hdr {
    // 魔数占用 16字节
    unsigned char	e_ident[EI_NIDENT];	/* ELF "magic number" */
//    Elf64_Half e_type;
    __u16   e_type;
//    Elf64_Half e_machine;
    __u16   e_machine;
//    Elf64_Word e_version;
    __u32   e_version;
//    Elf64_Addr e_entry;		
    __u64   e_entry;		/* Entry point virtual address */
//    Elf64_Off e_phoff;		
    __u64   e_phoff;		/* Program header table file offset */
//    Elf64_Off e_shoff;		
    __u64   e_shoff;		/* Section header table file offset */
//    Elf64_Word e_flags;
    __u32   e_flags;
//    Elf64_Half e_ehsize;
    __u32   e_ehsize;
//    Elf64_Half e_phentsize;
    __u16   e_phentsize;
//    Elf64_Half e_phnum;
    __u16   e_phnum;
//    Elf64_Half e_shentsize;
    __u16   e_shentsize;
//    Elf64_Half e_shnum;
    __u16   e_shnum;
//    Elf64_Half e_shstrndx;
    __u16   e_shstrndx;
} Elf64_Ehdr;
```

合计头部占用 66 字节

## 加载 elf

```c
#define elfhdr		elf64_hdr
#define	ELFMAG		"\177ELF"
#define	SELFMAG		4
static int load_elf_binary(struct linux_binprm *bprm) {
    struct {
		struct elfhdr elf_ex;
		struct elfhdr interp_elf_ex;
	} *loc;
    // 比较 elf 文件 header 信息中的魔数是否是 \177ELF，
    if (memcmp(loc->elf_ex.e_ident, ELFMAG, SELFMAG) != 0)
		goto out;
    // #define ET_EXEC   2
    // #define ET_DYN    3
    // type 必须是 2 或者 3
    if (loc->elf_ex.e_type != ET_EXEC && loc->elf_ex.e_type != ET_DYN)
		goto out;
    // 检查 loc->elf_ex.e_machine == 
    if (!elf_check_arch(&loc->elf_ex))
		goto out;
    
}
```