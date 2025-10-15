# 从零实现操作系统:Step 20 — 调度器:时间片轮转到优先级可抢占

所属章节:第四章「进程、系统调用与调度」(Step 17–21)

## 本步骤目标与验收标准
在完成任务切换、进程模型和系统调用后,本步骤将实现完整的进程调度器(Scheduler),负责在多个进程间公平分配 CPU 时间。调度器是操作系统的核心组件,直接决定系统的响应性、吞吐量和公平性。

具体目标:
- 实现时间片轮转调度(Round-Robin):每个进程执行固定时间后切换。
- 实现多级优先级队列:支持实时进程、普通进程、后台进程。
- 实现优先级可抢占:高优先级进程可打断低优先级进程。
- 实现动态优先级调整:防止优先级反转与饥饿。
- 实现进程状态转换:READY → RUNNING → BLOCKED → READY。
- 集成定时器中断:每次时钟中断触发调度决策。
- 在 QEMU 中验证:多个进程交替执行,高优先级进程优先运行。

## 为什么需要调度器
- **公平性**:保证每个进程都能获得 CPU 时间,避免饥饿。
- **响应性**:交互式程序(如 Shell)能快速响应用户操作。
- **吞吐量**:CPU 密集型任务能充分利用 CPU。
- **实时性**:关键任务(如音频播放)按时完成,不被打断。
- **隔离性**:恶意进程无法独占 CPU,影响其他进程。

## 知识要点
### 调度策略分类
**1. 非抢占式调度(Non-preemptive)**
- 进程主动放弃 CPU(如调用 `sleep()` 或 `exit()`)才切换。
- 优点:实现简单,上下文切换少。
- 缺点:响应慢,恶意进程可独占 CPU。
- 代表:早期 Windows 3.x、协作式多任务。

**2. 抢占式调度(Preemptive)**
- 定时器中断强制进程让出 CPU,即使进程未主动放弃。
- 优点:响应快,公平性好。
- 缺点:上下文切换开销大,实现复杂。
- 代表:Linux、Windows NT+、macOS。

### 常见调度算法
**1. 先来先服务(FCFS,First-Come First-Served)**
```
就绪队列: [P1] → [P2] → [P3]
按到达顺序执行,直到进程结束或阻塞
```
- 优点:简单公平。
- 缺点:短任务等待时间长(护航效应,Convoy Effect)。

**2. 最短作业优先(SJF,Shortest Job First)**
```
选择预计执行时间最短的进程先运行
```
- 优点:平均等待时间最短。
- 缺点:需预测执行时间,长任务可能饥饿。

**3. 时间片轮转(RR,Round-Robin)**
```
就绪队列: [P1] → [P2] → [P3]
           ↑________________|
每个进程执行一个时间片(如 10ms)后轮换
```
- 优点:公平,响应快。
- 缺点:频繁切换开销大,时间片难调优。
- 本步骤实现:基础调度算法。

**4. 多级反馈队列(MLFQ,Multi-Level Feedback Queue)**
```
高优先级队列(实时):  [P1] → [P2]
中优先级队列(交互):  [P3] → [P4] → [P5]
低优先级队列(后台):  [P6] → [P7]
```
- 优点:兼顾响应性与吞吐量,自适应。
- 缺点:实现复杂,参数多。
- 本步骤实现:支持固定优先级。

**5. 完全公平调度(CFS,Completely Fair Scheduler)**
- Linux 2.6.23+ 采用,基于虚拟运行时间(vruntime)。
- 每个进程跟踪已运行时间,选择运行时间最少的进程。
- 使用红黑树维护就绪队列,时间复杂度 O(log n)。
- 进阶扩展:本步骤不实现,Step 20+ 可选。

### 优先级与抢占
**优先级范围**:
- 实时优先级(0-99):内核线程、驱动、硬实时任务。
- 普通优先级(100-139):用户进程,默认 120。
- 数值越小优先级越高(Linux 风格)。

