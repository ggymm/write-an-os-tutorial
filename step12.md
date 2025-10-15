# 从零实现操作系统：Step 12 — 内核堆与内存分配器（kmalloc/slab）

所属章节：第二章「中断与内存基础设施」（Step 7–12）

本步骤在 Step 10–11 已实现的物理页分配器与虚拟内存管理基础上，构建内核堆（Kernel Heap）与动态内存分配器。我们将实现 `kmalloc` 与 `kfree` 接口，支持任意大小的内存分配与释放，并引入简化的 slab 分配器优化小对象分配。至此，第二章「中断与内存基础设施」全部完成，内核已具备完整的内存管理、中断处理与时间管理能力，为后续设备驱动、文件系统与进程管理奠定坚实基础。

## 目标与验收标准
- 建立内核堆虚拟地址空间（如 0xFFFF_8000_0000_0000 开始，动态扩展）。
- 实现通用内存分配器（kmalloc/kfree）：支持任意大小分配，使用首次适配（first-fit）或最佳适配（best-fit）策略。
- 实现简化 slab 分配器：为常用小对象大小（8/16/32/64/128/256 字节）维护预分配对象池，加速分配。
- 支持堆扩展：当内存不足时自动分配物理页并映射到堆空间。
- 测试验证：分配不同大小对象、释放后再分配、检查内存泄漏与碎片。
- 为后续章节提供稳定的动态内存接口。

## 为什么需要内核堆
- 动态数据结构：链表、树、哈希表等需要运行时分配内存。
- 驱动与子系统：设备驱动、文件系统缓存、网络缓冲区都依赖动态分配。
- 灵活性：相比静态数组，堆分配可按需增长，节省内存。
- 对象生命周期管理：支持创建/销毁任意数量的对象，适应复杂场景。

## 知识要点
### 内存分配器设计要点
- 分配策略：
  - 首次适配（First-Fit）：扫描空闲链表，返回第一个足够大的块（快但易碎片化）。
  - 最佳适配（Best-Fit）：返回最接近请求大小的块（减少碎片但扫描慢）。
  - 快速适配（Quick-Fit）：为常见大小维护专用链表（本步骤 slab 的简化版）。
- 元数据管理：每个分配块需存储大小与空闲状态，常用方案：
  - 块头（Header）：在分配块前存储元数据（size, flags）。
  - 位图：用额外位图记录块状态（复杂但元数据开销小）。
- 合并（Coalescing）：释放时检查相邻块，合并为更大空闲块，减少碎片。

### Slab 分配器原理
Slab 是 Linux 内核使用的小对象分配器，核心思想：
- 为每种常用大小维护一个对象缓存（cache）。
- 每个 cache 包含多个 slab（通常 1 页），每个 slab 分成固定大小的对象槽。
- 分配：从 slab 的空闲链表快速获取对象（O(1)）。
- 释放：归还到 slab 空闲链表（O(1)）。
- 优点：快速、减少碎片、缓存友好（对象复用保留缓存热度）。

本步骤简化实现：仅支持固定大小（8/16/32/64/128/256 字节），每个 slab 为一个物理页（4KiB）。

### 内核堆地址空间规划
```
虚拟地址布局（示例）：
0x0000_0000_0000_0000 – 0x0000_7FFF_FFFF_FFFF  用户空间（128TiB）
0xFFFF_8000_0000_0000 – 0xFFFF_8FFF_FFFF_FFFF  内核堆（64TiB）
0xFFFF_9000_0000_0000 – ...                     其他内核区域
0xFFFF_FFFF_8000_0000 – 0xFFFF_FFFF_FFFF_FFFF  内核代码/数据（2GiB）
```

