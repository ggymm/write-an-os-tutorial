# 从零实现操作系统：Step 18 — 进程/线程模型与地址空间

所属章节：第四章「进程、系统调用与调度」（Step 17–21）

## 本步骤目标与验收标准
在完成任务切换机制后，本步骤将构建完整的进程/线程模型，实现进程地址空间隔离、资源管理与生命周期管理。我们将把 Step 17 的简单任务结构扩展为完整的进程模型，为用户态程序提供独立的虚拟地址空间。

具体目标：
- 区分进程（Process）与线程（Thread）：进程拥有独立地址空间，线程共享进程地址空间。
- 实现进程地址空间管理：为每个进程分配独立的页表（CR3），实现地址空间隔离。
- 定义进程生命周期：创建（fork/exec）、运行、阻塞、退出、僵尸、回收。
- 实现进程控制块（PCB）：管理进程资源（文件描述符、内存映射、信号等）。
- 创建内核线程与用户进程：内核线程共享内核地址空间，用户进程有独立地址空间。
- 实现进程树：父子关系（PPID）、进程组（PGID）、会话（SID）。
- 在 QEMU 中验证：创建多个进程，观察地址空间隔离与资源独立性。

## 为什么需要进程模型
- **资源隔离**：每个进程有独立地址空间，防止互相干扰（一个进程崩溃不影响其他进程）。
- **安全保护**：用户进程无法访问内核内存或其他进程内存。
- **并发抽象**：进程是资源分配的基本单位，线程是调度的基本单位。
- **POSIX 兼容**：提供标准的进程管理接口（fork、exec、wait、exit），便于移植应用程序。

## 知识要点
### 进程 vs 线程
**进程（Process）：**
- 独立的地址空间（独立的页表，CR3 不同）。
- 独立的资源（文件描述符表、信号处理器、工作目录）。
- 进程间通信需要特殊机制（管道、共享内存、消息队列）。
- 创建开销大（需要复制页表、分配资源）。

**线程（Thread）：**
- 共享进程地址空间（同一个 CR3）。
- 共享进程资源（文件描述符、全局变量）。
- 有独立的栈和寄存器状态。
- 创建开销小（只需分配栈）。
- 线程间通信简单（直接访问共享内存）。

**关系：**
- 一个进程至少有一个主线程。
- 多线程进程中，所有线程共享地址空间。
- 本步骤重点实现进程模型，线程模型作为进阶扩展。

### 进程地址空间布局（x86-64）
x86-64 架构支持 48 位虚拟地址（256TB），典型布局：

```
高地址 0xFFFFFFFFFFFFFFFF
+---------------------------+
| 内核空间 (高 128TB)       | 0xFFFF800000000000 - 0xFFFFFFFFFFFFFFFF
| - 内核代码/数据           | 所有进程共享
| - 物理内存直接映射        |
| - 内核堆                  |
| - 设备映射                |
+---------------------------+
| 非规范地址 (不可用)       | 0x0000800000000000 - 0xFFFF7FFFFFFFFFFF
+---------------------------+
| 用户空间 (低 128TB)       | 0x0000000000000000 - 0x00007FFFFFFFFFFF
| - 栈 (向下增长)           | 0x00007FFFFFFFFFFF（顶部）
| - 共享库 (mmap)           | 0x0000700000000000
| - 堆 (向上增长)           | 0x0000000000600000
| - BSS (未初始化数据)      | 0x0000000000400000
| - 数据段 (已初始化数据)   |
| - 代码段 (可执行代码)     | 0x0000000000400000（典型 ELF 加载地址）
+---------------------------+
低地址 0x0000000000000000
```

**关键点：**
- 用户空间与内核空间隔离，Ring 3 无法访问内核空间。
- 进程切换时更新 CR3，切换到新进程的页表。
- 内核空间在所有进程页表中保持一致（方便系统调用）。

### 进程控制块（PCB）
PCB 是操作系统管理进程的核心数据结构，包含：

**1. 标识信息：**
- PID（进程 ID）、PPID（父进程 ID）、PGID（进程组 ID）、SID（会话 ID）。

**2. 调度信息：**
- 进程状态（运行、就绪、阻塞、僵尸）。
- 优先级、时间片、CPU 亲和性。

**3. 内存管理：**
- CR3（页表基址）。
- 内存映射区域（代码段、数据段、堆、栈、mmap）。

**4. 文件系统：**
- 当前工作目录（CWD）。
- 根目录（用于 chroot）。
- 文件描述符表（打开的文件）。