**抢占时机**:
1. **时钟中断**(Timer Interrupt):每 10-100ms 触发,检查时间片耗尽。
2. **进程唤醒**(Wakeup):阻塞进程就绪,可能抢占当前进程。
3. **优先级提升**(Priority Boost):动态调整优先级,触发重新调度。
4. **系统调用返回**(Syscall Return):检查是否需要调度。

**优先级反转(Priority Inversion)**:
```
高优先级 P1 等待锁 → 低优先级 P3 持有锁 → 中优先级 P2 抢占 P3
结果: P1 被 P2 间接阻塞,违反优先级顺序
```
解决方案:
- 优先级继承(Priority Inheritance):P3 临时提升到 P1 优先级。
- 优先级天花板(Priority Ceiling):锁持有者自动提升到最高优先级。

### 进程状态转换
```
     NEW
      ↓
   [READY] ←-----------+
      ↓                |
   [RUNNING] -------→ [BLOCKED]
      ↓
   [ZOMBIE]
      ↓
   [DEAD]
```

**状态说明**:
- **NEW**:进程创建,尚未加入就绪队列。
- **READY**:等待 CPU,可立即运行。
- **RUNNING**:正在 CPU 上执行。
- **BLOCKED**:等待 I/O、锁或信号量,不消耗 CPU。
- **ZOMBIE**:进程结束,等待父进程回收(保留退出码)。
- **DEAD**:进程资源完全释放。

**转换触发条件**:
- READY → RUNNING:调度器选中。
- RUNNING → READY:时间片耗尽或被抢占。
- RUNNING → BLOCKED:等待 I/O(如 `read()`)或锁。
- BLOCKED → READY:I/O 完成或锁释放。
- RUNNING → ZOMBIE:调用 `exit()`。
- ZOMBIE → DEAD:父进程调用 `wait()`。

### 调度器性能指标
- **周转时间(Turnaround Time)**:进程从提交到完成的总时间。
- **等待时间(Waiting Time)**:进程在就绪队列中等待的总时间。
- **响应时间(Response Time)**:进程首次获得 CPU 的时间。
- **吞吐量(Throughput)**:单位时间完成的进程数。
- **CPU 利用率(CPU Utilization)**:CPU 忙碌时间占比。

## 实现步骤
### 1. 定义调度器接口
kernel/include/scheduler.h:
```c
// scheduler.h — 进程调度器接口
#ifndef SCHEDULER_H
#define SCHEDULER_H

#include "process.h"
#include <stdint.h>
#include <stdbool.h>

// 优先级定义(Linux 风格:数值越小优先级越高)
#define PRIO_MIN            0       // 最高优先级(实时)
#define PRIO_MAX            139     // 最低优先级
#define PRIO_DEFAULT        120     // 默认优先级
#define PRIO_REALTIME_MAX   99      // 实时优先级上限

// 时间片定义(单位:毫秒)
#define TIMESLICE_MIN       1       // 最小时间片
#define TIMESLICE_DEFAULT   10      // 默认时间片
#define TIMESLICE_MAX       100     // 最大时间片

// 调度类型
typedef enum {
    SCHED_FIFO,         // 先来先服务(实时)
    SCHED_RR,           // 时间片轮转(实时)
    SCHED_NORMAL,       // 普通进程(CFS)
    SCHED_BATCH,        // 批处理(低优先级)
    SCHED_IDLE,         // 空闲任务
} sched_policy_t;

// 就绪队列节点
typedef struct runqueue {
    process_t* head;            // 队列头
    process_t* tail;            // 队列尾
    uint32_t nr_running;        // 队列中进程数
} runqueue_t;

// 多级就绪队列(按优先级分组)
typedef struct scheduler {
    runqueue_t queues[140];     // 140 个优先级队列(0-139)
    process_t* current;         // 当前运行进程
    uint64_t total_ticks;       // 总时钟滴答数
    uint32_t nr_switches;       // 上下文切换次数
    bool need_resched;          // 需要重新调度标志
} scheduler_t;

// 初始化调度器
void scheduler_init(void);

// 进程加入就绪队列
void scheduler_enqueue(process_t* proc);

// 进程移出就绪队列
void scheduler_dequeue(process_t* proc);

// 选择下一个运行进程
process_t* scheduler_pick_next(void);

// 调度器主函数(从中断或主动调用)
void schedule(void);

// 时钟中断调度(每次时钟中断调用)
void scheduler_tick(void);

// 让出 CPU(主动调度)
void yield(void);

// 进程阻塞(移出就绪队列)
void scheduler_block(process_t* proc);

// 进程唤醒(加入就绪队列)
void scheduler_wakeup(process_t* proc);

// 调整进程优先级
void scheduler_set_priority(process_t* proc, uint32_t priority);

// 获取当前进程
process_t* scheduler_current(void);

// 调度器统计信息
void scheduler_print_stats(void);

#endif // SCHEDULER_H
```

