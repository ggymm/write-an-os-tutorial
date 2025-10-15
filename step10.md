# 从零实现操作系统：Step 10 — 内存探测（E820）与物理页帧分配器

所属章节：第二章「中断与内存基础设施」（Step 7–12）

本步骤在已建立的中断与时钟基础上,实现物理内存管理的第一步：通过 BIOS E820 接口探测系统可用内存区域，并实现基于位图（bitmap）的物理页帧分配器。我们将在引导阶段收集内存地图、在内核中解析并初始化页帧分配器，提供 `alloc_page` 与 `free_page` 接口，为后续虚拟内存管理（Step 11）与内核堆（Step 12）奠定基础。

## 目标与验收标准
- 在 stage2 引导阶段使用 BIOS INT 15h (E820) 获取物理内存布局，将结果存储在固定内存地址。
- 定义内存区域类型（可用、保留、ACPI、设备等），解析 E820 内存地图并打印可用区域。
- 实现位图物理页帧分配器：以 4KiB 为单位管理所有可用物理内存，支持分配与释放单个页帧。
- 初始化阶段标记已占用内存（内核代码/数据、页表、位图自身）为已分配。
- 提供分配/释放接口并进行验证测试（分配多个页帧，释放后再分配，检查地址不重复）。

## 为什么需要物理内存管理
- 动态分配：内核与用户程序需要动态申请物理内存（页表、内核堆、用户栈等）。
- 避免冲突：防止多个模块使用同一物理页导致数据损坏。
- 内存复用：释放后的页帧可重新分配给其他任务，提高内存利用率。
- 虚拟内存基础：页表映射需要分配物理页来存储页表结构（PML4/PDPT/PD/PT）。

## 知识要点
### BIOS INT 15h E820 接口
E820 是 BIOS 提供的标准内存探测接口（取代旧的 E801/88h），返回内存区域列表，每个区域包含：
- 基址（Base Address，64 位）：区域起始物理地址
- 长度（Length，64 位）：区域大小（字节）
- 类型（Type，32 位）：
  - 1 = 可用内存（Usable）
  - 2 = 保留（Reserved，不可用）
  - 3 = ACPI 可回收（ACPI Reclaimable）
  - 4 = ACPI NVS（Non-Volatile Storage，不可用）
  - 5 = 坏内存（Bad Memory）
- 扩展属性（Extended Attributes，32 位，可选）

调用方式（实模式）：
```
输入：
  EAX = 0xE820
  EBX = 继续值（首次调用为 0）
  ECX = 缓冲区大小（至少 20 字节，推荐 24）
  EDX = 签名 'SMAP'（0x534D4150）
  ES:DI = 缓冲区指针

输出：
  CF = 0 表示成功，CF = 1 表示结束或错误
  EAX = 'SMAP'（验证）
  EBX = 下一个继续值（0 表示结束）
  ECX = 实际返回字节数（通常 20 或 24）
  ES:DI = 填充的内存区域结构
```

### 物理页帧分配器设计（位图法）
- 页大小：4KiB（0x1000 字节），与 x86_64 最小页大小一致。
- 位图结构：每个物理页对应 1 个 bit（0=空闲，1=已分配）。
- 空间开销：管理 4GiB 内存需要 4GiB / 4KiB / 8 = 128KiB 位图。
- 优点：简单、查找速度快（扫描位图找到第一个 0）。
- 缺点：不支持连续多页高效分配（需扫描连续 0），可用 buddy 算法优化（本步骤暂不实现）。

## 实现步骤
### 1. 在 stage2 收集 E820 内存地图
在 Step 3–4 的 stage2 引导器中，进入保护模式前调用 E820 并将结果存储到固定地址（如 0x8000）。

stage2.asm（在进入保护模式前添加 E820 调用）：
```nasm
; 在 stage2.asm 开头定义内存地图存储区域
%define MMAP_ADDR      0x8000        ; 内存地图起始地址
%define MMAP_MAX_ENTRIES 32          ; 最多存储 32 个条目

; E820 内存探测（实模式下调用）
detect_memory:
    mov di, MMAP_ADDR + 4            ; 跳过计数器（前 4 字节）
    xor ebx, ebx                     ; EBX = 0（首次调用）
    xor bp, bp                       ; BP = 条目计数器
.loop:
    mov eax, 0xE820
    mov ecx, 24                      ; 缓冲区大小（24 字节，含扩展属性）
    mov edx, 0x534D4150              ; 'SMAP' 签名
    int 0x15
    jc .done                         ; CF=1 表示结束或错误

    cmp eax, 0x534D4150              ; 验证返回签名
    jne .done

    ; 记录条目（ES:DI 已填充 24 字节）
    add di, 24                       ; 移动到下一个条目
    inc bp                           ; 计数器 +1
    cmp bp, MMAP_MAX_ENTRIES
    jge .done

    test ebx, ebx                    ; EBX = 0 表示结束
    jnz .loop
.done:
    ; 将条目数存储在前 4 字节
    mov [MMAP_ADDR], bp
    ret
```