**5. 信号处理：**
- 挂起的信号位图。
- 信号处理器表。

**6. 其他：**
- UID/GID（用户/组 ID）。
- 环境变量。
- 资源限制（RLIMIT）。

### 进程生命周期
```
创建 (fork/exec) → 就绪 (READY) → 运行 (RUNNING) → 阻塞 (BLOCKED) → 就绪
                                        ↓
                                     退出 (exit)
                                        ↓
                                  僵尸 (ZOMBIE) → 回收 (wait)
```

**状态转换：**
- **创建 → 就绪**：`fork()` 或 `exec()` 创建进程，加入就绪队列。
- **就绪 → 运行**：调度器选中，开始执行。
- **运行 → 阻塞**：等待 I/O、信号或其他资源。
- **阻塞 → 就绪**：等待的资源到达（如 I/O 完成）。
- **运行 → 就绪**：时间片用尽或被高优先级任务抢占。
- **运行 → 退出**：调用 `exit()` 或收到 SIGKILL 信号。
- **退出 → 僵尸**：进程终止，但 PCB 保留（等待父进程回收）。
- **僵尸 → 回收**：父进程调用 `wait()` 回收子进程资源。

### 页表复制（Copy-on-Write）
`fork()` 创建子进程时，传统方式需要复制整个地址空间（开销大）。COW 优化：
1. 子进程共享父进程的物理页（页表项指向相同物理地址）。
2. 将父子进程的页表项标记为只读。
3. 当任一进程写入共享页时，触发页错误（Page Fault）。
4. 内核分配新物理页，复制数据，更新页表。

本步骤实现简化版，后续可扩展 COW。

## 实现步骤
### 1. 扩展进程控制块（PCB）
kernel/include/process.h：
```c
// process.h — 进程/线程模型接口
#ifndef PROCESS_H
#define PROCESS_H

#include <stdint.h>
#include <stdbool.h>
#include "task.h"

// 进程状态（扩展）
typedef enum {
    PROC_STATE_READY = 0,      // 就绪
    PROC_STATE_RUNNING,        // 运行中
    PROC_STATE_BLOCKED,        // 阻塞（等待资源）
    PROC_STATE_ZOMBIE,         // 僵尸（已退出，等待回收）
    PROC_STATE_DEAD            // 已回收
} proc_state_t;

// 进程类型
typedef enum {
    PROC_TYPE_KERNEL,          // 内核线程
    PROC_TYPE_USER             // 用户进程
} proc_type_t;

// 内存区域（VMA，虚拟内存区域）
typedef struct vm_area {
    uint64_t start;            // 起始虚拟地址
    uint64_t end;              // 结束虚拟地址
    uint32_t flags;            // 权限标志（读/写/执行）
    struct vm_area* next;      // 链表
} vm_area_t;

// 进程控制块（PCB）
typedef struct process {
    uint32_t pid;              // 进程 ID
    uint32_t ppid;             // 父进程 ID
    uint32_t pgid;             // 进程组 ID
    uint32_t sid;              // 会话 ID
    char name[32];             // 进程名称

    proc_state_t state;        // 进程状态
    proc_type_t type;          // 进程类型（内核/用户）

    // 调度信息
    task_t* main_thread;       // 主线程（任务控制块）
    uint32_t priority;         // 优先级
    uint32_t time_slice;       // 时间片（剩余 ticks）

    // 内存管理
    uint64_t cr3;              // 页表基址（物理地址）
    vm_area_t* vma_list;       // 虚拟内存区域链表
    uint64_t brk;              // 堆顶指针（用于 sbrk）

    // 文件系统
    void* cwd;                 // 当前工作目录（vfs_node_t*）
    void* root;                // 根目录
    void* fd_table[256];       // 文件描述符表

    // 进程树
    struct process* parent;    // 父进程
    struct process* children;  // 子进程链表（头节点）
    struct process* sibling;   // 兄弟进程（同一父进程的下一个子进程）

    // 退出状态
    int exit_code;             // 退出码

    struct process* next;      // 全局进程链表
} process_t;

// 初始化进程管理
void process_init(void);

// 创建内核线程（简化版，无独立地址空间）
process_t* process_create_kernel(const char* name, void (*entry)(void));

// 创建用户进程（独立地址空间）
process_t* process_create_user(const char* name, uint64_t entry_point);

// 获取当前进程
process_t* process_current(void);

// 进程退出
void process_exit(int exit_code);

// 回收僵尸进程
int process_wait(uint32_t pid, int* status);

// 分配虚拟内存区域
vm_area_t* vma_alloc(process_t* proc, uint64_t start, uint64_t end, uint32_t flags);

// 释放虚拟内存区域
void vma_free(process_t* proc, vm_area_t* vma);

#endif // PROCESS_H
```