### 2. 实现调度器核心逻辑
kernel/scheduler/scheduler.c:
```c
// scheduler.c — 进程调度器实现
#include "scheduler.h"
#include "process.h"
#include "log.h"
#include "timer.h"
#include <string.h>

// 全局调度器实例
static scheduler_t scheduler;

// 空闲进程(idle task)
static process_t* idle_task;

// 初始化调度器
void scheduler_init(void) {
    memset(&scheduler, 0, sizeof(scheduler_t));

    // 初始化所有就绪队列
    for (int i = 0; i < 140; i++) {
        scheduler.queues[i].head = NULL;
        scheduler.queues[i].tail = NULL;
        scheduler.queues[i].nr_running = 0;
    }

    // 创建空闲进程(最低优先级)
    idle_task = process_create_kernel("idle", idle_thread);
    idle_task->priority = PRIO_MAX;
    idle_task->time_slice = TIMESLICE_MAX;
    idle_task->policy = SCHED_IDLE;

    scheduler.current = idle_task;
    log_info("Scheduler initialized (Round-Robin + Priority)");
}

// 空闲线程函数
static void idle_thread(void) {
    for (;;) {
        __asm__ volatile("hlt");  // 等待中断
    }
}

// 进程加入就绪队列
void scheduler_enqueue(process_t* proc) {
    if (!proc || proc->state != PROC_READY) return;

    uint32_t prio = proc->priority;
    if (prio > PRIO_MAX) prio = PRIO_MAX;

    runqueue_t* rq = &scheduler.queues[prio];

    // 尾插法(保证 FIFO 顺序)
    proc->sched_next = NULL;
    if (rq->tail) {
        rq->tail->sched_next = proc;
    } else {
        rq->head = proc;
    }
    rq->tail = proc;
    rq->nr_running++;

    log_debug("Enqueue: %s (PID=%d, prio=%d)", proc->name, proc->pid, prio);
}

// 进程移出就绪队列
void scheduler_dequeue(process_t* proc) {
    if (!proc) return;

    uint32_t prio = proc->priority;
    if (prio > PRIO_MAX) prio = PRIO_MAX;

    runqueue_t* rq = &scheduler.queues[prio];

    // 遍历队列查找并移除
    process_t* prev = NULL;
    process_t* curr = rq->head;

    while (curr) {
        if (curr == proc) {
            if (prev) {
                prev->sched_next = curr->sched_next;
            } else {
                rq->head = curr->sched_next;
            }

            if (curr == rq->tail) {
                rq->tail = prev;
            }

            rq->nr_running--;
            proc->sched_next = NULL;

            log_debug("Dequeue: %s (PID=%d, prio=%d)", proc->name, proc->pid, prio);
            return;
        }
        prev = curr;
        curr = curr->sched_next;
    }
}

// 选择下一个运行进程(优先级 + Round-Robin)
process_t* scheduler_pick_next(void) {
    // 从高优先级到低优先级遍历就绪队列
    for (int prio = PRIO_MIN; prio <= PRIO_MAX; prio++) {
        runqueue_t* rq = &scheduler.queues[prio];
        if (rq->nr_running > 0 && rq->head) {
            process_t* next = rq->head;

            // Round-Robin:将选中的进程移到队尾(如果是普通调度)
            if (next->policy == SCHED_NORMAL || next->policy == SCHED_RR) {
                scheduler_dequeue(next);

                // 重置时间片
                if (next->time_slice == 0) {
                    next->time_slice = TIMESLICE_DEFAULT;
                }

                return next;
            } else if (next->policy == SCHED_FIFO) {
                // FIFO:不移动,直到阻塞或退出
                return next;
            }
        }
    }

    // 没有就绪进程,返回空闲任务
    return idle_task;
}

// 调度器主函数
void schedule(void) {
    if (!scheduler.current) {
        scheduler.current = idle_task;
    }

    process_t* prev = scheduler.current;
    process_t* next = scheduler_pick_next();

    if (!next) {
        next = idle_task;
    }

    // 如果切换到相同进程,直接返回
    if (prev == next) {
        scheduler.need_resched = false;
        return;
    }

    // 保存旧进程状态
    if (prev->state == PROC_RUNNING) {
        prev->state = PROC_READY;
        if (prev != idle_task) {
            scheduler_enqueue(prev);
        }
    }

    // 切换到新进程
    next->state = PROC_RUNNING;
    scheduler.current = next;
    scheduler.nr_switches++;
    scheduler.need_resched = false;

    log_debug("Schedule: %s (PID=%d) → %s (PID=%d), slice=%d",
              prev->name, prev->pid, next->name, next->pid, next->time_slice);

    // 更新 TSS 内核栈
    extern void tss_set_rsp0(uint64_t rsp);
    tss_set_rsp0(next->main_thread->kernel_stack_top);

    // 切换地址空间(如果是用户进程)
    if (next->cr3 != 0) {
        __asm__ volatile("mov %0, %%cr3" : : "r"(next->cr3));
    }

    // 切换任务上下文
    extern void switch_to(task_t* prev, task_t* next);
    switch_to(prev->main_thread, next->main_thread);
}

// 时钟中断调度
void scheduler_tick(void) {
    scheduler.total_ticks++;

    process_t* curr = scheduler.current;
    if (!curr || curr == idle_task) return;

    // 增加进程运行时间统计
    curr->runtime_ticks++;

    // 检查时间片是否耗尽
    if (curr->time_slice > 0) {
        curr->time_slice--;
    }

    if (curr->time_slice == 0) {
        // 时间片耗尽,标记需要重新调度
        scheduler.need_resched = true;
        log_debug("Timeslice expired: %s (PID=%d)", curr->name, curr->pid);
    }

    // 检查是否需要调度
    if (scheduler.need_resched) {
        schedule();
    }
}

// 让出 CPU(主动调度)
void yield(void) {
    process_t* curr = scheduler.current;
    if (curr && curr != idle_task) {
        curr->time_slice = 0;  // 强制时间片耗尽
        scheduler.need_resched = true;
    }
    schedule();
}

// 进程阻塞
void scheduler_block(process_t* proc) {
    if (!proc) return;

    scheduler_dequeue(proc);
    proc->state = PROC_BLOCKED;

    log_debug("Block: %s (PID=%d)", proc->name, proc->pid);

    // 如果阻塞的是当前进程,立即调度
    if (proc == scheduler.current) {
        scheduler.need_resched = true;
        schedule();
    }
}

// 进程唤醒
void scheduler_wakeup(process_t* proc) {
    if (!proc || proc->state != PROC_BLOCKED) return;

    proc->state = PROC_READY;
    scheduler_enqueue(proc);

    log_debug("Wakeup: %s (PID=%d)", proc->name, proc->pid);

    // 如果唤醒的进程优先级高于当前进程,触发抢占
    process_t* curr = scheduler.current;
    if (proc->priority < curr->priority) {
        scheduler.need_resched = true;
        log_debug("Preempt: %s (prio=%d) → %s (prio=%d)",
                  curr->name, curr->priority, proc->name, proc->priority);
    }
}

// 调整进程优先级
void scheduler_set_priority(process_t* proc, uint32_t priority) {
    if (!proc) return;

    if (priority > PRIO_MAX) priority = PRIO_MAX;

    uint32_t old_prio = proc->priority;
    proc->priority = priority;

    // 如果进程在就绪队列,需要移动到新优先级队列
    if (proc->state == PROC_READY) {
        scheduler_dequeue(proc);
        scheduler_enqueue(proc);
    }

    log_info("Set priority: %s (PID=%d) %d → %d",
             proc->name, proc->pid, old_prio, priority);

    // 如果优先级提升,可能触发抢占
    if (priority < old_prio && proc->state == PROC_READY) {
        process_t* curr = scheduler.current;
        if (priority < curr->priority) {
            scheduler.need_resched = true;
        }
    }
}

// 获取当前进程
process_t* scheduler_current(void) {
    return scheduler.current;
}

// 打印调度器统计信息
void scheduler_print_stats(void) {
    log_info("=== Scheduler Statistics ===");
    log_info("Total ticks: %llu", scheduler.total_ticks);
    log_info("Context switches: %u", scheduler.nr_switches);

    uint32_t total_running = 0;
    for (int prio = PRIO_MIN; prio <= PRIO_MAX; prio++) {
        total_running += scheduler.queues[prio].nr_running;
    }
    log_info("Ready processes: %u", total_running);

    if (scheduler.current) {
        log_info("Current: %s (PID=%d, prio=%d, slice=%d)",
                 scheduler.current->name, scheduler.current->pid,
                 scheduler.current->priority, scheduler.current->time_slice);
    }
}
```

