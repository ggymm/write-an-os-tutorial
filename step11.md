# 从零实现操作系统：Step 11 — 虚拟内存与页表管理（x86-64）

所属章节：第二章「中断与内存基础设施」（Step 7–12）

本步骤在 Step 10 已实现的物理页帧分配器基础上，构建 x86_64 四级页表管理系统，实现虚拟地址到物理地址的动态映射。我们将实现页表分配、映射、取消映射、权限管理与 TLB 刷新等核心功能，支持按需分页（demand paging）与写时复制（COW）的基础设施，为后续内核堆（Step 12）、用户进程（Step 18）与内存隔离奠定基础。

## 目标与验收标准
- 理解 x86_64 四级页表结构（PML4 → PDPT → PD → PT）与地址转换机制。
- 实现页表管理接口：分配页表、映射虚拟页到物理页、取消映射、修改权限。
- 支持不同页大小：4KiB（标准）、2MiB（大页）、1GiB（巨页，可选）。
- 实现 TLB 刷新：单页刷新（invlpg）与全局刷新（重载 CR3）。
- 测试验证：映射新虚拟地址、读写数据、取消映射后触发缺页异常。
- 为高半内核（Higher Half Kernel）与递归页表映射留出设计空间（可选扩展）。

## 为什么需要虚拟内存
- 地址空间隔离：每个进程拥有独立虚拟地址空间，防止互相干扰。
- 内存保护：通过页权限（可读/可写/可执行）防止非法访问。
- 灵活分配：虚拟地址连续但物理地址可分散，简化内存管理。
- 延迟分配：仅在访问时分配物理页（demand paging），节省内存。
- 共享内存：多个虚拟地址可映射到同一物理页（共享库、进程间通信）。

## 知识要点
### x86_64 四级页表结构
虚拟地址（64 位，实际使用 48 位）分解：
```
Bits 63-48: 符号扩展（必须与 bit 47 相同）
Bits 47-39: PML4 索引（9 位，512 项）
Bits 38-30: PDPT 索引（9 位，512 项）
Bits 29-21: PD 索引（9 位，512 项）
Bits 20-12: PT 索引（9 位，512 项）
Bits 11-0:  页内偏移（12 位，4KiB）
```

页表项（PTE，64 位）结构：
```
Bits 63:    Execute Disable（XD，禁止执行）
Bits 62-52: 保留/可用
Bits 51-12: 物理页帧号（40 位，支持 1TiB 物理内存）
Bits 11-9:  可用（OS 自定义）
Bit  8:     Global（G，TLB 全局映射）
Bit  7:     Page Size（PS，1=大页，仅用于 PDPT/PD）
Bit  6:     Dirty（D，页已修改）
Bit  5:     Accessed（A，页已访问）
Bit  4:     Page-Level Cache Disable（PCD）
Bit  3:     Page-Level Write Through（PWT）
Bit  2:     User/Supervisor（U/S，0=内核，1=用户）
Bit  1:     Read/Write（R/W，0=只读，1=可写）
Bit  0:     Present（P，1=有效映射）
```

### 页大小支持
| 页大小 | 级别 | PS 位置 | 用途 |
|--------|------|---------|------|
| 4 KiB  | PT   | —       | 标准页，最灵活 |
| 2 MiB  | PD   | PD.PS=1 | 内核映射、帧缓冲 |
| 1 GiB  | PDPT | PDPT.PS=1 | 大内存系统（需 CPU 支持） |

### 递归页表映射（Recursive Page Table）
将 PML4 的最后一项指向 PML4 自身，可通过固定虚拟地址访问所有页表结构：
```
PML4[511] = PML4 物理地址（递归）
虚拟地址 0xFFFF_FF80_0000_0000 → PML4 自身
虚拟地址 0xFFFF_FF80_4000_0000 → 第一个 PDPT
优点：无需额外映射即可访问页表
缺点：占用一个 PML4 项（512GiB 地址空间）
```

