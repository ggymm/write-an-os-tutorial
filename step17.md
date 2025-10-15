# 从零实现操作系统：Step 17 — 任务切换与上下文保存（TSS/中断栈）

所属章节：第四章「进程、系统调用与调度」（Step 17–21）

## 章节概述与前三章回顾
经过前三章的构建，我们已经完成了一个功能完整的单任务操作系统内核：

**第一章「引导与进入内核」（Step 1–6）：**
- ✅ 从 BIOS 引导进入保护模式、长模式
- ✅ 解析 ELF 内核并跳转到 64 位 C 代码
- ✅ 建立基本的分页机制与内核运行环境

**第二章「中断与内存基础设施」（Step 7–12）：**
- ✅ IDT 异常处理与 PIC 中断管理
- ✅ 定时器（PIT）提供时钟中断
- ✅ E820 内存探测与物理页帧分配器
- ✅ 四级页表虚拟内存管理
- ✅ 内核堆与动态内存分配（kmalloc/kfree）

**第三章「设备与存储」（Step 13–16）：**
- ✅ 串口驱动与日志子系统（调试输出）
- ✅ 键盘驱动与 TTY 终端（用户交互）
- ✅ ATA PIO 块设备驱动（持久化存储）
- ✅ VFS 与 FAT32 文件系统（统一文件访问）

**第四章目标：多任务操作系统**
现在我们拥有了完整的 I/O 能力、内存管理和文件系统，但操作系统仍然是单任务的——只有一个内核线程在运行。第四章将实现操作系统的核心特性：**多任务并发**。我们将学习如何：
- 保存和恢复任务上下文（寄存器状态）
- 实现任务切换机制（从任务 A 切换到任务 B）
- 构建进程/线程模型（独立地址空间、共享资源）
- 设计系统调用接口（用户态与内核态通信）
- 实现调度器（公平分配 CPU 时间）
- 提供同步原语（锁、信号量，防止竞态条件）

本步骤（Step 17）是第四章的基石，将实现**任务切换的底层机制**。

## 本步骤目标与验收标准
本步骤将实现 x86-64 架构的任务切换基础设施，包括上下文保存/恢复、TSS（任务状态段）配置和栈切换机制。这是多任务操作系统的核心，为后续进程模型、调度器和系统调用提供底层支持。

具体目标：
- 定义任务上下文结构（CPU 寄存器状态：RIP、RSP、RFLAGS、通用寄存器）。
- 实现上下文保存/恢复函数（汇编实现，保存/恢复所有寄存器）。
- 配置 TSS（Task State Segment）：设置内核栈指针（RSP0）、特权级切换栈。
- 实现简单的任务切换函数：`switch_to(old_task, new_task)`。
- 创建两个内核线程，通过定时器中断触发任务切换，验证上下文切换正确性。
- 在 QEMU 中验证：两个任务交替打印消息，证明任务切换成功。

## 为什么需要任务切换
- **并发执行**：多个任务共享 CPU 时间，提升系统吞吐量。
- **响应性**：长任务不会阻塞短任务，提升用户体验（如后台下载不影响前台编辑）。
- **资源隔离**：每个任务有独立栈和寄存器状态，互不干扰。
- **特权级切换**：用户态程序通过系统调用进入内核态，返回时恢复用户态上下文。

## 知识要点
### x86-64 任务上下文
任务上下文是 CPU 执行任务时的完整状态，包括：

**1. 程序计数器（RIP）**
- 指向下一条待执行指令的地址。
- 切换任务时保存旧任务的 RIP，恢复新任务的 RIP。

**2. 栈指针（RSP、RBP）**
- RSP：当前栈顶指针。
- RBP：栈帧基址指针（用于函数调用）。
- 每个任务有独立的内核栈（避免栈冲突）。

**3. 通用寄存器（RAX、RBX、RCX、RDX、RSI、RDI、R8–R15）**
- 保存任务的计算状态。
- 切换时必须保存所有通用寄存器。

**4. 段寄存器（CS、SS、DS、ES、FS、GS）**
- x86-64 长模式下大部分段寄存器无效，但 CS/SS 用于特权级。
- FS/GS 可用于 TLS（线程本地存储）。

**5. 标志寄存器（RFLAGS）**
- 保存 CPU 状态标志（进位、零、中断使能等）。