### 3. 更新进程结构
kernel/include/process.h(扩展):
```c
// 进程控制块扩展(添加调度相关字段)
typedef struct process {
    // ... 之前的字段 ...

    // 调度相关
    uint32_t priority;          // 优先级(0-139)
    uint32_t time_slice;        // 剩余时间片(毫秒)
    sched_policy_t policy;      // 调度策略
    uint64_t runtime_ticks;     // 累计运行时钟滴答数
    struct process* sched_next; // 就绪队列链表指针

    // ... 其他字段 ...
} process_t;
```

### 4. 更新定时器中断处理
kernel/arch/x86_64/irq.c(更新):
```c
#include "scheduler.h"

// IRQ 0 处理函数(定时器中断)
void irq0_handler(void) {
    timer_tick();

    // 触发调度器时钟滴答
    scheduler_tick();

    pic_send_eoi(0);
}
```

### 5. 创建测试程序
kernel/tests/test_scheduler.c:
```c
// test_scheduler.c — 调度器测试
#include "scheduler.h"
#include "process.h"
#include "log.h"
#include "timer.h"

// 测试进程 A(高优先级)
void test_process_a(void) {
    for (int i = 0; i < 10; i++) {
        log_info("[Process A] Iteration %d (PID=%d, prio=100)",
                 i, scheduler_current()->pid);

        // 模拟 CPU 密集计算
        for (volatile int j = 0; j < 1000000; j++);

        yield();  // 主动让出 CPU
    }

    log_info("[Process A] Exiting");
    sys_exit(0);
}

// 测试进程 B(中优先级)
void test_process_b(void) {
    for (int i = 0; i < 10; i++) {
        log_info("[Process B] Iteration %d (PID=%d, prio=120)",
                 i, scheduler_current()->pid);

        for (volatile int j = 0; j < 1000000; j++);

        yield();
    }

    log_info("[Process B] Exiting");
    sys_exit(0);
}

// 测试进程 C(低优先级)
void test_process_c(void) {
    for (int i = 0; i < 10; i++) {
        log_info("[Process C] Iteration %d (PID=%d, prio=130)",
                 i, scheduler_current()->pid);

        for (volatile int j = 0; j < 1000000; j++);

        yield();
    }

    log_info("[Process C] Exiting");
    sys_exit(0);
}

// 测试抢占
void test_preemption(void) {
    log_info("=== Testing Preemption ===");

    process_t* proc_a = process_create_kernel("test_a", test_process_a);
    process_t* proc_b = process_create_kernel("test_b", test_process_b);
    process_t* proc_c = process_create_kernel("test_c", test_process_c);

    // 设置不同优先级
    scheduler_set_priority(proc_a, 100);  // 高
    scheduler_set_priority(proc_b, 120);  // 中(默认)
    scheduler_set_priority(proc_c, 130);  // 低

    // 加入就绪队列
    scheduler_enqueue(proc_a);
    scheduler_enqueue(proc_b);
    scheduler_enqueue(proc_c);

    // 触发调度
    yield();

    // 等待所有进程完成(简化版)
    for (int i = 0; i < 100; i++) {
        timer_sleep(100);  // 睡眠 100ms
    }

    scheduler_print_stats();
}

// 测试时间片轮转
void test_round_robin(void) {
    log_info("=== Testing Round-Robin ===");

    // 创建 3 个相同优先级的进程
    process_t* proc1 = process_create_kernel("rr_1", test_process_a);
    process_t* proc2 = process_create_kernel("rr_2", test_process_b);
    process_t* proc3 = process_create_kernel("rr_3", test_process_c);

    // 全部设为默认优先级
    scheduler_set_priority(proc1, PRIO_DEFAULT);
    scheduler_set_priority(proc2, PRIO_DEFAULT);
    scheduler_set_priority(proc3, PRIO_DEFAULT);

    scheduler_enqueue(proc1);
    scheduler_enqueue(proc2);
    scheduler_enqueue(proc3);

    yield();

    for (int i = 0; i < 100; i++) {
        timer_sleep(100);
    }

    scheduler_print_stats();
}
```

