## 获取qemu中的硬件信息
```
qemu-system-riscv32 -machine virt,dumpdtb=virt.out
fdtdump virt.out
```
## qemu -machine virt的内存布局
在 QEMU 中的物理内存以结构体 struct MemoryRegion 表示
```
in hw/riscv/virt.c中
static const struct MemmapEntry {
    hwaddr base;
    hwaddr size;
} virt_memmap[] = {
    [VIRT_DEBUG] =    {        0x0,      0x100 },
    [VIRT_MROM] =     {     0x1000,    0x11000 },
    [VIRT_TEST] =     {   0x100000,     0x1000 },
    [VIRT_CLINT] =    {  0x2000000,    0x10000 },
    [VIRT_PLIC] =     {  0xc000000,  0x4000000 },
    [VIRT_UART0] =    { 0x10000000,      0x100 },
    [VIRT_VIRTIO] =   { 0x10001000,     0x1000 },
    [VIRT_DRAM] =     { 0x80000000,        0x0 }, //ram的缺省size是128MB
//可以调整dram的大小，比如通过 ‘qemu -m 4G’ 来调整大小到4GB
};
```
在qemu的monitor中执行'info memory_size_summary'可以看到dram的大小，执行'info roms'可以看到不同被占用的内存情况
```
(qemu) info roms
addr=0000000000001000 size=0x000020 mem=rom name="mrom.reset"
addr=0000000000001020 size=0x0009b1 mem=rom name="mrom.fdt"
...
```
## qemu模拟cpu执行过程
- vl.c:模拟循环：包括虚拟机机器环境初始化和CPU执行
- target-arch/translate.c:  将guest code转成TCG操作码
- tcg/arch/tcg-target.c:    将TCG代码转化生成host code
- cpu-exec.c:  cpu-exec函数主要寻找/生成下一个TB并执行
```
START      - END         REGION
0x0        - 0x100      QEMU VIRT_DEBUG
0x1000     - 0x12000    QEMU MROM (includes hard-coded reset vector; device tree)
```
在0x1000处有reset代码（hw/riscv/virt.c）
```
    /* reset vector */
    uint32_t reset_vec[8] = {
        0x00000297,                  /* 1:  auipc  t0, %pcrel_hi(dtb) */
        0x02028593,                  /*     addi   a1, t0, %pcrel_lo(1b) */
        0xf1402573,                  /*     csrr   a0, mhartid  */
#if defined(TARGET_RISCV32)
        0x0182a283,                  /*     lw     t0, 24(t0) */
#elif defined(TARGET_RISCV64)
        0x0182b283,                  /*     ld     t0, 24(t0) */
#endif
        0x00028067,                  /*     jr     t0 */
        0x00000000,
        memmap[VIRT_DRAM].base,      /* start: .dword memmap[VIRT_DRAM].base */
        0x00000000,
                                     /* dtb: */
    };
```
最后执行会'jr     t0'，跳到memmap[VIRT_DRAM].base处执行，即0x80000000处，这里可以放m-mode的bootloader or OS

## 硬件取指令的过程
用understand分析工具，对spike模拟器进行分析，下面的描述基于对spike-20190902和qemu-3.1.0的理解。
### riscv cpu fetch/decode/execute loop
execute.cc:: void processor_t::step(size_t n) 函数中
```
...
insn_fetch_t fetch = mmu->load_insn(pc); //取指
...
pc = execute_insn(this, pc, fetch); //执行
```
这里需要分析在取指过程中，rv如何在不同mode下访问内存的。这里的大致流程是https://www.sifive.com/blog/risc-v-qemu-part-2-the-risc-v-qemu-port-is-upstream
查看取指的虚地址vaddr,以及mode和satp情况：

- 如果当前是m-mode，则vaddr==paddr
- 如果当前是s-mode 32/64,且SATP的MODE位为0,则vaddr==paddr
- 如果当前是s-mode 32/64，且SATP的MODE位为1,则vaddr需要通过位于SATP32/64的PPN所指页表进行地址转换

spike具体流程是：
```
mmu.h
mmu::load_insn --> mmu::refill_icache --> mmu::translate_insn_addr 
--> mmu::walk --> decode_vm_info
walk基于decode_vm_info根据PRV mode和SATP信息得到内存转换信息，进行物理地址到虚拟地址的转换或不做转换的工作。
```

qemu-3.1.0具体流程是：
```
target/riscv/cpu_helper.c
/* called by qemu's softmmu to fill the qemu tlb */
tlb_fill(vaddr) --> riscv_cpu_handle_mmu_fault(vaddr) -->get_physical_address(vaddr, *paddr)
// get_physical_address函数先查看当前的priv-mode，如果是PRV_M（即m-mode），则paddr=vaddr
...
    if (mode == PRV_M || !riscv_feature(env, RISCV_FEATURE_MMU)) {
        *physical = addr;
        *prot = PAGE_READ | PAGE_WRITE | PAGE_EXEC;
        return TRANSLATE_SUCCESS;
    }
...
如果是PRV_S，则根据MBARE|SV32/39/48/57的情况进行分别对待，给出转换或不转换的处理。
```

## reference
- https://www.sifive.com/blog/risc-v-qemu-part-1-privileged-isa-hifive1-virtio
- https://www.sifive.com/blog/risc-v-qemu-part-2-the-risc-v-qemu-port-is-upstream
- https://www.sifive.com/blog/all-aboard-part-3-linker-relaxation-in-riscv-toolchain