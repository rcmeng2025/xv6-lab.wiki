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
以xx为例