### 6. 更新内核入口
kernel64.c(更新 kmain):
```c
void kmain(void) {
    // ... 前面的初始化 ...

    log_info("=== Initializing Scheduler ===");
    scheduler_init();

    log_info("Testing scheduler...");
    test_preemption();
    test_round_robin();

    log_info("Scheduler tests complete");
    log_info("Ready for Step 21: Synchronization Primitives");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本
```makefile
OBJS = ... scheduler.o test_scheduler.o

scheduler.o: kernel/scheduler/scheduler.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

test_scheduler.o: kernel/tests/test_scheduler.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证
```bash
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy -serial stdio
```

预期输出:
```
[0ms] [INFO] Scheduler initialized (Round-Robin + Priority)
[1ms] [INFO] === Testing Preemption ===
[2ms] [INFO] Set priority: test_a (PID=2) 120 → 100
[2ms] [INFO] Set priority: test_c (PID=4) 120 → 130
[3ms] [DEBUG] Enqueue: test_a (PID=2, prio=100)
[3ms] [DEBUG] Enqueue: test_b (PID=3, prio=120)
[3ms] [DEBUG] Enqueue: test_c (PID=4, prio=130)
[10ms] [INFO] [Process A] Iteration 0 (PID=2, prio=100)
[20ms] [INFO] [Process A] Iteration 1 (PID=2, prio=100)
[30ms] [INFO] [Process B] Iteration 0 (PID=3, prio=120)
[40ms] [INFO] [Process A] Iteration 2 (PID=2, prio=100)
[50ms] [DEBUG] Timeslice expired: test_a (PID=2)
[50ms] [DEBUG] Schedule: test_a (PID=2) → test_b (PID=3), slice=10
[100ms] [INFO] === Scheduler Statistics ===
[100ms] [INFO] Total ticks: 1000
[100ms] [INFO] Context switches: 45
[100ms] [INFO] Ready processes: 2
[100ms] [INFO] Current: test_b (PID=3, prio=120, slice=3)
```

