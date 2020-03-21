> readelf -a sbl1.mbn  
> ELF Header:  
>   Magic:   7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00  
>   Class:                             ELF32  
>   Data:                              2's complement, little endian  
>   Version:                           1 (current)  
>   OS/ABI:                            UNIX - System V  
>   ABI Version:                       0  
>   Type:                              EXEC (Executable file)  
>   Machine:                           ARM  
>   Version:                           0x1  
>   Entry point address:               0x8006730  
>   Start of program headers:          52 (bytes into file)  
>   Start of section headers:          0 (bytes into file)  
>   Flags:                             0x5000002, Version5 EABI, <unknown>  
>   Size of this header:               52 (bytes)  
>   Size of program headers:           32 (bytes)  
>   Number of program headers:         9  
>   Size of section headers:           40 (bytes)  
>   Number of section headers:         0  
>   Section header string table index: 0  
  
> There are no sections in this file.  
  
> There are no sections to group in this file.  
  
> Program Headers:  
>   Type           Offset   VirtAddr   PhysAddr   FileSiz MemSiz  Flg Align  
>   NULL           0x000000 0x00000000 0x00000000 0x00154 0x00000     0  
>   NULL           0x001000 0x8676c000 0x8676c000 0x01a48 0x02000     0x1000  
>   LOAD           0x04fe54 0x00220000 0x00220000 0x02824 0x02824 R E 0x10  
>   LOAD           0x052678 0x00223000 0x00223000 0x00b28 0x00b48 RW  0x8  
>   LOAD           0x003000 0x08005000 0x08005000 0x462dc 0x462dc R E 0x10  
>   LOAD           0x0492dc 0x08055000 0x08055000 0x00000 0x06000 RW  0x4  
>   LOAD           0x0492dc 0x0805b000 0x0805b000 0x06b78 0x10d80 RW  0x1000  
>   LOAD           0x04fe54 0x80000000 0x80000000 0x00000 0x00000 R   0x4  
>   LOAD           0x04fe54 0x86700000 0x86700000 0x00000 0x6b628 RW  0x4000  
  
> There is no dynamic section in this file.  
  
> There are no relocations in this file.  
  
> Dynamic symbol information is not available for displaying symbols.  
  
> No version information found in this file.  
  

> readelf -a prog_emmc_firehose_8937_ddr.mbn  
> ELF Header:  
>   Magic:   7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00  
>   Class:                             ELF32  
>   Data:                              2's complement, little endian  
>   Version:                           1 (current)  
>   OS/ABI:                            UNIX - System V  
>   ABI Version:                       0  
>   Type:                              EXEC (Executable file)  
>   Machine:                           ARM  
>   Version:                           0x1  
>   Entry point address:               0x8008b30  
>   Start of program headers:          52 (bytes into file)  
>   Start of section headers:          0 (bytes into file)  
>   Flags:                             0x5000002, Version5 EABI , <unknown>  
>   Size of this header:               52 (bytes)  
>   Size of program headers:           32 (bytes)  
>   Number of program headers:         9  
>   Size of section headers:           40 (bytes)  
>   Number of section headers:         0  
>   Section header string table index: 0  
  
> There are no sections in this file.  
  
> There are no sections to group in this file.  
  
> Program Headers:  
>   Type           Offset   VirtAddr   PhysAddr   FileSiz MemSiz  Flg Align  
>   NULL           0x000000 0x00000000 0x00000000 0x00154 0x00000     0  
>   NULL           0x001000 0x8676c000 0x8676c000 0x01a48 0x02000     0x1000  
>   LOAD           0x059a90 0x00220000 0x00220000 0x02824 0x02824 R E 0x10  
>   LOAD           0x05c2b4 0x00223000 0x00223000 0x00b28 0x00b48 RW  0x8  
>   LOAD           0x003000 0x08006000 0x08006000 0x4ff20 0x4ff20 R E 0x10  
>   LOAD           0x052f20 0x08056000 0x08056000 0x00000 0x06000 RW  0x4  
>   LOAD           0x052f20 0x0805c000 0x0805c000 0x06b70 0x142cc RW  0x1000  
>   LOAD           0x059a90 0x80000000 0x80000000 0x00000 0x202400 RW  0x1000  
>   LOAD           0x059a90 0x86700000 0x86700000 0x00000 0x6b628 RW  0x4000  
  
> There is no dynamic section in this file.  
  
> There are no relocations in this file.  
  
> Dynamic symbol information is not available for displaying symbols.  
  
> No version information found in this file.  