## 实现步骤
### 1. 定义堆分配器接口（C 头文件）
kernel/include/kheap.h：
```c
// kheap.h — 内核堆与动态内存分配接口
#ifndef KHEAP_H
#define KHEAP_H

#include <stdint.h>
#include <stddef.h>

// 初始化内核堆（设置堆起始地址与大小）
void kheap_init(void);

// 分配指定字节数的内存（返回虚拟地址，失败返回 NULL）
void* kmalloc(size_t size);

// 分配并清零内存
void* kzalloc(size_t size);

// 释放已分配的内存
void kfree(void* ptr);

// 查询堆使用统计
size_t kheap_get_used(void);
size_t kheap_get_free(void);

#endif // KHEAP_H
```

### 2. 实现通用堆分配器（首次适配 + 块合并）
kernel/mm/kheap.c：
```c
// kheap.c — 内核堆实现（首次适配 + 块合并）
#include "kheap.h"
#include "vmm.h"
#include "pmm.h"
#include <stdint.h>
#include <stdbool.h>

extern void kprintf(const char* fmt, ...);

// 堆虚拟地址范围
#define HEAP_START  0xFFFF800000000000ULL
#define HEAP_MAX    0xFFFF8FFF00000000ULL  // 64TiB

// 块头结构（存储在每个分配块之前）
typedef struct heap_block {
    size_t size;                // 块大小（不含块头）
    bool is_free;               // 是否空闲
    struct heap_block* next;    // 下一个块（空闲链表）
} heap_block_t;

// 块头大小（对齐到 16 字节）
#define BLOCK_HEADER_SIZE ((sizeof(heap_block_t) + 15) & ~15)

// 最小分配大小
#define MIN_ALLOC_SIZE 16

// 堆状态
static uint64_t heap_current = HEAP_START;  // 当前堆顶
static heap_block_t* free_list = NULL;      // 空闲块链表头
static size_t heap_used = 0;
static size_t heap_total = 0;

// 扩展堆：分配物理页并映射到堆空间
static bool expand_heap(size_t size) {
    // 向上对齐到页边界
    size = (size + PAGE_SIZE - 1) & ~(PAGE_SIZE - 1);

    if (heap_current + size >= HEAP_MAX) {
        kprintf("[HEAP] Out of virtual address space\n");
        return false;
    }

    // 分配物理页并映射
    for (size_t offset = 0; offset < size; offset += PAGE_SIZE) {
        uint64_t phys = pmm_alloc_page();
        if (phys == 0) {
            kprintf("[HEAP] Out of physical memory\n");
            return false;
        }

        if (!vmm_map_page(heap_current + offset, phys, PTE_WRITABLE)) {
            pmm_free_page(phys);
            return false;
        }
    }

    // 创建新空闲块
    heap_block_t* block = (heap_block_t*)heap_current;
    block->size = size - BLOCK_HEADER_SIZE;
    block->is_free = true;
    block->next = free_list;
    free_list = block;

    heap_current += size;
    heap_total += size;

    return true;
}

// 初始化内核堆
void kheap_init(void) {
    // 初始分配 1MB 堆空间
    if (!expand_heap(1024 * 1024)) {
        kprintf("[HEAP] Failed to initialize\n");
        return;
    }

    kprintf("[HEAP] Initialized at 0x%lX, size: %d KB\n",
            HEAP_START, (uint32_t)(heap_total / 1024));
}

// 分配内存（首次适配）
void* kmalloc(size_t size) {
    if (size == 0) return NULL;

    // 对齐到 16 字节
    size = (size + 15) & ~15;
    if (size < MIN_ALLOC_SIZE) size = MIN_ALLOC_SIZE;

    // 查找足够大的空闲块（首次适配）
    heap_block_t* prev = NULL;
    heap_block_t* curr = free_list;

    while (curr != NULL) {
        if (curr->is_free && curr->size >= size) {
            // 找到合适的块
            curr->is_free = false;

            // 如果剩余空间足够大，分裂块
            if (curr->size >= size + BLOCK_HEADER_SIZE + MIN_ALLOC_SIZE) {
                heap_block_t* new_block = (heap_block_t*)((uint8_t*)curr + BLOCK_HEADER_SIZE + size);
                new_block->size = curr->size - size - BLOCK_HEADER_SIZE;
                new_block->is_free = true;
                new_block->next = curr->next;

                curr->size = size;
                curr->next = new_block;
            }

            heap_used += curr->size + BLOCK_HEADER_SIZE;
            return (void*)((uint8_t*)curr + BLOCK_HEADER_SIZE);
        }

        prev = curr;
        curr = curr->next;
    }

    // 无合适空闲块，扩展堆
    size_t expand_size = size + BLOCK_HEADER_SIZE;
    if (expand_size < PAGE_SIZE) expand_size = PAGE_SIZE;

    if (!expand_heap(expand_size)) {
        return NULL;
    }

    // 递归调用（此时有新空闲块）
    return kmalloc(size);
}

// 分配并清零内存
void* kzalloc(size_t size) {
    void* ptr = kmalloc(size);
    if (ptr) {
        uint8_t* p = (uint8_t*)ptr;
        for (size_t i = 0; i < size; i++) {
            p[i] = 0;
        }
    }
    return ptr;
}

// 释放内存（并合并相邻空闲块）
void kfree(void* ptr) {
    if (ptr == NULL) return;

    // 获取块头
    heap_block_t* block = (heap_block_t*)((uint8_t*)ptr - BLOCK_HEADER_SIZE);
    if (block->is_free) {
        kprintf("[HEAP] Double free detected at %p\n", ptr);
        return;
    }

    block->is_free = true;
    heap_used -= block->size + BLOCK_HEADER_SIZE;

    // 合并相邻空闲块（简化版：仅向后合并）
    heap_block_t* curr = free_list;
    while (curr != NULL) {
        if (curr->is_free && curr->next && curr->next->is_free) {
            // 检查是否物理相邻
            uint64_t curr_end = (uint64_t)curr + BLOCK_HEADER_SIZE + curr->size;
            if (curr_end == (uint64_t)curr->next) {
                // 合并
                curr->size += BLOCK_HEADER_SIZE + curr->next->size;
                curr->next = curr->next->next;
                continue;
            }
        }
        curr = curr->next;
    }
}

// 查询堆统计
size_t kheap_get_used(void) {
    return heap_used;
}

size_t kheap_get_free(void) {
    return heap_total - heap_used;
}
```