## 常见问题与排查
- 进程饥饿(Starvation):
  - 低优先级进程长期得不到 CPU。
  - 解决:实现优先级老化(Aging),定期提升长期等待进程的优先级。
- 优先级反转(Priority Inversion):
  - 高优先级进程被低优先级进程间接阻塞。
  - 解决:优先级继承协议(Step 21 实现)。
- 时间片过小:
  - 频繁上下文切换,开销大于实际工作。
  - 调优:根据系统负载调整时间片(1-100ms)。
- 时间片过大:
  - 响应时间长,用户体验差。
  - 调优:交互式任务使用小时间片(10ms),批处理任务使用大时间片(100ms)。
- 调度器死锁:
  - 所有进程阻塞,idle 进程未正确设置。
  - 检查:idle 进程必须永远就绪,优先级最低。

## 进阶扩展
### 1. 完全公平调度(CFS)
实现虚拟运行时间(vruntime):
```c
typedef struct process {
    uint64_t vruntime;  // 虚拟运行时间
    uint32_t weight;    // nice 值对应的权重
} process_t;

// 选择 vruntime 最小的进程
process_t* cfs_pick_next(void) {
    process_t* min = NULL;
    uint64_t min_vruntime = UINT64_MAX;

    for (process_t* p = runqueue_head; p; p = p->next) {
        if (p->vruntime < min_vruntime) {
            min_vruntime = p->vruntime;
            min = p;
        }
    }

    return min;
}

// 更新 vruntime
void cfs_update_vruntime(process_t* proc, uint64_t delta_ticks) {
    // vruntime += delta * (NICE_0_WEIGHT / proc->weight)
    proc->vruntime += (delta_ticks * 1024) / proc->weight;
}
```