**6. 控制寄存器（CR3）**
- 页表基址寄存器。
- 切换进程时需切换 CR3（切换地址空间）。
- 内核线程共享内核地址空间，CR3 可不变。

### TSS（Task State Segment）
TSS 是 x86 架构用于任务管理的数据结构。在 x86-64 中，TSS 简化为存储特权级切换时的栈指针。

**TSS 结构（x86-64，104 字节）：**
```c
typedef struct {
    uint32_t reserved0;
    uint64_t rsp0;       // 特权级 0（内核）栈指针
    uint64_t rsp1;       // 特权级 1 栈指针（未使用）
    uint64_t rsp2;       // 特权级 2 栈指针（未使用）
    uint64_t reserved1;
    uint64_t ist[7];     // 中断栈表（Interrupt Stack Table）
    uint64_t reserved2;
    uint16_t reserved3;
    uint16_t iomap_base; // I/O 权限位图基址
} __attribute__((packed)) tss_t;
```

**TSS 的作用：**
- **特权级切换**：用户态（Ring 3）通过中断/系统调用进入内核态（Ring 0）时，CPU 自动从 TSS.rsp0 加载内核栈指针。
- **中断栈表（IST）**：为特定中断（如双重错误、NMI）分配独立栈，防止栈溢出。

**TSS 配置步骤：**
1. 在 GDT 中添加 TSS 描述符（类型 0x89，长度 104 字节）。
2. 使用 `ltr` 指令加载 TSS 选择子。
3. 任务切换时更新 TSS.rsp0 为新任务的内核栈。

### 任务切换流程
任务切换分为两种：
1. **自愿切换**：任务调用 `yield()` 主动放弃 CPU。
2. **抢占切换**：定时器中断强制切换（时间片用尽）。

**切换步骤：**
```
1. 保存旧任务上下文：
   - 将所有寄存器（RAX, RBX, ..., RIP, RSP, RFLAGS）保存到旧任务的上下文结构。

2. 切换栈指针：
   - 将 RSP 切换到新任务的内核栈。

3. 恢复新任务上下文：
   - 从新任务的上下文结构恢复所有寄存器。

4. 更新 TSS（如果切换到用户态）：
   - 设置 TSS.rsp0 为新任务的内核栈（用于下次系统调用）。

5. 跳转到新任务：
   - 通过 ret 指令跳转到新任务的 RIP（恢复的返回地址）。
```

### 中断栈帧
当中断发生时，CPU 自动将部分寄存器压栈（中断栈帧）：
```
高地址
+------------------+
| SS               | (如果发生特权级切换)
| RSP              | (如果发生特权级切换)
| RFLAGS           |
| CS               |
| RIP              |
| Error Code       | (某些异常会压入错误码)
+------------------+
低地址（当前 RSP）
```

在中断处理器中，我们需要手动保存其他寄存器（通用寄存器、段寄存器）。

## 实现步骤
### 1. 定义任务上下文结构
kernel/include/task.h：
```c
// task.h — 任务管理接口
#ifndef TASK_H
#define TASK_H

#include <stdint.h>
#include <stdbool.h>

// 任务状态
typedef enum {
    TASK_RUNNING,      // 运行中
    TASK_READY,        // 就绪（等待调度）
    TASK_BLOCKED,      // 阻塞（等待资源）
    TASK_ZOMBIE        // 僵尸（已退出，等待回收）
} task_state_t;

// CPU 上下文（用于任务切换）
typedef struct {
    uint64_t r15, r14, r13, r12, r11, r10, r9, r8;
    uint64_t rdi, rsi, rbp, rsp, rbx, rdx, rcx, rax;
    uint64_t rip;
    uint64_t rflags;
    uint64_t cs, ss;
} __attribute__((packed)) cpu_context_t;

// 任务控制块（简化版）
typedef struct task {
    uint32_t pid;              // 进程 ID
    char name[32];             // 任务名称
    task_state_t state;        // 任务状态
    cpu_context_t context;     // CPU 上下文
    uint64_t kernel_stack;     // 内核栈基址（4KB）
    uint64_t kernel_stack_top; // 内核栈顶（RSP）
    struct task* next;         // 就绪队列链表
} task_t;

// 初始化任务管理
void task_init(void);

// 创建内核线程
task_t* task_create_kernel(const char* name, void (*entry)(void));

// 任务切换（汇编实现）
void switch_to(task_t* old_task, task_t* new_task);

// 获取当前任务
task_t* task_current(void);

// 调度器（简化版，轮转）
void schedule(void);

#endif // TASK_H
```