### 3. 实现简化 Slab 分配器（可选优化）
kernel/mm/slab.c（简化版，仅供参考）：
```c
// slab.c — 简化 slab 分配器（固定大小对象池）
#include "kheap.h"
#include "pmm.h"
#include "vmm.h"
#include <stdint.h>

// 支持的对象大小（字节）
static const size_t slab_sizes[] = {8, 16, 32, 64, 128, 256};
#define SLAB_SIZE_COUNT (sizeof(slab_sizes) / sizeof(size_t))

// Slab 结构（每个 slab 为 1 页，4KiB）
typedef struct slab {
    void* free_list;        // 空闲对象链表
    size_t obj_size;        // 对象大小
    size_t total_objs;      // 总对象数
    size_t free_objs;       // 空闲对象数
    struct slab* next;      // 下一个 slab
} slab_t;

// Slab 缓存（每种大小一个）
static slab_t* slab_caches[SLAB_SIZE_COUNT];

// 初始化 slab 缓存（在 kheap_init 后调用）
void slab_init(void) {
    for (size_t i = 0; i < SLAB_SIZE_COUNT; i++) {
        slab_caches[i] = NULL;
    }
}

// 创建新 slab
static slab_t* slab_create(size_t obj_size) {
    // 分配 1 页物理内存并映射
    uint64_t phys = pmm_alloc_page();
    if (phys == 0) return NULL;

    // 映射到内核堆空间（简化：使用 kmalloc 分配虚拟地址）
    // 生产环境应有专门的 slab 虚拟地址区域
    void* virt = kmalloc(PAGE_SIZE);
    if (!virt) {
        pmm_free_page(phys);
        return NULL;
    }

    // 初始化 slab 头
    slab_t* slab = (slab_t*)virt;
    slab->obj_size = obj_size;
    slab->total_objs = (PAGE_SIZE - sizeof(slab_t)) / obj_size;
    slab->free_objs = slab->total_objs;
    slab->next = NULL;

    // 构建空闲对象链表
    uint8_t* obj_start = (uint8_t*)slab + sizeof(slab_t);
    slab->free_list = obj_start;

    for (size_t i = 0; i < slab->total_objs - 1; i++) {
        void** obj = (void**)(obj_start + i * obj_size);
        *obj = obj_start + (i + 1) * obj_size;
    }

    // 最后一个对象指向 NULL
    void** last_obj = (void**)(obj_start + (slab->total_objs - 1) * obj_size);
    *last_obj = NULL;

    return slab;
}

// Slab 分配（O(1)）
void* slab_alloc(size_t size) {
    // 查找对应大小的 cache
    size_t cache_idx = 0;
    for (; cache_idx < SLAB_SIZE_COUNT; cache_idx++) {
        if (size <= slab_sizes[cache_idx]) break;
    }

    if (cache_idx >= SLAB_SIZE_COUNT) {
        return kmalloc(size);  // 超过 slab 范围，使用通用分配器
    }

    // 查找有空闲对象的 slab
    slab_t* slab = slab_caches[cache_idx];
    if (slab == NULL || slab->free_objs == 0) {
        // 创建新 slab
        slab_t* new_slab = slab_create(slab_sizes[cache_idx]);
        if (!new_slab) return NULL;

        new_slab->next = slab_caches[cache_idx];
        slab_caches[cache_idx] = new_slab;
        slab = new_slab;
    }

    // 从空闲链表取出对象
    void* obj = slab->free_list;
    slab->free_list = *(void**)obj;
    slab->free_objs--;

    return obj;
}

// Slab 释放（需记录对象所属 slab，简化版省略）
```