## 实现步骤
### 1. 定义页表结构与常量（C 头文件）
kernel/include/vmm.h（Virtual Memory Manager）：
```c
// vmm.h — 虚拟内存管理器接口
#ifndef VMM_H
#define VMM_H

#include <stdint.h>
#include <stdbool.h>

// 页表项标志位
#define PTE_PRESENT     (1ULL << 0)   // 存在
#define PTE_WRITABLE    (1ULL << 1)   // 可写
#define PTE_USER        (1ULL << 2)   // 用户可访问
#define PTE_WRITETHROUGH (1ULL << 3)  // 写穿透
#define PTE_NOCACHE     (1ULL << 4)   // 禁用缓存
#define PTE_ACCESSED    (1ULL << 5)   // 已访问
#define PTE_DIRTY       (1ULL << 6)   // 已修改
#define PTE_HUGE        (1ULL << 7)   // 大页（2MiB/1GiB）
#define PTE_GLOBAL      (1ULL << 8)   // 全局页（不刷新 TLB）
#define PTE_NX          (1ULL << 63)  // 禁止执行

// 页表项物理地址掩码（Bits 51-12）
#define PTE_ADDR_MASK   0x000FFFFFFFFFF000ULL

// 页表项类型（64 位）
typedef uint64_t pte_t;

// 页表结构（512 项 × 8 字节 = 4KiB）
typedef struct __attribute__((aligned(4096))) {
    pte_t entries[512];
} page_table_t;

// 虚拟地址分解宏
#define PML4_INDEX(vaddr) (((vaddr) >> 39) & 0x1FF)
#define PDPT_INDEX(vaddr) (((vaddr) >> 30) & 0x1FF)
#define PD_INDEX(vaddr)   (((vaddr) >> 21) & 0x1FF)
#define PT_INDEX(vaddr)   (((vaddr) >> 12) & 0x1FF)
#define PAGE_OFFSET(vaddr) ((vaddr) & 0xFFF)

// 虚拟地址规范化（符号扩展 bit 47）
#define CANONICALIZE(vaddr) \
    ((int64_t)(vaddr) << 16 >> 16)

// 初始化虚拟内存管理器（使用当前 CR3 作为内核页表）
void vmm_init(void);

// 创建新页表（返回 PML4 物理地址）
uint64_t vmm_create_address_space(void);

// 切换地址空间（加载 PML4 到 CR3）
void vmm_switch_address_space(uint64_t pml4_phys);

// 映射虚拟页到物理页
bool vmm_map_page(uint64_t vaddr, uint64_t paddr, uint64_t flags);

// 取消映射虚拟页
void vmm_unmap_page(uint64_t vaddr);

// 查询虚拟地址对应的物理地址（失败返回 0）
uint64_t vmm_virt_to_phys(uint64_t vaddr);

// 修改页权限
bool vmm_set_page_flags(uint64_t vaddr, uint64_t flags);

// TLB 刷新
void vmm_flush_tlb_single(uint64_t vaddr);  // 刷新单页
void vmm_flush_tlb_all(void);               // 刷新全部（重载 CR3）

#endif // VMM_H
```