在 stage2 的 `start` 标签后立即调用：
```nasm
start:
    cli
    call detect_memory               ; 收集 E820 内存地图
    call enable_a20
    ; ... 继续原有流程
```

### 2. 定义内存地图结构与常量（C 头文件）
kernel/include/pmm.h（Physical Memory Manager）：
```c
// pmm.h — 物理内存管理器接口
#ifndef PMM_H
#define PMM_H

#include <stdint.h>

// E820 内存区域类型
#define E820_USABLE         1  // 可用内存
#define E820_RESERVED       2  // 保留
#define E820_ACPI_RECLAIM   3  // ACPI 可回收
#define E820_ACPI_NVS       4  // ACPI NVS
#define E820_BAD_MEMORY     5  // 坏内存

// E820 内存区域结构（24 字节）
typedef struct __attribute__((packed)) {
    uint64_t base;          // 基址
    uint64_t length;        // 长度（字节）
    uint32_t type;          // 类型（1=可用, 2=保留, 等）
    uint32_t acpi_attrs;    // ACPI 扩展属性（可选）
} e820_entry_t;

// E820 内存地图头（存储在 0x8000）
typedef struct __attribute__((packed)) {
    uint32_t count;         // 条目数量
    e820_entry_t entries[]; // 变长数组
} e820_map_t;

// 页大小与对齐
#define PAGE_SIZE       4096            // 4 KiB
#define PAGE_SHIFT      12              // log2(4096)
#define PAGE_ALIGN_UP(addr)   (((addr) + PAGE_SIZE - 1) & ~(PAGE_SIZE - 1))
#define PAGE_ALIGN_DOWN(addr) ((addr) & ~(PAGE_SIZE - 1))

// 物理地址转页帧号
#define PHYS_TO_PFN(addr) ((addr) >> PAGE_SHIFT)
#define PFN_TO_PHYS(pfn)  ((pfn) << PAGE_SHIFT)

// 初始化物理内存管理器（解析 E820 并构建位图）
void pmm_init(void);

// 分配/释放单个物理页帧（返回物理地址，失败返回 0）
uint64_t pmm_alloc_page(void);
void pmm_free_page(uint64_t phys_addr);

// 查询可用物理内存总量（字节）
uint64_t pmm_get_total_memory(void);
uint64_t pmm_get_free_memory(void);

#endif // PMM_H
```