### 2. 实现进程管理核心
kernel/task/process.c：
```c
// process.c — 进程/线程模型实现
#include "process.h"
#include "kheap.h"
#include "log.h"
#include "vmm.h"
#include "pmm.h"
#include <string.h>

static process_t* current_process = NULL;
static process_t* process_list_head = NULL;
static uint32_t next_pid = 1;

// 获取当前进程
process_t* process_current(void) {
    return current_process;
}

// 创建页表（用户进程）
static uint64_t create_page_table(void) {
    // 分配 PML4 页表
    uint64_t pml4_phys = pmm_alloc_page();
    if (!pml4_phys) return 0;

    // 清空页表
    uint64_t* pml4 = (uint64_t*)phys_to_virt(pml4_phys);
    memset(pml4, 0, 4096);

    // 复制内核空间映射（高半部分）
    // 假设内核页表在全局变量 kernel_pml4 中
    extern uint64_t kernel_pml4;
    uint64_t* kernel_pml4_virt = (uint64_t*)phys_to_virt(kernel_pml4);

    // 复制 PML4 的高 256 项（内核空间）
    for (int i = 256; i < 512; i++) {
        pml4[i] = kernel_pml4_virt[i];
    }

    return pml4_phys;
}

// 创建内核线程
process_t* process_create_kernel(const char* name, void (*entry)(void)) {
    process_t* proc = kmalloc(sizeof(process_t));
    memset(proc, 0, sizeof(process_t));

    proc->pid = next_pid++;
    proc->ppid = current_process ? current_process->pid : 0;
    proc->pgid = proc->pid;
    proc->sid = proc->pid;
    strncpy(proc->name, name, 31);

    proc->state = PROC_STATE_READY;
    proc->type = PROC_TYPE_KERNEL;
    proc->priority = 10;
    proc->time_slice = 10;

    // 内核线程共享内核页表
    extern uint64_t kernel_pml4;
    proc->cr3 = kernel_pml4;

    // 创建主线程
    proc->main_thread = task_create_kernel(name, entry);

    // 加入全局进程链表
    if (!process_list_head) {
        process_list_head = proc;
    } else {
        process_t* tail = process_list_head;
        while (tail->next) tail = tail->next;
        tail->next = proc;
    }

    log_info("Created kernel thread: %s (PID %d)", name, proc->pid);
    return proc;
}

// 创建用户进程（独立地址空间）
process_t* process_create_user(const char* name, uint64_t entry_point) {
    process_t* proc = kmalloc(sizeof(process_t));
    memset(proc, 0, sizeof(process_t));

    proc->pid = next_pid++;
    proc->ppid = current_process ? current_process->pid : 0;
    proc->pgid = proc->pid;
    proc->sid = proc->pid;
    strncpy(proc->name, name, 31);

    proc->state = PROC_STATE_READY;
    proc->type = PROC_TYPE_USER;
    proc->priority = 10;
    proc->time_slice = 10;

    // 创建独立页表
    proc->cr3 = create_page_table();
    if (!proc->cr3) {
        kfree(proc);
        return NULL;
    }

    // 映射用户代码段（0x400000，4MB）
    // 这里简化处理，实际应从 ELF 加载
    vma_alloc(proc, 0x400000, 0x400000 + 0x400000,
              PAGE_PRESENT | PAGE_WRITE | PAGE_USER);

    // 映射用户栈（0x7FFFFFFFE000，8KB）
    vma_alloc(proc, 0x7FFFFFFFE000, 0x8000000000000,
              PAGE_PRESENT | PAGE_WRITE | PAGE_USER);

    // 设置堆起始地址
    proc->brk = 0x600000;

    // 创建主线程（用户态）
    // 实际实现需要设置用户态上下文（CS=0x23, SS=0x1B）
    // 这里简化为内核线程，Step 19/22 会完善
    proc->main_thread = task_create_kernel(name, (void*)entry_point);

    // 加入进程链表
    if (!process_list_head) {
        process_list_head = proc;
    } else {
        process_t* tail = process_list_head;
        while (tail->next) tail = tail->next;
        tail->next = proc;
    }

    log_info("Created user process: %s (PID %d, CR3=0x%x)",
             name, proc->pid, proc->cr3);
    return proc;
}

// 进程退出
void process_exit(int exit_code) {
    if (!current_process) return;

    current_process->state = PROC_STATE_ZOMBIE;
    current_process->exit_code = exit_code;

    log_info("Process %s (PID %d) exited with code %d",
             current_process->name, current_process->pid, exit_code);

    // 触发调度，切换到其他进程
    schedule();
}

// 回收僵尸进程
int process_wait(uint32_t pid, int* status) {
    // 查找目标进程
    process_t* proc = process_list_head;
    while (proc) {
        if (proc->pid == pid && proc->state == PROC_STATE_ZOMBIE) {
            if (status) *status = proc->exit_code;

            // 释放资源
            if (proc->type == PROC_TYPE_USER) {
                // 释放用户页表（简化，实际需递归释放所有页表）
                pmm_free_page(proc->cr3);
            }

            // 释放 VMA
            vm_area_t* vma = proc->vma_list;
            while (vma) {
                vm_area_t* next = vma->next;
                kfree(vma);
                vma = next;
            }

            // 标记为已回收
            proc->state = PROC_STATE_DEAD;

            log_info("Process %s (PID %d) reaped", proc->name, proc->pid);
            return 0;
        }
        proc = proc->next;
    }

    return -1;  // 未找到或未僵尸
}

// 分配虚拟内存区域
vm_area_t* vma_alloc(process_t* proc, uint64_t start, uint64_t end, uint32_t flags) {
    vm_area_t* vma = kmalloc(sizeof(vm_area_t));
    vma->start = start;
    vma->end = end;
    vma->flags = flags;
    vma->next = proc->vma_list;
    proc->vma_list = vma;

    // 实际映射物理页（简化版，按页映射）
    for (uint64_t addr = start; addr < end; addr += 4096) {
        uint64_t phys = pmm_alloc_page();
        if (phys) {
            vmm_map_page(addr, phys, flags);
        }
    }

    return vma;
}

// 释放虚拟内存区域
void vma_free(process_t* proc, vm_area_t* vma) {
    // 从链表中移除
    if (proc->vma_list == vma) {
        proc->vma_list = vma->next;
    } else {
        vm_area_t* prev = proc->vma_list;
        while (prev && prev->next != vma) prev = prev->next;
        if (prev) prev->next = vma->next;
    }

    // 释放物理页
    for (uint64_t addr = vma->start; addr < vma->end; addr += 4096) {
        uint64_t phys = vmm_virt_to_phys(addr);
        if (phys) pmm_free_page(phys);
        vmm_unmap_page(addr);
    }

    kfree(vma);
}

// 初始化进程管理
void process_init(void) {
    current_process = NULL;
    process_list_head = NULL;
    log_info("Process management initialized");
}
```