### 2. 实现页表管理核心功能
kernel/mm/vmm.c：
```c
// vmm.c — 虚拟内存管理器实现
#include "vmm.h"
#include "pmm.h"
#include <stdint.h>
#include <stdbool.h>

extern void kprintf(const char* fmt, ...);

// 当前内核页表（PML4 物理地址）
static uint64_t kernel_pml4 = 0;

// 获取 CR3 寄存器（当前页表基址）
static inline uint64_t read_cr3(void) {
    uint64_t val;
    __asm__ volatile("mov %%cr3, %0" : "=r"(val));
    return val;
}

// 设置 CR3 寄存器
static inline void write_cr3(uint64_t val) {
    __asm__ volatile("mov %0, %%cr3" : : "r"(val) : "memory");
}

// TLB 刷新：单页
void vmm_flush_tlb_single(uint64_t vaddr) {
    __asm__ volatile("invlpg (%0)" : : "r"(vaddr) : "memory");
}

// TLB 刷新：全部（重载 CR3）
void vmm_flush_tlb_all(void) {
    write_cr3(read_cr3());
}

// 临时映射物理页到虚拟地址（用于访问页表结构）
// 注意：简化实现，假设内核使用恒等映射（物理=虚拟）
static inline void* phys_to_virt(uint64_t phys) {
    return (void*)phys;
}

// 分配并清零一个页表
static page_table_t* alloc_page_table(void) {
    uint64_t phys = pmm_alloc_page();
    if (phys == 0) return NULL;

    page_table_t* table = (page_table_t*)phys_to_virt(phys);
    for (int i = 0; i < 512; i++) {
        table->entries[i] = 0;
    }
    return table;
}

// 获取或创建页表项对应的下级页表
static page_table_t* get_or_create_table(pte_t* entry, uint64_t flags) {
    if (*entry & PTE_PRESENT) {
        // 已存在，返回下级页表
        uint64_t phys = *entry & PTE_ADDR_MASK;
        return (page_table_t*)phys_to_virt(phys);
    }

    // 不存在，分配新页表
    page_table_t* table = alloc_page_table();
    if (!table) return NULL;

    *entry = (uint64_t)table | PTE_PRESENT | PTE_WRITABLE | (flags & PTE_USER);
    return table;
}

// 初始化虚拟内存管理器（记录当前内核页表）
void vmm_init(void) {
    kernel_pml4 = read_cr3() & ~0xFFF;  // 清除低 12 位（标志位）
    kprintf("[VMM] Initialized with kernel PML4: 0x%lX\n", kernel_pml4);
}

// 创建新地址空间（分配新 PML4，复制内核映射）
uint64_t vmm_create_address_space(void) {
    page_table_t* new_pml4 = alloc_page_table();
    if (!new_pml4) return 0;

    // 复制内核 PML4 高半部分（假设内核映射在高地址）
    page_table_t* kernel = (page_table_t*)phys_to_virt(kernel_pml4);
    for (int i = 256; i < 512; i++) {
        new_pml4->entries[i] = kernel->entries[i];
    }

    return (uint64_t)new_pml4;
}

// 切换地址空间
void vmm_switch_address_space(uint64_t pml4_phys) {
    write_cr3(pml4_phys);
}

// 映射虚拟页到物理页
bool vmm_map_page(uint64_t vaddr, uint64_t paddr, uint64_t flags) {
    // 获取当前页表
    page_table_t* pml4 = (page_table_t*)phys_to_virt(read_cr3() & ~0xFFF);

    // 逐级查找或创建页表
    page_table_t* pdpt = get_or_create_table(&pml4->entries[PML4_INDEX(vaddr)], flags);
    if (!pdpt) return false;

    page_table_t* pd = get_or_create_table(&pdpt->entries[PDPT_INDEX(vaddr)], flags);
    if (!pd) return false;

    page_table_t* pt = get_or_create_table(&pd->entries[PD_INDEX(vaddr)], flags);
    if (!pt) return false;

    // 设置最终页表项
    pte_t* pte = &pt->entries[PT_INDEX(vaddr)];
    *pte = (paddr & PTE_ADDR_MASK) | flags | PTE_PRESENT;

    // 刷新 TLB
    vmm_flush_tlb_single(vaddr);
    return true;
}

// 取消映射虚拟页
void vmm_unmap_page(uint64_t vaddr) {
    page_table_t* pml4 = (page_table_t*)phys_to_virt(read_cr3() & ~0xFFF);

    // 逐级查找页表
    pte_t pml4e = pml4->entries[PML4_INDEX(vaddr)];
    if (!(pml4e & PTE_PRESENT)) return;

    page_table_t* pdpt = (page_table_t*)phys_to_virt(pml4e & PTE_ADDR_MASK);
    pte_t pdpte = pdpt->entries[PDPT_INDEX(vaddr)];
    if (!(pdpte & PTE_PRESENT)) return;

    page_table_t* pd = (page_table_t*)phys_to_virt(pdpte & PTE_ADDR_MASK);
    pte_t pde = pd->entries[PD_INDEX(vaddr)];
    if (!(pde & PTE_PRESENT)) return;

    page_table_t* pt = (page_table_t*)phys_to_virt(pde & PTE_ADDR_MASK);
    pte_t* pte = &pt->entries[PT_INDEX(vaddr)];

    // 清除页表项
    *pte = 0;

    // 刷新 TLB
    vmm_flush_tlb_single(vaddr);
}

// 查询虚拟地址对应的物理地址
uint64_t vmm_virt_to_phys(uint64_t vaddr) {
    page_table_t* pml4 = (page_table_t*)phys_to_virt(read_cr3() & ~0xFFF);

    pte_t pml4e = pml4->entries[PML4_INDEX(vaddr)];
    if (!(pml4e & PTE_PRESENT)) return 0;

    page_table_t* pdpt = (page_table_t*)phys_to_virt(pml4e & PTE_ADDR_MASK);
    pte_t pdpte = pdpt->entries[PDPT_INDEX(vaddr)];
    if (!(pdpte & PTE_PRESENT)) return 0;

    // 检查 1GiB 大页
    if (pdpte & PTE_HUGE) {
        return (pdpte & 0x000FFFFFC0000000ULL) | (vaddr & 0x3FFFFFFF);
    }

    page_table_t* pd = (page_table_t*)phys_to_virt(pdpte & PTE_ADDR_MASK);
    pte_t pde = pd->entries[PD_INDEX(vaddr)];
    if (!(pde & PTE_PRESENT)) return 0;

    // 检查 2MiB 大页
    if (pde & PTE_HUGE) {
        return (pde & 0x000FFFFFFFE00000ULL) | (vaddr & 0x1FFFFF);
    }

    page_table_t* pt = (page_table_t*)phys_to_virt(pde & PTE_ADDR_MASK);
    pte_t pte = pt->entries[PT_INDEX(vaddr)];
    if (!(pte & PTE_PRESENT)) return 0;

    return (pte & PTE_ADDR_MASK) | PAGE_OFFSET(vaddr);
}

// 修改页权限
bool vmm_set_page_flags(uint64_t vaddr, uint64_t flags) {
    page_table_t* pml4 = (page_table_t*)phys_to_virt(read_cr3() & ~0xFFF);

    pte_t pml4e = pml4->entries[PML4_INDEX(vaddr)];
    if (!(pml4e & PTE_PRESENT)) return false;

    page_table_t* pdpt = (page_table_t*)phys_to_virt(pml4e & PTE_ADDR_MASK);
    pte_t pdpte = pdpt->entries[PDPT_INDEX(vaddr)];
    if (!(pdpte & PTE_PRESENT)) return false;

    page_table_t* pd = (page_table_t*)phys_to_virt(pdpte & PTE_ADDR_MASK);
    pte_t pde = pd->entries[PD_INDEX(vaddr)];
    if (!(pde & PTE_PRESENT)) return false;

    page_table_t* pt = (page_table_t*)phys_to_virt(pde & PTE_ADDR_MASK);
    pte_t* pte = &pt->entries[PT_INDEX(vaddr)];

    if (!(*pte & PTE_PRESENT)) return false;

    // 保留物理地址，更新标志
    *pte = (*pte & PTE_ADDR_MASK) | flags | PTE_PRESENT;

    vmm_flush_tlb_single(vaddr);
    return true;
}
```