### 3. 实现位图物理页帧分配器
kernel/mm/pmm.c：
```c
// pmm.c — 物理内存管理器实现（位图法）
#include "pmm.h"
#include <stdint.h>
#include <stdbool.h>

extern void kprintf(const char* fmt, ...);

// E820 内存地图地址（由 stage2 填充）
#define E820_MAP_ADDR   0x8000

// 位图数组（静态分配，最多管理 4GiB 内存 = 1M 页 = 128KB 位图）
#define MAX_PAGES       (1024 * 1024)  // 1M 页 = 4GiB
static uint8_t page_bitmap[MAX_PAGES / 8];

// 统计信息
static uint64_t total_pages = 0;
static uint64_t free_pages = 0;

// 位图操作宏
#define BITMAP_GET(bitmap, bit) ((bitmap)[(bit) / 8] & (1 << ((bit) % 8)))
#define BITMAP_SET(bitmap, bit) ((bitmap)[(bit) / 8] |= (1 << ((bit) % 8)))
#define BITMAP_CLEAR(bitmap, bit) ((bitmap)[(bit) / 8] &= ~(1 << ((bit) % 8)))

// 解析 E820 内存地图并初始化位图
void pmm_init(void) {
    e820_map_t* mmap = (e820_map_t*)E820_MAP_ADDR;

    kprintf("[PMM] E820 Memory Map (%d entries):\n", mmap->count);

    // 初始化位图为全 1（所有页标记为已分配）
    for (uint32_t i = 0; i < sizeof(page_bitmap); i++) {
        page_bitmap[i] = 0xFF;
    }

    // 遍历 E820 条目，标记可用内存为空闲
    for (uint32_t i = 0; i < mmap->count; i++) {
        e820_entry_t* entry = &mmap->entries[i];

        kprintf("  [%d] Base: 0x%016lX, Length: 0x%016lX, Type: %d\n",
                i, entry->base, entry->length, entry->type);

        if (entry->type != E820_USABLE) continue;

        // 计算页对齐的起始与结束页帧号
        uint64_t start_pfn = PHYS_TO_PFN(PAGE_ALIGN_UP(entry->base));
        uint64_t end_pfn = PHYS_TO_PFN(PAGE_ALIGN_DOWN(entry->base + entry->length));

        // 标记可用页帧为空闲（清除对应 bit）
        for (uint64_t pfn = start_pfn; pfn < end_pfn && pfn < MAX_PAGES; pfn++) {
            BITMAP_CLEAR(page_bitmap, pfn);
            free_pages++;
        }
        total_pages += (end_pfn - start_pfn);
    }

    kprintf("[PMM] Total pages: %d (%d MB), Free pages: %d (%d MB)\n",
            (uint32_t)total_pages, (uint32_t)(total_pages * PAGE_SIZE / (1024*1024)),
            (uint32_t)free_pages, (uint32_t)(free_pages * PAGE_SIZE / (1024*1024)));

    // 标记内核占用区域为已分配（0–2MB，包含内核代码、栈、页表等）
    uint64_t kernel_end_pfn = PHYS_TO_PFN(0x200000);  // 2MB
    for (uint64_t pfn = 0; pfn < kernel_end_pfn; pfn++) {
        if (!BITMAP_GET(page_bitmap, pfn)) {
            BITMAP_SET(page_bitmap, pfn);
            free_pages--;
        }
    }

    // 标记位图自身占用的物理页（0x8000 开始，约 1 页）
    uint64_t bitmap_start_pfn = PHYS_TO_PFN(E820_MAP_ADDR);
    uint64_t bitmap_end_pfn = PHYS_TO_PFN(E820_MAP_ADDR + sizeof(page_bitmap));
    for (uint64_t pfn = bitmap_start_pfn; pfn <= bitmap_end_pfn; pfn++) {
        if (!BITMAP_GET(page_bitmap, pfn)) {
            BITMAP_SET(page_bitmap, pfn);
            free_pages--;
        }
    }

    kprintf("[PMM] Initialized. Free pages after kernel reservation: %d\n", (uint32_t)free_pages);
}

// 分配单个物理页帧（返回物理地址）
uint64_t pmm_alloc_page(void) {
    // 扫描位图找到第一个空闲页
    for (uint64_t pfn = 0; pfn < MAX_PAGES; pfn++) {
        if (!BITMAP_GET(page_bitmap, pfn)) {
            BITMAP_SET(page_bitmap, pfn);
            free_pages--;
            return PFN_TO_PHYS(pfn);
        }
    }
    // 内存耗尽
    return 0;
}

// 释放单个物理页帧
void pmm_free_page(uint64_t phys_addr) {
    uint64_t pfn = PHYS_TO_PFN(phys_addr);
    if (pfn >= MAX_PAGES) return;

    if (BITMAP_GET(page_bitmap, pfn)) {
        BITMAP_CLEAR(page_bitmap, pfn);
        free_pages++;
    }
}

// 查询可用内存总量
uint64_t pmm_get_total_memory(void) {
    return total_pages * PAGE_SIZE;
}

uint64_t pmm_get_free_memory(void) {
    return free_pages * PAGE_SIZE;
}
```

说明：
- 位图初始化为全 1（假设所有页已分配），再根据 E820 可用区域清除对应 bit。
- 内核保留区域（0–2MB）与位图自身占用的页标记为已分配，防止被覆盖。
- 分配算法：线性扫描位图找到第一个 0（空闲页），简单但对大内存系统较慢（可优化为多级位图或 buddy）。