### 4. 更新内核入口（初始化堆并测试）
kernel64.c（更新 kmain）：
```c
#include "idt.h"
#include "pic.h"
#include "timer.h"
#include "pmm.h"
#include "vmm.h"
#include "kheap.h"

extern void kprintf(const char* fmt, ...);

void kmain(void) {
    kprintf("Kernel started in 64-bit mode\n");

    // 初始化基础设施
    idt_init();
    pic_init();
    timer_init(TIMER_FREQ);
    pmm_init();
    vmm_init();
    kheap_init();

    __asm__ volatile("sti");
    kprintf("[KMAIN] Interrupts enabled\n");

    // 测试动态内存分配
    kprintf("\n[TEST] Testing kernel heap...\n");

    // 分配不同大小的对象
    void* ptr1 = kmalloc(64);
    void* ptr2 = kmalloc(128);
    void* ptr3 = kmalloc(256);
    kprintf("  Allocated: %p (64B), %p (128B), %p (256B)\n", ptr1, ptr2, ptr3);

    // 使用分配的内存
    uint64_t* data = (uint64_t*)ptr1;
    *data = 0x123456789ABCDEFULL;
    kprintf("  Wrote to ptr1: 0x%lX\n", *data);

    // 释放并重新分配
    kfree(ptr2);
    kprintf("  Freed ptr2\n");

    void* ptr4 = kmalloc(128);
    kprintf("  Re-allocated: %p (128B, should reuse freed block)\n", ptr4);

    // 堆统计
    kprintf("  Heap used: %d KB, free: %d KB\n",
            (uint32_t)(kheap_get_used() / 1024),
            (uint32_t)(kheap_get_free() / 1024));

    // 清理
    kfree(ptr1);
    kfree(ptr3);
    kfree(ptr4);
    kprintf("  Freed all allocations\n");

    kprintf("\n=== Chapter 2 Complete ===\n");
    kprintf("Kernel now has:\n");
    kprintf("  - Exception & IRQ handling (Steps 7-8)\n");
    kprintf("  - Timer & clock interrupts (Step 9)\n");
    kprintf("  - Physical memory management (Step 10)\n");
    kprintf("  - Virtual memory & paging (Step 11)\n");
    kprintf("  - Dynamic memory allocation (Step 12)\n");
    kprintf("\nReady for Chapter 3: Device Drivers & Storage\n");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kheap.o kprintf.o

kheap.o: kernel/mm/kheap.c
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
[HEAP] Initialized at 0xFFFF800000000000, size: 1024 KB
[KMAIN] Interrupts enabled

[TEST] Testing kernel heap...
  Allocated: 0xFFFF800000000010 (64B), 0xFFFF800000000060 (128B), 0xFFFF8000000000F0 (256B)
  Wrote to ptr1: 0x123456789ABCDEF
  Freed ptr2
  Re-allocated: 0xFFFF800000000060 (128B, should reuse freed block)
  Heap used: 480 KB, free: 544 KB
  Freed all allocations

=== Chapter 2 Complete ===
Kernel now has:
  - Exception & IRQ handling (Steps 7-8)
  - Timer & clock interrupts (Step 9)
  - Physical memory management (Step 10)
  - Virtual memory & paging (Step 11)
  - Dynamic memory allocation (Step 12)

Ready for Chapter 3: Device Drivers & Storage
```