### 3. 更新内核入口（初始化 VMM 并测试）
kernel64.c（更新 kmain）：
```c
#include "idt.h"
#include "pic.h"
#include "timer.h"
#include "pmm.h"
#include "vmm.h"

extern void kprintf(const char* fmt, ...);

void kmain(void) {
    kprintf("Kernel started in 64-bit mode\n");

    // 初始化基础设施
    idt_init();
    pic_init();
    timer_init(TIMER_FREQ);
    pmm_init();
    vmm_init();

    __asm__ volatile("sti");
    kprintf("[KMAIN] Interrupts enabled\n");

    // 测试虚拟内存映射
    kprintf("\n[TEST] Testing VMM...\n");

    // 分配物理页
    uint64_t phys_page = pmm_alloc_page();
    kprintf("  Allocated physical page: 0x%lX\n", phys_page);

    // 映射到高地址虚拟地址（示例：0xFFFF800000000000）
    uint64_t virt_addr = 0xFFFF800000000000ULL;
    bool mapped = vmm_map_page(virt_addr, phys_page, PTE_WRITABLE);
    kprintf("  Mapped 0x%lX -> 0x%lX: %s\n", virt_addr, phys_page, mapped ? "OK" : "FAIL");

    // 写入数据
    uint64_t* ptr = (uint64_t*)virt_addr;
    *ptr = 0xDEADBEEFCAFEBABEULL;
    kprintf("  Wrote 0x%lX to virtual address\n", *ptr);

    // 验证物理地址转换
    uint64_t resolved_phys = vmm_virt_to_phys(virt_addr);
    kprintf("  Virtual->Physical: 0x%lX -> 0x%lX (expected 0x%lX)\n",
            virt_addr, resolved_phys, phys_page);

    // 读取验证
    kprintf("  Read back: 0x%lX\n", *ptr);

    // 取消映射（将触发缺页异常）
    vmm_unmap_page(virt_addr);
    kprintf("  Unmapped virtual address\n");

    // 尝试访问（将触发缺页异常）
    kprintf("  Attempting to read unmapped address (will trigger #PF)...\n");
    volatile uint64_t test = *ptr;  // 触发缺页异常

    // 不会执行到这里
    kprintf("  Read: 0x%lX\n", test);

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kprintf.o

vmm.o: kernel/mm/vmm.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证
```bash
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy -m 128
```

预期输出：
```
[VMM] Initialized with kernel PML4: 0x00300000
[KMAIN] Interrupts enabled