### 2. 实现上下文切换（汇编）
kernel/arch/x86_64/switch.S：
```asm
; switch.S — 任务上下文切换（x86-64）
[BITS 64]

global switch_to

; void switch_to(task_t* old_task, task_t* new_task)
; RDI = old_task, RSI = new_task
switch_to:
    ; 保存旧任务上下文（按 cpu_context_t 结构布局）
    mov [rdi + 0], r15
    mov [rdi + 8], r14
    mov [rdi + 16], r13
    mov [rdi + 24], r12
    mov [rdi + 32], r11
    mov [rdi + 40], r10
    mov [rdi + 48], r9
    mov [rdi + 56], r8
    mov [rdi + 64], rdi
    mov [rdi + 72], rsi
    mov [rdi + 80], rbp
    mov [rdi + 88], rsp     ; 保存栈指针
    mov [rdi + 96], rbx
    mov [rdi + 104], rdx
    mov [rdi + 112], rcx
    mov [rdi + 120], rax

    ; 保存 RIP（返回地址）
    pop rax                 ; 从栈中弹出返回地址
    mov [rdi + 128], rax

    ; 保存 RFLAGS
    pushfq
    pop rax
    mov [rdi + 136], rax

    ; 保存段寄存器
    mov ax, cs
    mov [rdi + 144], ax
    mov ax, ss
    mov [rdi + 146], ax

    ; 恢复新任务上下文
    mov r15, [rsi + 0]
    mov r14, [rsi + 8]
    mov r13, [rsi + 16]
    mov r12, [rsi + 24]
    mov r11, [rsi + 32]
    mov r10, [rsi + 40]
    mov r9,  [rsi + 48]
    mov r8,  [rsi + 56]
    mov rdi, [rsi + 64]
    ; RSI 稍后恢复
    mov rbp, [rsi + 80]
    mov rsp, [rsi + 88]     ; 切换栈
    mov rbx, [rsi + 96]
    mov rdx, [rsi + 104]
    mov rcx, [rsi + 112]
    mov rax, [rsi + 120]

    ; 恢复 RFLAGS
    push qword [rsi + 136]
    popfq

    ; 恢复 RIP（推入栈，用 ret 跳转）
    push qword [rsi + 128]

    ; 最后恢复 RSI（需要暂存）
    mov rsi, [rsi + 72]

    ; 跳转到新任务
    ret
```

### 3. 配置 TSS
kernel/arch/x86_64/tss.c：
```c
// tss.c — 任务状态段（TSS）配置
#include <stdint.h>
#include <string.h>

typedef struct {
    uint32_t reserved0;
    uint64_t rsp0;
    uint64_t rsp1;
    uint64_t rsp2;
    uint64_t reserved1;
    uint64_t ist[7];
    uint64_t reserved2;
    uint16_t reserved3;
    uint16_t iomap_base;
} __attribute__((packed)) tss_t;

static tss_t tss;

// GDT 描述符（外部定义）
extern uint64_t gdt[];

// 安装 TSS 描述符到 GDT
void tss_init(void) {
    memset(&tss, 0, sizeof(tss));
    tss.iomap_base = sizeof(tss);

    // TSS 描述符（GDT 第 5 项，索引 5）
    uint64_t base = (uint64_t)&tss;
    uint64_t limit = sizeof(tss) - 1;

    gdt[5] = (limit & 0xFFFF) |
             ((base & 0xFFFF) << 16) |
             ((base & 0xFF0000) << 16) |
             (0x89ULL << 40) |               // 类型：可用 TSS（64 位）
             ((limit & 0xF0000) << 32) |
             ((base & 0xFF000000) << 32);

    gdt[6] = (base >> 32);  // TSS 描述符高 32 位基址

    // 加载 TSS
    __asm__ volatile("ltr %0" : : "r"((uint16_t)(5 << 3)));
}

// 设置内核栈（用于特权级切换）
void tss_set_rsp0(uint64_t rsp0) {
    tss.rsp0 = rsp0;
}
```

