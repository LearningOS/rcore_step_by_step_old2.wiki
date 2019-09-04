## 获取qemu中的硬件信息
```
qemu-system-riscv32 -machine virt,dumpdtb=virt.out
fdtdump virt.out
```

## 硬件取指令的过程
用understand分析工具，对spike模拟器进行分析，下面的描述基于对spike的理解。
### riscv cpu fetch/decode/execute loop
execute.cc:: void processor_t::step(size_t n) 函数中
```
...
insn_fetch_t fetch = mmu->load_insn(pc); //取指
...
pc = execute_insn(this, pc, fetch); //执行
```
这里需要分析在取指过程中，rv如何在不同mode下访问内存的。这里的大致流程是
查看取指的虚地址vaddr,以及mode和satp情况：

- 如果当前是m-mode，则vaddr==paddr
- 如果当前是s-mode 32/64,且SATP的MODE位为0,则vaddr==paddr
- 如果当前是s-mode 32/64，且SATP的MODE位为1,则vaddr需要通过位于SATP32/64的PPN所指页表进行地址转换

具体流程是：
```
mmu.h
mmu::load_insn --> mmu::refill_icache --> mmu::translate_insn_addr 
--> mmu::walk --> decode_vm_info
walk基于decode_vm_info根据PRV mode和SATP信息得到内存转换信息，进行物理地址到虚拟地址的转换或不做转换的工作。
```

## reference
- https://www.sifive.com/blog/risc-v-qemu-part-1-privileged-isa-hifive1-virtio