### 3. 更新调度器（支持进程切换）
kernel/task/task.c（更新 schedule 函数）：
```c
void schedule(void) {
    if (!ready_queue_head) return;

    task_t* next_task = ready_queue_head;

    // 获取下一个任务对应的进程
    process_t* next_proc = process_list_head;
    while (next_proc) {
        if (next_proc->main_thread == next_task) break;
        next_proc = next_proc->next;
    }

    // 如果当前任务仍然就绪，放回队尾
    if (current_task && current_task->state == TASK_RUNNING) {
        current_task->state = TASK_READY;
        ready_queue_tail->next = current_task;
        ready_queue_tail = current_task;
        current_task->next = NULL;
    }

    // 从队列头取出新任务
    ready_queue_head = next_task->next;
    if (!ready_queue_head) ready_queue_tail = NULL;

    next_task->state = TASK_RUNNING;

    task_t* old_task = current_task;
    current_task = next_task;

    // 更新当前进程
    current_process = next_proc;

    // 切换地址空间（如果是用户进程）
    if (next_proc && next_proc->cr3) {
        __asm__ volatile("mov %%rax, %%cr3" : : "a"(next_proc->cr3));
    }

    // 更新 TSS
    tss_set_rsp0(current_task->kernel_stack_top);

    // 执行上下文切换
    if (old_task) {
        switch_to(old_task, next_task);
    } else {
        // 首次切换
        __asm__ volatile(
            "mov rsp, %0\n"
            "push %1\n"
            "push %2\n"
            "popfq\n"
            "ret"
            : : "r"(next_task->context.rsp),
                "r"(next_task->context.rflags),
                "r"(next_task->context.rip)
        );
    }
}
```

