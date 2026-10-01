# Lab
## system calls
Terminal 1:  
make qemu-gdb  
Terminal 2:  
gdb-multiarch or riscv64-linux-gnu-gdb or riscv64-unknown-elf-gdb  
file kernel/kernel  
target remote localhost:26000  
b syscall or b *0x80001cf8  
c  
layout src or layout asm  
p /x p->name

# 中文
## 阶段总结1-系统调用
以`open`为例（`open`用于将字符串类型的文件名转为文件描述符），在`cat`（/user/cat.c）用户程序中，`open`被这样调用：`fd = open(argv[i], O_RDONLY)`
然而，在/user目录下，只能找到`open`函数的原型（`int open(const char*, int);`（/user/user.h）），并没有具体实现，那么在`cat`中调用`open`后是怎么进入内核中`open`的具体实现呢？

是通过`usys.S`完成的。在usys.S中，有着一样的代码：
`.global open`
`open:`
 `li a7, SYS_open`
 `ecall`
 `ret`
