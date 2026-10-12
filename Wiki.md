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
以`open`为例（`open`用于将字符串类型的文件名转为文件描述符），在`cat`（/user/cat.c）用户程序中，`open`被这样调用：
``` 
fd = open(argv[i], O_RDONLY) 
```
然而，在/user目录下，只能找到`open`函数的原型（`int open(const char*, int);`（/user/user.h）），并没有具体实现，那么在`cat`中调用`open`后是怎么进入内核中`open`的具体实现呢？

是通过`usys.S`完成的。在usys.S中，有这样的代码：
```
.global open
open:
 li a7, SYS_open
 ecall
 ret
```
为什么/user/cat.c调用open就会进入上面这段代码呢？

通过Makefile完成的。当执行make qemu后，qemu依赖fs.img，fs.img依赖UPROGS，UPROGS依赖_cat，最后_cat依赖ULIB，而usys.o就在ULIB中，至此完成了cat.o和usys.o的连接，合成了可执行文件_cat，也回答了上面的问题。接下来继续讨论`li a7, SYS_open`
```
qemu: check-qemu-version newfs.img $K/kernel fs.img
	$(QEMU) $(QEMUOPTS)
```
```
fs.img: mkfs/mkfs README $(UEXTRA) $(UPROGS)
	mkfs/mkfs fs.img README $(UEXTRA) $(UPROGS)
```
```
UPROGS=\
	$U/_cat\
```
```
ULIB = $U/ulib.o $U/usys.o $U/printf.o $U/umalloc.o

ifeq ($(LAB),lock)
ULIB += $U/statistics.o
endif

_%: %.o $(ULIB) $U/user.ld
	$(LD) $(LDFLAGS) -T $U/user.ld -o $@ $< $(ULIB)
	$(OBJDUMP) -S $@ > $*.asm
	$(OBJDUMP) -t $@ | sed '1,/SYMBOL TABLE/d; s/ .* / /; /^$$/d' > $*.sym
```
`li a7, SYS_open`(li: load immediate)将SYS_open的值放进a7寄存器中，而后ecall。

`ecall`后具体发生了什么？

`ecall`使cpu从`User-mode`进入`Supervisor-mode`，将`stvec`寄存器内部的值存入`PC`，此时`stvec`寄存器存的是`uservec`代码的虚拟地址，所以接下来cpu会执行`uservec`的代码(/kernel/trampoline.S)。

为什么`stvec`寄存器存了`uservec`的地址？
答：内核初次启动在返回用户态之前会通过`w_stvec(trampoline_uservec);`(prepare_return)写入`uservec`的地址。

`uservec`把当前cpu核内通用寄存器保存到内存中当前进程的`trapframe`结构体里面，刚才存入a7寄存器的SYS_open也被保存到了内存中进程的trapframe里面;修改`sp`使栈从用户栈变为内核栈；修改`satp`切换内核页表;调用`usertrap()`。

usertrap的主要作用是调用syscall()，syscall()根据内存中当前进程的trapframe->a7确定具体的系统调用(eg.open)，而后执行对应函数。

为什么`stvec`寄存器也会存`kernelvec`的地址？

答：在xv6操作系统启动阶段，`trapinithart`->`w_stvec((uint64)kernelvec)`; 用户态进入内核态后在`usertrap`里`w_stvec((uint64)kernelvec)`

# Glossary
`CSR` Control and Status Reg

`satp` Supervisor Address Translation and Protection 存页表地址

`stvec` Supervisor Trap Vector

# Q&A
### 怎么理解`typedef uint64 *pagetable_t;`?