### 4. 实现任务管理核心
kernel/task/task.c：
```c
// task.c — 任务管理实现
#include "task.h"
#include "kheap.h"
#include "log.h"
#include <string.h>

#define KERNEL_STACK_SIZE 8192  // 8KB 内核栈

static task_t* current_task = NULL;
static task_t* ready_queue_head = NULL;
static task_t* ready_queue_tail = NULL;
static uint32_t next_pid = 1;

// 外部函数
extern void tss_set_rsp0(uint64_t rsp0);

// 获取当前任务
task_t* task_current(void) {
    return current_task;
}

// 任务入口包装器（设置栈帧后跳转到实际入口）
static void task_entry_wrapper(void (*entry)(void)) {
    entry();
    // 任务结束，标记为僵尸状态
    current_task->state = TASK_ZOMBIE;
    log_info("Task %s (PID %d) exited", current_task->name, current_task->pid);
    while (1) {
        __asm__ volatile("hlt");
    }
}

// 创建内核线程
task_t* task_create_kernel(const char* name, void (*entry)(void)) {
    task_t* task = kmalloc(sizeof(task_t));
    memset(task, 0, sizeof(task_t));

    task->pid = next_pid++;
    strncpy(task->name, name, 31);
    task->state = TASK_READY;

    // 分配内核栈
    task->kernel_stack = (uint64_t)kmalloc(KERNEL_STACK_SIZE);
    task->kernel_stack_top = task->kernel_stack + KERNEL_STACK_SIZE;

    // 初始化上下文
    memset(&task->context, 0, sizeof(cpu_context_t));
    task->context.rsp = task->kernel_stack_top - 16;  // 预留返回地址空间
    task->context.rip = (uint64_t)task_entry_wrapper;
    task->context.rflags = 0x202;  // IF=1（中断使能）
    task->context.cs = 0x08;       // 内核代码段
    task->context.ss = 0x10;       // 内核数据段

    // 设置入口函数参数（通过 RDI 传递）
    task->context.rdi = (uint64_t)entry;

    // 手动在栈上构建初始栈帧
    uint64_t* stack = (uint64_t*)task->context.rsp;
    stack[0] = (uint64_t)entry;  // 返回地址（实际不会用到，因为 wrapper 会调用）

    log_info("Created task: %s (PID %d, stack=0x%x)", name, task->pid, task->kernel_stack);

    // 加入就绪队列
    if (ready_queue_tail) {
        ready_queue_tail->next = task;
    } else {
        ready_queue_head = task;
    }
    ready_queue_tail = task;
    task->next = NULL;

    return task;
}

// 简单轮转调度器
void schedule(void) {
    if (!ready_queue_head) return;

    task_t* next_task = ready_queue_head;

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

    // 更新 TSS（为用户态切换准备，暂时用不到）
    tss_set_rsp0(current_task->kernel_stack_top);

    // 执行上下文切换
    if (old_task) {
        switch_to(old_task, next_task);
    } else {
        // 首次切换，直接跳转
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

// 初始化任务管理
void task_init(void) {
    current_task = NULL;
    ready_queue_head = NULL;
    ready_queue_tail = NULL;
    log_info("Task management initialized");
}
```

### 5. 在定时器中断中触发调度
更新 kernel/drivers/timer.c：
```c
#include "task.h"

static volatile uint32_t tick_count = 0;

void timer_handler(void) {
    tick_count++;

    // 每 10 个时钟中断（100ms）触发一次调度
    if (tick_count % 10 == 0) {
        schedule();
    }

    pic_send_eoi(0);
}
```

### 6. 更新内核入口（测试任务切换）
kernel64.c（更新 kmain）：
```c
#include "task.h"
#include "tss.h"

// 测试任务 1
void task1_main(void) {
    int count = 0;
    while (1) {
        log_info("[Task 1] Running... count=%d", count++);
        for (volatile int i = 0; i < 10000000; i++);  // 延迟
    }
}

// 测试任务 2
void task2_main(void) {
    int count = 0;
    while (1) {
        log_info("[Task 2] Running... count=%d", count++);
        for (volatile int i = 0; i < 10000000; i++);  // 延迟
    }
}

void kmain(void) {
    // 初始化 TTY
    tty_init();
    tty_set_color(VGA_COLOR_LIGHT_YELLOW, VGA_COLOR_BLACK);
    tty_puts("=== Step 17: Task Switching & Context Save ===\n");
    tty_puts("=== Chapter 4: Processes, Syscalls & Scheduling ===\n\n");

    // 初始化日志系统
    log_init();
    log_info("Kernel started in 64-bit mode");

    // 初始化基础设施（前三章成果）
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

    // 初始化第四章核心：任务管理
    log_info("=== Initializing Chapter 4: Multitasking ===");
    tss_init();
    task_init();

    // 创建两个内核线程
    task_create_kernel("task1", task1_main);
    task_create_kernel("task2", task2_main);

    log_info("Starting task scheduler...");

    // 启动调度器（首次调度）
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
       switch.o tss.o task.o

switch.o: kernel/arch/x86_64/switch.S
	nasm -f elf64 $< -o $@

tss.o: kernel/arch/x86_64/tss.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

task.o: kernel/task/task.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证（QEMU）
```bash
# 构建内核
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 启动 QEMU
qemu-system-x86_64 \
  -drive file=boot.img,format=raw,if=floppy \
  -serial stdio