### 2. 优先级老化(Aging)
防止饥饿:
```c
void scheduler_aging(void) {
    for (int prio = PRIO_REALTIME_MAX + 1; prio <= PRIO_MAX; prio++) {
        runqueue_t* rq = &scheduler.queues[prio];
        process_t* proc = rq->head;

        while (proc) {
            proc->wait_ticks++;

            // 等待超过 100 个时钟滴答,优先级 +1
            if (proc->wait_ticks > 100 && proc->priority > PRIO_MIN) {
                scheduler_set_priority(proc, proc->priority - 1);
                proc->wait_ticks = 0;
            }

            proc = proc->sched_next;
        }
    }
}
```

### 3. 实时调度(SCHED_FIFO/SCHED_RR)
严格优先级:
```c
process_t* realtime_pick_next(void) {
    // 实时进程优先级 0-99
    for (int prio = PRIO_MIN; prio <= PRIO_REALTIME_MAX; prio++) {
        runqueue_t* rq = &scheduler.queues[prio];
        if (rq->nr_running > 0) {
            return rq->head;
        }
    }

    // 没有实时进程,回退到普通调度
    return normal_pick_next();
}
```

### 4. 多处理器调度(SMP)
每个 CPU 独立就绪队列:
```c
typedef struct cpu_runqueue {
    runqueue_t queues[140];
    process_t* current;
    spinlock_t lock;        // 保护就绪队列
} cpu_runqueue_t;

cpu_runqueue_t per_cpu_rq[MAX_CPUS];

// 负载均衡:将进程迁移到空闲 CPU
void load_balance(void) {
    // 计算每个 CPU 的负载
    // 将高负载 CPU 的进程迁移到低负载 CPU
}
```

### 5. 组调度(Group Scheduling)
按用户/容器分组:
```c
typedef struct sched_group {
    runqueue_t processes;
    uint32_t weight;        // 组权重
    uint64_t vruntime;      // 组虚拟运行时间
} sched_group_t;

// 先选择组,再选择组内进程
process_t* group_pick_next(void) {
    sched_group_t* group = pick_group();  // CFS 选择组
    return pick_process_in_group(group);  // 组内 CFS
}
```

## 本步骤承上启下
**承接 Step 17-19:**
- 任务切换机制(`switch_to()`)支持上下文切换。
- 进程模型提供优先级、时间片字段。
- 系统调用提供 `exit()`、`yield()` 等接口。

**为后续步骤奠基:**
- **Step 21**:同步原语(锁、信号量)依赖调度器阻塞/唤醒机制。
- **Step 22**:ELF 加载器创建的用户进程将被调度器管理。
- **Step 25**:多核调度需要扩展为 per-CPU 就绪队列。

完成本步骤后,操作系统具备了多任务并发执行能力,能够在多个进程间公平分配 CPU 时间。调度器是操作系统性能的核心,后续可通过调优算法(如 CFS)和支持多核(SMP)进一步提升效率。下一步将实现同步原语,解决并发访问共享资源的竞态条件问题。