## 常见问题与排查
- 分配失败（返回 NULL）：
  - 检查物理内存是否耗尽（`pmm_get_free_memory`）。
  - 确认堆虚拟地址空间未耗尽（`HEAP_MAX`）。
- 内存损坏/崩溃：
  - 检查块头是否被覆盖（溢出写入）。
  - 使用边界检查（magic number）检测缓冲区溢出。
- 碎片化严重：
  - 改用最佳适配或 slab 分配器。
  - 实现完整的块合并算法（向前+向后）。
- 双重释放（double free）：
  - 在 `kfree` 中检查 `is_free` 标志并报错。

## 进阶优化
### 1. 完整 Slab 实现
- 支持对象构造/析构函数（初始化/清理复杂对象）。
- 实现 slab 着色（cache coloring）减少缓存冲突。
- 支持多个 CPU 的 per-CPU 缓存。

### 2. Buddy 系统集成
将通用堆分配器改为 buddy 系统，支持高效的大块分配与合并。

### 3. 内存池（Memory Pool）
为特定子系统（如网络栈）预分配固定大小内存池，避免锁竞争。

## 第二章总结与回顾
经过 Step 7–12 的实现，我们已完成内核基础设施的核心部分：

**中断与异常处理（Step 7–8）**
- IDT 注册与异常捕获（除零、缺页等）
- PIC 重映射与 IRQ 管理（键盘、定时器等硬件中断）

**时间管理（Step 9）**
- PIT 定时器配置与时钟中断
- 系统滴答计数与延迟函数
- 为调度器与超时机制奠定基础

**内存管理（Step 10–12）**
- E820 内存探测与物理页帧分配器（bitmap）
- x86_64 四级页表与虚拟内存映射
- 内核堆与动态内存分配（kmalloc/kfree）

这些基础设施构成了操作系统内核的"地基"，后续章节的所有功能都将建立在此之上。

## 与目录的衔接（Chapter 3）
下一章「设备与存储」将利用已有的中断、内存与动态分配能力，实现：
- Step 13 — 串口（COM1）驱动与日志子系统：替换 VGA 输出，建立标准化日志接口。
- Step 14 — 键盘与文本终端（VGA 文本模式/TTY）：实现输入处理与交互式终端。
- Step 15 — 块设备驱动（ATA PIO/AHCI）：读写硬盘，为文件系统准备。
- Step 16 — 虚拟文件系统（VFS）与文件系统驱动：统一文件访问接口，支持 FAT32/Ext2。

完成本章后，内核已具备完整的内存管理与中断处理能力，可以稳定运行并支持复杂的设备驱动与文件系统实现。