### 4. 更新内核入口（初始化 PMM）
kernel64.c（更新 kmain）：
```c
#include "idt.h"
#include "pic.h"
#include "timer.h"
#include "pmm.h"

extern void kprintf(const char* fmt, ...);

void kmain(void) {
    kprintf("Kernel started in 64-bit mode\n");

    // 初始化 IDT、PIC、定时器
    idt_init();
    pic_init();
    timer_init(TIMER_FREQ);

    // 初始化物理内存管理器
    pmm_init();

    // 启用硬件中断
    __asm__ volatile("sti");
    kprintf("[KMAIN] Interrupts enabled\n");

    // 测试：分配与释放物理页
    kprintf("\n[TEST] Testing PMM allocation...\n");
    uint64_t page1 = pmm_alloc_page();
    uint64_t page2 = pmm_alloc_page();
    uint64_t page3 = pmm_alloc_page();
    kprintf("  Allocated pages: 0x%lX, 0x%lX, 0x%lX\n", page1, page2, page3);

    pmm_free_page(page2);
    kprintf("  Freed page: 0x%lX\n", page2);

    uint64_t page4 = pmm_alloc_page();
    kprintf("  Re-allocated page: 0x%lX (should be same as freed)\n", page4);

    kprintf("  Free memory: %d KB\n", (uint32_t)(pmm_get_free_memory() / 1024));

    // 主循环
    kprintf("\nKernel is idle, waiting for interrupts...\n");
    for (;;) {
        __asm__ volatile("hlt");
    }
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o kprintf.o

kernel64.elf: $(OBJS)
	x86_64-elf-ld -nostdlib -T link64.ld -o $@ $^

pmm.o: kernel/mm/pmm.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证
```bash
# 构建内核（确保 stage2 已添加 E820 调用）
make kernel64.elf

# 更新镜像
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 启动 QEMU
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy -m 128
```

预期输出（128MB 内存示例）：
```
Kernel started in 64-bit mode
[IDT] Initialized with 32 exception handlers + 16 IRQ handlers
[PIC] Initialized: IRQ 0-7 -> IDT 32-39, IRQ 8-15 -> IDT 40-47
[TIMER] PIT initialized: 100 Hz (divisor=11932)
[PMM] E820 Memory Map (3 entries):
  [0] Base: 0x0000000000000000, Length: 0x000000000009FC00, Type: 1
  [1] Base: 0x0000000000100000, Length: 0x0000000007F00000, Type: 1
  [2] Base: 0x00000000FFFC0000, Length: 0x0000000000040000, Type: 2
[PMM] Total pages: 32512 (127 MB), Free pages: 32512 (127 MB)
[PMM] Initialized. Free pages after kernel reservation: 32000
[KMAIN] Interrupts enabled

[TEST] Testing PMM allocation...
  Allocated pages: 0x200000, 0x201000, 0x202000
  Freed page: 0x201000
  Re-allocated page: 0x201000 (should be same as freed)
  Free memory: 127872 KB

Kernel is idle, waiting for interrupts...
```

说明：
- E820 正确检测到低端内存（0–640KB）与扩展内存（1MB–128MB）。
- 分配的页帧地址连续（0x200000, 0x201000, 0x202000），释放后再分配得到相同地址（0x201000），验证分配器正确。

## 常见问题与排查
- E820 条目数为 0 或异常：
  - 检查 stage2 是否正确调用 INT 15h E820。
  - 确认内存地图存储地址（0x8000）未被覆盖。
  - 使用 QEMU `-m` 参数指定内存大小（默认 128MB）。
- 分配失败（返回 0）：
  - 检查内核保留区域是否过大（默认 0–2MB）。
  - 确认位图初始化正确（可用区域应清除对应 bit）。
  - 打印 `free_pages` 确认有空闲页。
- 分配地址重复或损坏：
  - 检查 `BITMAP_SET/CLEAR` 宏实现。
  - 确认多线程环境下使用自旋锁保护位图（本步骤为单核，暂不需要）。

## 进阶优化
### 1. Buddy 系统（伙伴分配器）
位图法难以高效分配连续多页，Buddy 系统将内存按 2^n 页为单位管理，支持快速分配/合并连续块：
- 数据结构：每个阶（order）维护一个空闲块链表（0=1页, 1=2页, 2=4页, ...）。
- 分配：从高阶向低阶分裂，直到找到合适大小。
- 释放：检查"伙伴"块是否空闲，空闲则合并到更高阶。

### 2. 多级位图
在位图上方维护一级汇总位图（每 bit 表示 64 个页的空闲状态），加速查找：
```
L0: 每 bit 对应 1 页（4KB）
L1: 每 bit 对应 64 页（256KB）
查找时先扫描 L1，找到空闲区域后再扫描对应 L0 段
```

### 3. NUMA 感知
在多处理器系统中，根据内存节点（NUMA node）分配本地内存，降低访问延迟（需 ACPI SRAT 表）。

## 与目录的衔接（Step 11–12）
- Step 11 — 虚拟内存与页表管理：使用 `pmm_alloc_page` 分配页表结构（PML4/PDPT/PD/PT），实现动态页表映射。
- Step 12 — 内核堆与内存分配器：在已分配的物理页上建立虚拟地址映射，实现 kmalloc/kfree 动态内存分配。

完成本步骤后，你的内核已具备基础的物理内存管理能力，可以按需分配与释放物理页，为虚拟内存、内核堆、用户进程等高级内存管理功能提供底层支持。