[TEST] Testing VMM...
  Allocated physical page: 0x200000
  Mapped 0xFFFF800000000000 -> 0x200000: OK
  Wrote 0xDEADBEEFCAFEBABE to virtual address
  Virtual->Physical: 0xFFFF800000000000 -> 0x200000 (expected 0x200000)
  Read back: 0xDEADBEEFCAFEBABE
  Unmapped virtual address
  Attempting to read unmapped address (will trigger #PF)...

*** EXCEPTION: Page Fault (Vector 14) ***
Error Code: 0x0000000000000000
Page Fault Address (CR2): 0xFFFF800000000000
  Caused by: non-present page, read, kernel mode
System Halted.
```

说明：成功映射虚拟地址并读写数据，取消映射后访问触发缺页异常，验证页表管理正确。

## 常见问题与排查
- 映射失败（返回 false）：
  - 检查物理页分配器是否有足够内存。
  - 确认 `phys_to_virt` 正确（需与内核映射方式匹配）。
- 缺页异常在错误位置触发：
  - 检查页表项标志（Present/Writable/User）。
  - 验证 TLB 刷新是否执行。
- 地址转换错误：
  - 确认虚拟地址规范化（bit 47 符号扩展）。
  - 检查大页支持（PS 位）。

## 进阶扩展
### 1. 高半内核（Higher Half Kernel）
将内核映射到高地址（如 0xFFFFFFFF80000000），用户空间使用低地址（0–128TiB）：
```c
#define KERNEL_VMA_BASE 0xFFFFFFFF80000000ULL
#define PHYS_TO_VIRT(phys) ((phys) + KERNEL_VMA_BASE)
```

### 2. 写时复制（Copy-On-Write）
标记页为只读，写入时触发缺页异常，复制物理页并重新映射为可写。

### 3. 按需分页（Demand Paging）
延迟分配物理页，仅在首次访问时分配并映射。

## 与目录的衔接（Step 12–18）
- Step 12 — 内核堆与内存分配器：使用 `vmm_map_page` 动态扩展内核堆。
- Step 18 — 进程/线程模型：为每个进程创建独立地址空间（`vmm_create_address_space`）。

完成本步骤后，你的内核已具备完整的虚拟内存管理能力，可实现地址空间隔离、内存保护与灵活的内存分配策略。