### 4. 更新内核入口（测试进程模型）
kernel64.c（更新 kmain）：
```c
#include "process.h"

// 测试内核线程 1
void kernel_thread1(void) {
    int count = 0;
    while (1) {
        log_info("[Kernel Thread 1] PID=%d, count=%d",
                 process_current()->pid, count++);
        for (volatile int i = 0; i < 10000000; i++);
    }
}

// 测试内核线程 2
void kernel_thread2(void) {
    int count = 0;
    while (1) {
        log_info("[Kernel Thread 2] PID=%d, count=%d",
                 process_current()->pid, count++);
        for (volatile int i = 0; i < 10000000; i++);
    }
}

void kmain(void) {
    // 初始化 TTY
    tty_init();
    tty_set_color(VGA_COLOR_LIGHT_CYAN, VGA_COLOR_BLACK);
    tty_puts("=== Step 18: Process/Thread Model & Address Space ===\n");
    tty_puts("=== Chapter 4: Processes, Syscalls & Scheduling ===\n\n");

    // 初始化日志系统
    log_init();
    log_info("Kernel started in 64-bit mode");

    // 初始化基础设施
    idt_init();
    pic_init();
    timer_init(TIMER_FREQ);
    pmm_init();
    vmm_init();
    kheap_init();

    __asm__ volatile("sti");
    log_info("Interrupts enabled");

    // 初始化设备驱动
    keyboard_init();
    if (ata_init()) ata_register_block_device();
    vfs_init();
    fat32_register();

    // 初始化任务与进程管理
    log_info("=== Initializing Process Management ===");
    tss_init();
    task_init();
    process_init();

    // 创建内核线程
    process_create_kernel("kthread1", kernel_thread1);
    process_create_kernel("kthread2", kernel_thread2);

    log_info("Starting scheduler...");

    // 启动调度器
    schedule();

    // 不应到达这里
    log_error("Scheduler returned unexpectedly!");
    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kheap.o \
       serial.o log.o keyboard.o tty.o ata.o block.o vfs.o fat32.o \
       switch.o tss.o task.o process.o

process.o: kernel/task/process.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证（QEMU）
```bash
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy -serial stdio
```

预期输出（串口日志）：
```
[0ms] [INFO] Log system initialized (115200 baud)
[1ms] [INFO] Kernel started in 64-bit mode
[15ms] [INFO] Interrupts enabled
[22ms] [INFO] === Initializing Process Management ===
[22ms] [INFO] Process management initialized
[23ms] [INFO] Created kernel thread: kthread1 (PID 1)
[23ms] [INFO] Created kernel thread: kthread2 (PID 2)
[24ms] [INFO] Starting scheduler...
[100ms] [INFO] [Kernel Thread 1] PID=1, count=0
[200ms] [INFO] [Kernel Thread 2] PID=2, count=0
[300ms] [INFO] [Kernel Thread 1] PID=1, count=1
[400ms] [INFO] [Kernel Thread 2] PID=2, count=1
...
```

## 常见问题与排查
- 页错误（Page Fault）：
  - 检查用户页表映射是否正确。
  - 确认内核空间在所有进程页表中一致。
  - 验证 CR3 切换是否正确。
- 进程地址空间冲突：
  - 确保每个进程有独立的 PML4 页表。
  - 检查 VMA 分配是否重叠。
- 资源泄漏：
  - 进程退出时释放所有物理页。
  - 回收僵尸进程的 PCB。

## 进阶扩展
### 1. Fork/Exec 系统调用
- `fork()`：复制父进程地址空间，创建子进程。
- `exec()`：替换当前进程地址空间，加载新程序。

### 2. Copy-on-Write（COW）
- Fork 时共享物理页，延迟复制。
- 写入时触发页错误，分配新页。

### 3. 多线程支持
- 线程共享进程地址空间。
- 使用 `clone()` 系统调用创建线程。

### 4. 进程间通信（IPC）
- 管道（Pipe）、消息队列（Message Queue）。
- 共享内存（Shared Memory）、信号（Signal）。

## 本步骤承上启下
**承接 Step 17：**
- 任务切换机制是进程切换的基础。
- 扩展任务结构为完整进程模型。

**为后续步骤奠基：**
- **Step 19**：系统调用将基于进程模型，从用户态陷入内核态。
- **Step 20**：调度器将根据进程优先级与时间片进行调度。
- **Step 22**：ELF 加载器将创建用户进程，加载可执行文件。

完成本步骤后，操作系统具备了完整的进程管理能力，支持进程地址空间隔离、资源管理与生命周期控制。下一步将实现系统调用接口，打通用户态与内核态的桥梁。