```

预期输出（串口日志）：
```
[0ms] [INFO] Log system initialized (115200 baud)
[1ms] [INFO] Kernel started in 64-bit mode
[15ms] [INFO] Interrupts enabled
[16ms] [INFO] PS/2 keyboard driver initialized (IRQ1)
[20ms] [INFO] VFS initialized
[22ms] [INFO] === Initializing Chapter 4: Multitasking ===
[22ms] [INFO] Task management initialized
[23ms] [INFO] Created task: task1 (PID 1, stack=0xFFFF800000010000)
[23ms] [INFO] Created task: task2 (PID 2, stack=0xFFFF800000012000)
[24ms] [INFO] Starting task scheduler...
[100ms] [INFO] [Task 1] Running... count=0
[200ms] [INFO] [Task 2] Running... count=0
[300ms] [INFO] [Task 1] Running... count=1
[400ms] [INFO] [Task 2] Running... count=1
[500ms] [INFO] [Task 1] Running... count=2
[600ms] [INFO] [Task 2] Running... count=2
...
```

## 常见问题与排查
- 三重错误（Triple Fault）：
  - 检查栈对齐（RSP 必须 16 字节对齐）。
  - 确认上下文保存/恢复顺序与结构体布局一致。
  - 验证 RIP 指向有效代码地址。
- 任务卡死：
  - 检查中断是否启用（RFLAGS.IF = 1）。
  - 确认定时器中断触发（观察 tick_count）。
  - 验证就绪队列不为空。
- 栈溢出：
  - 增加内核栈大小（8KB → 16KB）。
  - 检查递归调用深度。
- 段错误：
  - 确认 CS/SS 段选择子正确（内核代码段 0x08，数据段 0x10）。

## 进阶扩展
### 1. 用户态任务切换
支持用户态（Ring 3）任务：
- 创建用户态栈（独立地址空间）。
- 中断返回时使用 `iretq` 切换到 Ring 3。
- 系统调用时从 TSS.rsp0 加载内核栈。

### 2. 抢占式调度
当前是协作式调度（任务主动 yield），改为抢占式：
- 定时器中断强制切换任务。
- 保存中断栈帧到任务上下文。

### 3. 优先级调度
为任务分配优先级：
- 高优先级任务优先执行。
- 同优先级任务轮转。
- 实现优先级继承（防止优先级反转）。

### 4. SMP（多核）调度
支持多 CPU 并行：
- 每个 CPU 有独立 TSS 和当前任务指针。
- 任务亲和性（Task Affinity）绑定任务到特定 CPU。
- 负载均衡（Load Balancing）动态迁移任务。

## 本章承上启下
**承接前三章成果：**
- **中断机制（Step 7–9）**：定时器中断触发任务切换，异常处理保护任务稳定性。
- **内存管理（Step 10–12）**：为每个任务分配独立内核栈，后续将分配独立地址空间。
- **文件系统（Step 16）**：后续将从文件系统加载 ELF 可执行文件创建进程。

**为后续步骤奠基：**
- **Step 18**：进程/线程模型将基于任务切换实现独立地址空间与资源隔离。
- **Step 19**：系统调用将利用任务切换从用户态陷入内核态。
- **Step 20**：调度器将基于任务切换实现公平、高效的 CPU 时间分配。
- **Step 21**：同步原语将保护任务切换时的共享资源。

完成本步骤后，操作系统具备了**多任务并发执行**的能力，从单任务内核蜕变为真正的多任务操作系统。任务切换是操作系统最核心的机制之一，理解其原理对后续进程管理、系统调用、调度器的实现至关重要。下一步将构建完整的进程/线程模型，实现进程地址空间隔离与资源管理。
