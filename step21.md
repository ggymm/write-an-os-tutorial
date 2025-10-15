# 从零实现操作系统:Step 21 — 同步原语:自旋锁、互斥与信号量

所属章节:第四章「进程、系统调用与调度」(Step 17–21)

## 本步骤目标与验收标准
本步骤是第四章的收官之作,将实现并发编程的核心基础设施——同步原语(Synchronization Primitives)。在多进程/多线程环境下,访问共享资源(如内存、文件、硬件)必须通过同步机制保护,否则会出现竞态条件(Race Condition)和数据不一致。

具体目标:
- 实现自旋锁(Spinlock):最基础的互斥机制,适合短时间临界区。
- 实现互斥锁(Mutex):进程级互斥,阻塞等待,适合长时间临界区。
- 实现信号量(Semaphore):支持计数的同步原语,用于资源管理和进程协作。
- 实现读写锁(RWLock):允许多个读者或单个写者,提升并发性能。
- 实现条件变量(Condition Variable):支持复杂的等待/唤醒模式。
- 解决优先级反转问题:实现优先级继承协议(Priority Inheritance)。
- 在 QEMU 中验证:多个进程安全访问共享计数器,无竞态条件。

## 为什么需要同步原语
**并发编程的三大问题:**

**1. 竞态条件(Race Condition)**
多个进程同时修改共享变量,结果不确定:
```c
// 两个进程同时执行:
int counter = 0;

// 进程 A:                // 进程 B:
counter++;                counter++;

// 预期结果: counter = 2
// 实际结果: counter = 1 (可能)

// 原因: counter++ 不是原子操作
// 1. 读取 counter 到寄存器 (A 读到 0, B 读到 0)
// 2. 寄存器 +1              (A 计算为 1, B 计算为 1)
// 3. 写回 counter          (A 写入 1, B 覆盖为 1)
```

**2. 死锁(Deadlock)**
进程互相等待对方持有的锁:
```
进程 A:                进程 B:
lock(mutex1)           lock(mutex2)
lock(mutex2) ← 等待    lock(mutex1) ← 等待

结果: A 等 B 释放 mutex2, B 等 A 释放 mutex1, 永久阻塞
```

**3. 优先级反转(Priority Inversion)**
高优先级进程被低优先级进程间接阻塞:
```
高优先级 P1 等待锁 → 低优先级 P3 持有锁 → 中优先级 P2 抢占 P3
结果: P1 被 P2 间接阻塞,违反优先级顺序
```

**同步原语解决方案:**
- **互斥(Mutual Exclusion)**:保证同一时间只有一个进程访问临界区。
- **死锁避免**:锁顺序、超时机制、死锁检测与恢复。
- **优先级继承**:锁持有者临时提升到等待者的优先级。

## 知识要点
### 原子操作与内存屏障
**原子操作(Atomic Operations)**:
- 定义:不可分割的操作,执行过程中不会被中断或交错。
- x86-64 支持:`lock` 前缀确保指令原子性(如 `lock xchg`)。
- 常用指令:
  - `xchg`:交换寄存器与内存(自带 lock)。
  - `cmpxchg`:比较并交换(Compare-And-Swap, CAS)。
  - `xadd`:原子加并返回旧值。

**内存屏障(Memory Barrier)**:
- 现代 CPU 为性能会重排内存访问顺序。
- 内存屏障确保顺序:
  - `mfence`:全屏障,所有读写操作完成后才继续。
  - `lfence`:加载屏障,所有读操作完成后才继续。
  - `sfence`:存储屏障,所有写操作完成后才继续。

示例(无锁编程):
```c
// 错误:可能被 CPU 重排
flag = 1;        // 写 flag
data = value;    // 写 data

// 正确:内存屏障确保顺序
data = value;
__asm__ volatile("mfence" ::: "memory");
flag = 1;
```

### 自旋锁(Spinlock)
**原理**:
- 循环检查锁状态,直到获取锁(自旋等待)。
- 适用场景:临界区很短(微秒级),如更新链表节点。
- 优点:无上下文切换开销,响应快。
- 缺点:浪费 CPU,不适合长时间等待。

**实现(x86-64 CAS)**:
```c
typedef struct {
    volatile uint32_t lock;  // 0=未锁, 1=已锁
} spinlock_t;

void spinlock_acquire(spinlock_t* s) {
    while (1) {
        // 尝试将 lock 从 0 改为 1
        uint32_t expected = 0;
        if (__sync_bool_compare_and_swap(&s->lock, expected, 1)) {
            break;  // 获取成功
        }
        // 获取失败,继续自旋
        __asm__ volatile("pause");  // 提示 CPU 降低功耗
    }
}

void spinlock_release(spinlock_t* s) {
    __sync_lock_release(&s->lock);  // 原子写 0
}
```

**中断与自旋锁**:
- 问题:中断处理程序可能尝试获取同一把锁,导致死锁。
- 解决:获取锁前禁用中断,释放锁后恢复中断。
```c
void spinlock_acquire_irqsave(spinlock_t* s, uint64_t* flags) {
    *flags = read_rflags();
    cli();  // 禁用中断
    spinlock_acquire(s);
}

void spinlock_release_irqrestore(spinlock_t* s, uint64_t flags) {
    spinlock_release(s);
    write_rflags(flags);  // 恢复中断状态
}
```

### 互斥锁(Mutex)
**原理**:
- 获取锁失败时,进程阻塞(BLOCKED),让出 CPU。
- 锁释放时,唤醒等待队列中的进程。
- 适用场景:临界区较长(毫秒级),如文件 I/O、内存分配。
- 优点:不浪费 CPU,支持优先级继承。
- 缺点:上下文切换开销大。

**实现**:
```c
typedef struct {
    volatile uint32_t locked;       // 0=未锁, 1=已锁
    process_t* owner;                // 锁持有者
    wait_queue_t wait_queue;         // 等待队列
    uint32_t original_priority;      // 原始优先级(优先级继承用)
} mutex_t;

void mutex_acquire(mutex_t* m) {
    spinlock_acquire(&m->lock);

    if (!m->locked) {
        // 锁空闲,直接获取
        m->locked = 1;
        m->owner = current_process;
        spinlock_release(&m->lock);
        return;
    }

    // 锁已被占用,加入等待队列
    process_t* curr = current_process;
    waitqueue_add(&m->wait_queue, curr);

    // 优先级继承:如果当前进程优先级高于锁持有者,提升锁持有者优先级
    if (curr->priority < m->owner->priority) {
        m->original_priority = m->owner->priority;
        scheduler_set_priority(m->owner, curr->priority);
    }

    spinlock_release(&m->lock);

    // 阻塞当前进程
    scheduler_block(curr);
}

void mutex_release(mutex_t* m) {
    spinlock_acquire(&m->lock);

    if (m->owner != current_process) {
        panic("Mutex released by non-owner!");
    }

    // 恢复原始优先级(如果曾提升)
    if (m->original_priority != m->owner->priority) {
        scheduler_set_priority(m->owner, m->original_priority);
    }

    m->locked = 0;
    m->owner = NULL;

    // 唤醒等待队列中的第一个进程
    process_t* next = waitqueue_remove(&m->wait_queue);
    if (next) {
        scheduler_wakeup(next);
    }

    spinlock_release(&m->lock);
}
```

### 信号量(Semaphore)
**原理**:
- 维护一个计数器,表示可用资源数。
- `P()`(wait/down):计数器 -1,若小于 0 则阻塞。
- `V()`(signal/up):计数器 +1,若有等待者则唤醒。
- 特殊情况:计数为 1 时等价于互斥锁(Binary Semaphore)。

**应用场景**:
1. **资源池管理**:如数据库连接池(最多 10 个连接)。
2. **生产者-消费者**:缓冲区容量限制。
3. **进程同步**:进程 A 等待进程 B 完成某阶段。

**实现**:
```c
typedef struct {
    volatile int32_t count;     // 资源计数
    wait_queue_t wait_queue;    // 等待队列
    spinlock_t lock;            // 保护信号量结构
} semaphore_t;

void sem_wait(semaphore_t* sem) {
    spinlock_acquire(&sem->lock);

    sem->count--;
    if (sem->count < 0) {
        // 资源不足,阻塞
        process_t* curr = current_process;
        waitqueue_add(&sem->wait_queue, curr);
        spinlock_release(&sem->lock);
        scheduler_block(curr);
    } else {
        spinlock_release(&sem->lock);
    }
}

void sem_signal(semaphore_t* sem) {
    spinlock_acquire(&sem->lock);

    sem->count++;
    if (sem->count <= 0) {
        // 有等待者,唤醒一个
        process_t* proc = waitqueue_remove(&sem->wait_queue);
        if (proc) {
            scheduler_wakeup(proc);
        }
    }

    spinlock_release(&sem->lock);
}
```

**经典同步问题:**

**1. 生产者-消费者(Bounded Buffer)**:
```c
semaphore_t empty;   // 空槽位数,初始 N
semaphore_t full;    // 已满槽位数,初始 0
mutex_t mutex;       // 保护缓冲区

// 生产者:
void producer(void) {
    while (1) {
        produce_item();
        sem_wait(&empty);     // 等待空槽位
        mutex_acquire(&mutex);
        add_to_buffer();
        mutex_release(&mutex);
        sem_signal(&full);    // 增加已满槽位
    }
}

// 消费者:
void consumer(void) {
    while (1) {
        sem_wait(&full);      // 等待已满槽位
        mutex_acquire(&mutex);
        remove_from_buffer();
        mutex_release(&mutex);
        sem_signal(&empty);   // 增加空槽位
        consume_item();
    }
}
```

**2. 读者-写者(Readers-Writers)**:
```c
semaphore_t rw_mutex;    // 保护资源,初始 1
semaphore_t mutex;       // 保护 readers_count,初始 1
int readers_count = 0;

// 读者:
void reader(void) {
    sem_wait(&mutex);
    readers_count++;
    if (readers_count == 1) {
        sem_wait(&rw_mutex);  // 第一个读者锁定资源
    }
    sem_signal(&mutex);

    read_data();

    sem_wait(&mutex);
    readers_count--;
    if (readers_count == 0) {
        sem_signal(&rw_mutex);  // 最后一个读者释放资源
    }
    sem_signal(&mutex);
}

// 写者:
void writer(void) {
    sem_wait(&rw_mutex);
    write_data();
    sem_signal(&rw_mutex);
}
```

**3. 哲学家就餐(Dining Philosophers)**:
```c
// 5 个哲学家,5 根筷子(叉子)
semaphore_t fork[5];  // 每根筷子初始 1

void philosopher(int i) {
    while (1) {
        think();

        // 避免死锁:奇数哲学家先拿左筷子,偶数先拿右筷子
        if (i % 2 == 0) {
            sem_wait(&fork[i]);
            sem_wait(&fork[(i + 1) % 5]);
        } else {
            sem_wait(&fork[(i + 1) % 5]);
            sem_wait(&fork[i]);
        }

        eat();

        sem_signal(&fork[i]);
        sem_signal(&fork[(i + 1) % 5]);
    }
}
```

### 读写锁(RWLock)
**原理**:
- 允许多个读者同时访问(共享锁)。
- 写者独占访问(排他锁)。
- 适用场景:读多写少(如路由表、配置文件)。

**实现(读者优先)**:
```c
typedef struct {
    uint32_t readers;        // 当前读者数
    bool writer;             // 是否有写者
    wait_queue_t read_queue;
    wait_queue_t write_queue;
    spinlock_t lock;
} rwlock_t;

void rwlock_read_acquire(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);

    while (rw->writer) {
        // 有写者,阻塞
        waitqueue_add(&rw->read_queue, current_process);
        spinlock_release(&rw->lock);
        scheduler_block(current_process);
        spinlock_acquire(&rw->lock);
    }

    rw->readers++;
    spinlock_release(&rw->lock);
}

void rwlock_read_release(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);
    rw->readers--;

    if (rw->readers == 0) {
        // 最后一个读者,唤醒写者
        process_t* writer = waitqueue_remove(&rw->write_queue);
        if (writer) {
            scheduler_wakeup(writer);
        }
    }

    spinlock_release(&rw->lock);
}

void rwlock_write_acquire(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);

    while (rw->writer || rw->readers > 0) {
        // 有写者或读者,阻塞
        waitqueue_add(&rw->write_queue, current_process);
        spinlock_release(&rw->lock);
        scheduler_block(current_process);
        spinlock_acquire(&rw->lock);
    }

    rw->writer = true;
    spinlock_release(&rw->lock);
}

void rwlock_write_release(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);
    rw->writer = false;

    // 优先唤醒所有等待的读者
    process_t* reader;
    while ((reader = waitqueue_remove(&rw->read_queue)) != NULL) {
        scheduler_wakeup(reader);
    }

    // 如果没有读者,唤醒一个写者
    if (waitqueue_empty(&rw->read_queue)) {
        process_t* writer = waitqueue_remove(&rw->write_queue);
        if (writer) {
            scheduler_wakeup(writer);
        }
    }

    spinlock_release(&rw->lock);
}
```

### 条件变量(Condition Variable)
**原理**:
- 与互斥锁配合使用,实现复杂的等待/唤醒逻辑。
- `wait()`:原子地释放锁并阻塞,被唤醒后重新获取锁。
- `signal()`:唤醒一个等待线程。
- `broadcast()`:唤醒所有等待线程。

**实现**:
```c
typedef struct {
    wait_queue_t wait_queue;
    spinlock_t lock;
} condvar_t;

void condvar_wait(condvar_t* cv, mutex_t* mutex) {
    spinlock_acquire(&cv->lock);
    waitqueue_add(&cv->wait_queue, current_process);
    spinlock_release(&cv->lock);

    // 释放互斥锁
    mutex_release(mutex);

    // 阻塞当前进程
    scheduler_block(current_process);

    // 被唤醒后重新获取互斥锁
    mutex_acquire(mutex);
}

void condvar_signal(condvar_t* cv) {
    spinlock_acquire(&cv->lock);
    process_t* proc = waitqueue_remove(&cv->wait_queue);
    if (proc) {
        scheduler_wakeup(proc);
    }
    spinlock_release(&cv->lock);
}

void condvar_broadcast(condvar_t* cv) {
    spinlock_acquire(&cv->lock);
    process_t* proc;
    while ((proc = waitqueue_remove(&cv->wait_queue)) != NULL) {
        scheduler_wakeup(proc);
    }
    spinlock_release(&cv->lock);
}
```

**应用示例(线程池)**:
```c
mutex_t task_mutex;
condvar_t task_available;
queue_t task_queue;

// 工作线程:
void worker_thread(void) {
    while (1) {
        mutex_acquire(&task_mutex);

        while (queue_empty(&task_queue)) {
            condvar_wait(&task_available, &task_mutex);
        }

        task_t* task = queue_dequeue(&task_queue);
        mutex_release(&task_mutex);

        execute_task(task);
    }
}

// 主线程(提交任务):
void submit_task(task_t* task) {
    mutex_acquire(&task_mutex);
    queue_enqueue(&task_queue, task);
    condvar_signal(&task_available);  // 唤醒一个工作线程
    mutex_release(&task_mutex);
}
```

## 实现步骤
### 1. 定义同步原语接口
kernel/include/sync.h:
```c
// sync.h — 同步原语接口
#ifndef SYNC_H
#define SYNC_H

#include "process.h"
#include <stdint.h>
#include <stdbool.h>

// ========== 等待队列 ==========
typedef struct wait_queue_node {
    process_t* process;
    struct wait_queue_node* next;
} wait_queue_node_t;

typedef struct {
    wait_queue_node_t* head;
    wait_queue_node_t* tail;
} wait_queue_t;

void waitqueue_init(wait_queue_t* wq);
void waitqueue_add(wait_queue_t* wq, process_t* proc);
process_t* waitqueue_remove(wait_queue_t* wq);
bool waitqueue_empty(wait_queue_t* wq);

// ========== 自旋锁 ==========
typedef struct {
    volatile uint32_t lock;
} spinlock_t;

void spinlock_init(spinlock_t* s);
void spinlock_acquire(spinlock_t* s);
void spinlock_release(spinlock_t* s);
bool spinlock_try_acquire(spinlock_t* s);

// 带中断保护的自旋锁
void spinlock_acquire_irqsave(spinlock_t* s, uint64_t* flags);
void spinlock_release_irqrestore(spinlock_t* s, uint64_t flags);

// ========== 互斥锁 ==========
typedef struct {
    volatile uint32_t locked;
    process_t* owner;
    wait_queue_t wait_queue;
    uint32_t original_priority;  // 优先级继承
    spinlock_t lock;             // 保护互斥锁结构
} mutex_t;

void mutex_init(mutex_t* m);
void mutex_acquire(mutex_t* m);
void mutex_release(mutex_t* m);
bool mutex_try_acquire(mutex_t* m);

// ========== 信号量 ==========
typedef struct {
    volatile int32_t count;
    wait_queue_t wait_queue;
    spinlock_t lock;
} semaphore_t;

void sem_init(semaphore_t* sem, int32_t value);
void sem_wait(semaphore_t* sem);
void sem_signal(semaphore_t* sem);
bool sem_try_wait(semaphore_t* sem);
int32_t sem_getvalue(semaphore_t* sem);

// ========== 读写锁 ==========
typedef struct {
    uint32_t readers;
    bool writer;
    wait_queue_t read_queue;
    wait_queue_t write_queue;
    spinlock_t lock;
} rwlock_t;

void rwlock_init(rwlock_t* rw);
void rwlock_read_acquire(rwlock_t* rw);
void rwlock_read_release(rwlock_t* rw);
void rwlock_write_acquire(rwlock_t* rw);
void rwlock_write_release(rwlock_t* rw);

// ========== 条件变量 ==========
typedef struct {
    wait_queue_t wait_queue;
    spinlock_t lock;
} condvar_t;

void condvar_init(condvar_t* cv);
void condvar_wait(condvar_t* cv, mutex_t* mutex);
void condvar_signal(condvar_t* cv);
void condvar_broadcast(condvar_t* cv);

#endif // SYNC_H
```

### 2. 实现等待队列
kernel/sync/waitqueue.c:
```c
// waitqueue.c — 等待队列实现
#include "sync.h"
#include "kheap.h"
#include <string.h>

void waitqueue_init(wait_queue_t* wq) {
    wq->head = NULL;
    wq->tail = NULL;
}

void waitqueue_add(wait_queue_t* wq, process_t* proc) {
    wait_queue_node_t* node = kmalloc(sizeof(wait_queue_node_t));
    node->process = proc;
    node->next = NULL;

    if (wq->tail) {
        wq->tail->next = node;
    } else {
        wq->head = node;
    }
    wq->tail = node;
}

process_t* waitqueue_remove(wait_queue_t* wq) {
    if (!wq->head) return NULL;

    wait_queue_node_t* node = wq->head;
    process_t* proc = node->process;

    wq->head = node->next;
    if (!wq->head) {
        wq->tail = NULL;
    }

    kfree(node);
    return proc;
}

bool waitqueue_empty(wait_queue_t* wq) {
    return wq->head == NULL;
}
```

### 3. 实现自旋锁
kernel/sync/spinlock.c:
```c
// spinlock.c — 自旋锁实现
#include "sync.h"

void spinlock_init(spinlock_t* s) {
    s->lock = 0;
}

void spinlock_acquire(spinlock_t* s) {
    while (!__sync_bool_compare_and_swap(&s->lock, 0, 1)) {
        // 自旋等待
        __asm__ volatile("pause");  // 减少功耗
    }
    __asm__ volatile("" ::: "memory");  // 编译器屏障
}

void spinlock_release(spinlock_t* s) {
    __asm__ volatile("" ::: "memory");  // 编译器屏障
    __sync_lock_release(&s->lock);
}

bool spinlock_try_acquire(spinlock_t* s) {
    return __sync_bool_compare_and_swap(&s->lock, 0, 1);
}

// 读取 RFLAGS 寄存器
static inline uint64_t read_rflags(void) {
    uint64_t flags;
    __asm__ volatile("pushfq; pop %0" : "=r"(flags));
    return flags;
}

// 写入 RFLAGS 寄存器
static inline void write_rflags(uint64_t flags) {
    __asm__ volatile("push %0; popfq" : : "r"(flags) : "memory", "cc");
}

void spinlock_acquire_irqsave(spinlock_t* s, uint64_t* flags) {
    *flags = read_rflags();
    __asm__ volatile("cli");  // 禁用中断
    spinlock_acquire(s);
}

void spinlock_release_irqrestore(spinlock_t* s, uint64_t flags) {
    spinlock_release(s);
    write_rflags(flags);
}
```

### 4. 实现互斥锁
kernel/sync/mutex.c:
```c
// mutex.c — 互斥锁实现
#include "sync.h"
#include "scheduler.h"
#include "log.h"

void mutex_init(mutex_t* m) {
    m->locked = 0;
    m->owner = NULL;
    m->original_priority = 0;
    waitqueue_init(&m->wait_queue);
    spinlock_init(&m->lock);
}

void mutex_acquire(mutex_t* m) {
    spinlock_acquire(&m->lock);

    if (!m->locked) {
        // 锁空闲,直接获取
        m->locked = 1;
        m->owner = scheduler_current();
        m->original_priority = m->owner->priority;
        spinlock_release(&m->lock);
        return;
    }

    // 锁已被占用,实现优先级继承
    process_t* curr = scheduler_current();
    if (curr->priority < m->owner->priority) {
        log_debug("Priority inheritance: %s (prio=%d) → %s (prio=%d)",
                  m->owner->name, m->owner->priority,
                  curr->name, curr->priority);
        scheduler_set_priority(m->owner, curr->priority);
    }

    // 加入等待队列
    waitqueue_add(&m->wait_queue, curr);
    spinlock_release(&m->lock);

    // 阻塞当前进程
    scheduler_block(curr);
}

void mutex_release(mutex_t* m) {
    spinlock_acquire(&m->lock);

    if (m->owner != scheduler_current()) {
        spinlock_release(&m->lock);
        log_error("Mutex released by non-owner!");
        return;
    }

    // 恢复原始优先级
    if (m->owner->priority != m->original_priority) {
        scheduler_set_priority(m->owner, m->original_priority);
    }

    m->locked = 0;
    m->owner = NULL;

    // 唤醒等待队列中的第一个进程
    process_t* next = waitqueue_remove(&m->wait_queue);
    if (next) {
        scheduler_wakeup(next);
    }

    spinlock_release(&m->lock);
}

bool mutex_try_acquire(mutex_t* m) {
    spinlock_acquire(&m->lock);

    if (!m->locked) {
        m->locked = 1;
        m->owner = scheduler_current();
        m->original_priority = m->owner->priority;
        spinlock_release(&m->lock);
        return true;
    }

    spinlock_release(&m->lock);
    return false;
}
```

### 5. 实现信号量
kernel/sync/semaphore.c:
```c
// semaphore.c — 信号量实现
#include "sync.h"
#include "scheduler.h"

void sem_init(semaphore_t* sem, int32_t value) {
    sem->count = value;
    waitqueue_init(&sem->wait_queue);
    spinlock_init(&sem->lock);
}

void sem_wait(semaphore_t* sem) {
    spinlock_acquire(&sem->lock);

    sem->count--;
    if (sem->count < 0) {
        // 资源不足,阻塞
        process_t* curr = scheduler_current();
        waitqueue_add(&sem->wait_queue, curr);
        spinlock_release(&sem->lock);
        scheduler_block(curr);
    } else {
        spinlock_release(&sem->lock);
    }
}

void sem_signal(semaphore_t* sem) {
    spinlock_acquire(&sem->lock);

    sem->count++;
    if (sem->count <= 0) {
        // 有等待者,唤醒一个
        process_t* proc = waitqueue_remove(&sem->wait_queue);
        if (proc) {
            scheduler_wakeup(proc);
        }
    }

    spinlock_release(&sem->lock);
}

bool sem_try_wait(semaphore_t* sem) {
    spinlock_acquire(&sem->lock);

    if (sem->count > 0) {
        sem->count--;
        spinlock_release(&sem->lock);
        return true;
    }

    spinlock_release(&sem->lock);
    return false;
}

int32_t sem_getvalue(semaphore_t* sem) {
    spinlock_acquire(&sem->lock);
    int32_t value = sem->count;
    spinlock_release(&sem->lock);
    return value;
}
```

### 6. 实现读写锁
kernel/sync/rwlock.c:
```c
// rwlock.c — 读写锁实现
#include "sync.h"
#include "scheduler.h"

void rwlock_init(rwlock_t* rw) {
    rw->readers = 0;
    rw->writer = false;
    waitqueue_init(&rw->read_queue);
    waitqueue_init(&rw->write_queue);
    spinlock_init(&rw->lock);
}

void rwlock_read_acquire(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);

    while (rw->writer || !waitqueue_empty(&rw->write_queue)) {
        // 有写者或写者在等待,阻塞(防止写者饥饿)
        process_t* curr = scheduler_current();
        waitqueue_add(&rw->read_queue, curr);
        spinlock_release(&rw->lock);
        scheduler_block(curr);
        spinlock_acquire(&rw->lock);
    }

    rw->readers++;
    spinlock_release(&rw->lock);
}

void rwlock_read_release(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);
    rw->readers--;

    if (rw->readers == 0 && !waitqueue_empty(&rw->write_queue)) {
        // 最后一个读者,唤醒一个写者
        process_t* writer = waitqueue_remove(&rw->write_queue);
        if (writer) {
            scheduler_wakeup(writer);
        }
    }

    spinlock_release(&rw->lock);
}

void rwlock_write_acquire(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);

    while (rw->writer || rw->readers > 0) {
        // 有写者或读者,阻塞
        process_t* curr = scheduler_current();
        waitqueue_add(&rw->write_queue, curr);
        spinlock_release(&rw->lock);
        scheduler_block(curr);
        spinlock_acquire(&rw->lock);
    }

    rw->writer = true;
    spinlock_release(&rw->lock);
}

void rwlock_write_release(rwlock_t* rw) {
    spinlock_acquire(&rw->lock);
    rw->writer = false;

    // 优先唤醒写者(防止写者饥饿)
    process_t* writer = waitqueue_remove(&rw->write_queue);
    if (writer) {
        scheduler_wakeup(writer);
    } else {
        // 没有写者,唤醒所有读者
        process_t* reader;
        while ((reader = waitqueue_remove(&rw->read_queue)) != NULL) {
            scheduler_wakeup(reader);
        }
    }

    spinlock_release(&rw->lock);
}
```

### 7. 实现条件变量
kernel/sync/condvar.c:
```c
// condvar.c — 条件变量实现
#include "sync.h"
#include "scheduler.h"

void condvar_init(condvar_t* cv) {
    waitqueue_init(&cv->wait_queue);
    spinlock_init(&cv->lock);
}

void condvar_wait(condvar_t* cv, mutex_t* mutex) {
    spinlock_acquire(&cv->lock);
    process_t* curr = scheduler_current();
    waitqueue_add(&cv->wait_queue, curr);
    spinlock_release(&cv->lock);

    // 释放互斥锁
    mutex_release(mutex);

    // 阻塞当前进程
    scheduler_block(curr);

    // 被唤醒后重新获取互斥锁
    mutex_acquire(mutex);
}

void condvar_signal(condvar_t* cv) {
    spinlock_acquire(&cv->lock);
    process_t* proc = waitqueue_remove(&cv->wait_queue);
    if (proc) {
        scheduler_wakeup(proc);
    }
    spinlock_release(&cv->lock);
}

void condvar_broadcast(condvar_t* cv) {
    spinlock_acquire(&cv->lock);
    process_t* proc;
    while ((proc = waitqueue_remove(&cv->wait_queue)) != NULL) {
        scheduler_wakeup(proc);
    }
    spinlock_release(&cv->lock);
}
```

### 8. 创建测试程序
kernel/tests/test_sync.c:
```c
// test_sync.c — 同步原语测试
#include "sync.h"
#include "scheduler.h"
#include "log.h"

// 共享计数器(测试竞态条件)
volatile int shared_counter = 0;
spinlock_t counter_lock;

// 测试自旋锁
void test_spinlock_worker(void) {
    for (int i = 0; i < 1000; i++) {
        spinlock_acquire(&counter_lock);
        shared_counter++;
        spinlock_release(&counter_lock);
        yield();
    }

    log_info("[Spinlock] Worker finished, counter=%d", shared_counter);
    sys_exit(0);
}

void test_spinlock(void) {
    log_info("=== Testing Spinlock ===");
    shared_counter = 0;
    spinlock_init(&counter_lock);

    // 创建 3 个进程,每个递增 1000 次
    for (int i = 0; i < 3; i++) {
        process_t* proc = process_create_kernel("spinlock_worker", test_spinlock_worker);
        scheduler_enqueue(proc);
    }

    yield();

    // 等待完成(简化)
    for (int i = 0; i < 100; i++) {
        timer_sleep(10);
    }

    log_info("[Spinlock] Final counter: %d (expected 3000)", shared_counter);
}

// 测试互斥锁与优先级继承
mutex_t test_mutex;

void test_mutex_high_prio(void) {
    log_info("[Mutex] High priority process waiting for mutex...");
    mutex_acquire(&test_mutex);
    log_info("[Mutex] High priority acquired mutex!");
    mutex_release(&test_mutex);
    sys_exit(0);
}

void test_mutex_low_prio(void) {
    mutex_acquire(&test_mutex);
    log_info("[Mutex] Low priority holding mutex...");

    // 持有锁 1 秒(模拟长时间临界区)
    for (volatile int i = 0; i < 100000000; i++);

    log_info("[Mutex] Low priority releasing mutex");
    mutex_release(&test_mutex);
    sys_exit(0);
}

void test_mutex(void) {
    log_info("=== Testing Mutex & Priority Inheritance ===");
    mutex_init(&test_mutex);

    // 创建低优先级进程,先获取锁
    process_t* low = process_create_kernel("mutex_low", test_mutex_low_prio);
    scheduler_set_priority(low, 130);
    scheduler_enqueue(low);

    yield();
    timer_sleep(10);

    // 创建高优先级进程,尝试获取锁(触发优先级继承)
    process_t* high = process_create_kernel("mutex_high", test_mutex_high_prio);
    scheduler_set_priority(high, 90);
    scheduler_enqueue(high);

    yield();

    for (int i = 0; i < 100; i++) {
        timer_sleep(10);
    }
}

// 测试信号量(生产者-消费者)
#define BUFFER_SIZE 5
int buffer[BUFFER_SIZE];
int in = 0, out = 0;

semaphore_t empty, full;
mutex_t buffer_mutex;

void producer(void) {
    for (int i = 0; i < 10; i++) {
        sem_wait(&empty);
        mutex_acquire(&buffer_mutex);

        buffer[in] = i;
        log_info("[Producer] Produced: %d (in=%d)", i, in);
        in = (in + 1) % BUFFER_SIZE;

        mutex_release(&buffer_mutex);
        sem_signal(&full);

        yield();
    }

    log_info("[Producer] Finished");
    sys_exit(0);
}

void consumer(void) {
    for (int i = 0; i < 10; i++) {
        sem_wait(&full);
        mutex_acquire(&buffer_mutex);

        int item = buffer[out];
        log_info("[Consumer] Consumed: %d (out=%d)", item, out);
        out = (out + 1) % BUFFER_SIZE;

        mutex_release(&buffer_mutex);
        sem_signal(&empty);

        yield();
    }

    log_info("[Consumer] Finished");
    sys_exit(0);
}

void test_semaphore(void) {
    log_info("=== Testing Semaphore (Producer-Consumer) ===");

    sem_init(&empty, BUFFER_SIZE);
    sem_init(&full, 0);
    mutex_init(&buffer_mutex);

    process_t* prod = process_create_kernel("producer", producer);
    process_t* cons = process_create_kernel("consumer", consumer);

    scheduler_enqueue(prod);
    scheduler_enqueue(cons);

    yield();

    for (int i = 0; i < 100; i++) {
        timer_sleep(10);
    }
}
```

### 9. 更新内核入口
kernel64.c(更新 kmain):
```c
void kmain(void) {
    // ... 前面的初始化 ...

    log_info("=== Testing Synchronization Primitives ===");
    test_spinlock();
    test_mutex();
    test_semaphore();

    log_info("=== Chapter 4 Complete ===");
    log_info("Summary:");
    log_info("- Step 17: Task switching & context save (TSS)");
    log_info("- Step 18: Process/thread model & address space");
    log_info("- Step 19: System call interface & ABI");
    log_info("- Step 20: Scheduler (Round-Robin + Priority)");
    log_info("- Step 21: Synchronization primitives (Lock, Mutex, Semaphore)");
    log_info("");
    log_info("Ready for Chapter 5: User-space & System Services");
    log_info("- Step 22: ELF loader & user program execution");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本
```makefile
OBJS = ... waitqueue.o spinlock.o mutex.o semaphore.o rwlock.o condvar.o test_sync.o

waitqueue.o: kernel/sync/waitqueue.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

spinlock.o: kernel/sync/spinlock.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

mutex.o: kernel/sync/mutex.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

semaphore.o: kernel/sync/semaphore.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

rwlock.o: kernel/sync/rwlock.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

condvar.o: kernel/sync/condvar.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

test_sync.o: kernel/tests/test_sync.c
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
[0ms] [INFO] === Testing Synchronization Primitives ===
[1ms] [INFO] === Testing Spinlock ===
[10ms] [INFO] [Spinlock] Worker finished, counter=1000
[20ms] [INFO] [Spinlock] Worker finished, counter=2000
[30ms] [INFO] [Spinlock] Worker finished, counter=3000
[30ms] [INFO] [Spinlock] Final counter: 3000 (expected 3000)
[31ms] [INFO] === Testing Mutex & Priority Inheritance ===
[32ms] [INFO] [Mutex] Low priority holding mutex...
[33ms] [INFO] [Mutex] High priority process waiting for mutex...
[33ms] [DEBUG] Priority inheritance: mutex_low (prio=130) → mutex_high (prio=90)
[100ms] [INFO] [Mutex] Low priority releasing mutex
[100ms] [INFO] [Mutex] High priority acquired mutex!
[101ms] [INFO] === Testing Semaphore (Producer-Consumer) ===
[102ms] [INFO] [Producer] Produced: 0 (in=0)
[103ms] [INFO] [Consumer] Consumed: 0 (out=0)
[104ms] [INFO] [Producer] Produced: 1 (in=1)
[105ms] [INFO] [Consumer] Consumed: 1 (out=1)
...
[150ms] [INFO] [Producer] Finished
[151ms] [INFO] [Consumer] Finished
[152ms] [INFO] === Chapter 4 Complete ===
```

## 常见问题与排查
- 死锁(Deadlock):
  - 问题:多个进程循环等待锁。
  - 排查:打印锁持有者和等待者,检查锁顺序。
  - 解决:统一锁获取顺序,使用 try_acquire 避免阻塞。
- 优先级反转未解决:
  - 问题:高优先级进程长时间等待低优先级进程。
  - 排查:检查优先级继承是否正确实现。
  - 解决:确保 mutex_acquire 中调用 scheduler_set_priority。
- 进程唤醒后立即阻塞:
  - 问题:唤醒后锁仍被占用(惊群效应,Thundering Herd)。
  - 解决:使用条件变量,在 while 循环中检查条件。
- 自旋锁死锁:
  - 问题:中断处理程序尝试获取同一把锁。
  - 解决:使用 spinlock_acquire_irqsave。
- 信号量计数错误:
  - 问题:sem_wait 后 count 为负数,但未阻塞。
  - 排查:检查 count < 0 判断逻辑。

## 进阶扩展
### 1. 无锁数据结构(Lock-Free)
使用 CAS 实现无锁栈:
```c
typedef struct node {
    int data;
    struct node* next;
} node_t;

typedef struct {
    node_t* head;
} lockfree_stack_t;

void push(lockfree_stack_t* stack, node_t* node) {
    node_t* old_head;
    do {
        old_head = stack->head;
        node->next = old_head;
    } while (!__sync_bool_compare_and_swap(&stack->head, old_head, node));
}

node_t* pop(lockfree_stack_t* stack) {
    node_t* old_head;
    node_t* new_head;
    do {
        old_head = stack->head;
        if (!old_head) return NULL;
        new_head = old_head->next;
    } while (!__sync_bool_compare_and_swap(&stack->head, old_head, new_head));
    return old_head;
}
```

### 2. RCU(Read-Copy-Update)
Linux 内核高性能读写机制:
```c
// 读者:无锁
void rcu_read_lock(void) { }
void rcu_read_unlock(void) { }

// 写者:复制-更新-等待
void update_data(data_t* new_data) {
    data_t* old = rcu_dereference(global_data);
    rcu_assign_pointer(global_data, new_data);
    synchronize_rcu();  // 等待所有读者完成
    kfree(old);
}
```

### 3. 死锁检测算法
资源分配图(Resource Allocation Graph):
```c
// 检测是否存在环
bool detect_deadlock(void) {
    // 构建等待图: 进程 → 锁 → 进程
    // DFS 检测环
    for (each process P) {
        if (has_cycle_from(P)) {
            return true;
        }
    }
    return false;
}
```

### 4. 自适应锁(Adaptive Lock)
短时间自旋,长时间阻塞:
```c
void adaptive_acquire(lock_t* lock) {
    int spin_count = 0;
    while (!try_acquire(lock)) {
        spin_count++;
        if (spin_count > SPIN_LIMIT) {
            // 切换为阻塞模式
            block_on_lock(lock);
            return;
        }
        __asm__ volatile("pause");
    }
}
```

### 5. 公平锁(Fair Lock)
FIFO 顺序获取锁:
```c
typedef struct {
    uint32_t ticket;    // 下一个票号
    uint32_t serving;   // 当前服务的票号
} ticket_lock_t;

void ticket_acquire(ticket_lock_t* lock) {
    uint32_t my_ticket = __sync_fetch_and_add(&lock->ticket, 1);
    while (lock->serving != my_ticket) {
        __asm__ volatile("pause");
    }
}

void ticket_release(ticket_lock_t* lock) {
    lock->serving++;
}
```

## 第四章总结:进程、系统调用与调度
经过 Step 17 到 Step 21,我们完成了操作系统多任务支持的完整实现,从底层的任务切换到高层的同步原语,构建了一个功能完备的多进程/多线程操作系统内核。

**各步骤回顾:**

**Step 17 — 任务切换与上下文保存**
- 实现了 CPU 上下文结构(cpu_context_t),保存所有通用寄存器、RIP、RFLAGS。
- 实现了汇编级别的 switch_to() 函数,通过栈操作实现上下文切换。
- 配置了 TSS(Task State Segment),支持用户态到内核态的栈切换。
- 建立了任务控制块(task_t)和任务队列,为调度器奠定基础。

**Step 18 — 进程/线程模型与地址空间**
- 扩展任务为完整的进程控制块(process_t/PCB),包含 PID、PPID、优先级、状态。
- 实现了进程地址空间隔离,每个进程拥有独立的 CR3 页表。
- 设计了虚拟内存区域(VMA)管理,支持代码段、数据段、堆、栈的独立映射。
- 区分了进程(独立地址空间)和线程(共享地址空间)的概念。
- 实现了文件描述符表(fd_table),支持进程级别的文件管理。

**Step 19 — 系统调用接口与 ABI 设计**
- 配置了 x86-64 syscall/sysret 机制,通过 MSR 寄存器设置内核入口。
- 定义了 System V ABI 参数传递规则(RAX=syscall_nr, RDI/RSI/RDX/R10/R8/R9=args)。
- 实现了系统调用表和分发器,支持通过编号索引系统调用处理函数。
- 实现了核心系统调用:read、write、open、close、exit、getpid。
- 建立了用户态与内核态的双向桥梁,为用户程序访问内核服务提供标准接口。

**Step 20 — 调度器:时间片轮转到优先级可抢占**
- 实现了多级优先级队列(140 个优先级,0-139),支持实时、普通、后台进程。
- 实现了时间片轮转(Round-Robin)调度,每个进程获得公平的 CPU 时间。
- 实现了优先级可抢占机制,高优先级进程可打断低优先级进程。
- 集成了定时器中断调度,每次时钟滴答检查时间片耗尽并触发调度。
- 实现了进程状态转换(READY ↔ RUNNING ↔ BLOCKED),支持阻塞/唤醒操作。

**Step 21 — 同步原语:自旋锁、互斥与信号量**
- 实现了自旋锁(Spinlock),使用 CAS 原子操作保护短临界区。
- 实现了互斥锁(Mutex),支持阻塞等待和优先级继承,解决优先级反转问题。
- 实现了信号量(Semaphore),支持资源计数和进程协作(如生产者-消费者)。
- 实现了读写锁(RWLock),允许多个读者并发访问,提升并发性能。
- 实现了条件变量(Condition Variable),支持复杂的等待/唤醒逻辑。
- 实现了等待队列(Wait Queue),为阻塞/唤醒操作提供基础数据结构。

**技术突破:**
1. **并发安全**:所有共享资源访问都通过同步原语保护,避免竞态条件。
2. **实时响应**:优先级可抢占调度 + 优先级继承,保证高优先级任务及时执行。
3. **资源管理**:信号量实现资源池管理,防止资源耗尽和死锁。
4. **死锁避免**:统一锁顺序、try_acquire 非阻塞获取、超时机制。

**性能优化:**
- 自旋锁:短临界区无上下文切换开销。
- 读写锁:读多写少场景提升并发性能。
- 优先级继承:避免高优先级进程长时间等待。
- 无锁数据结构:进阶扩展,完全消除锁开销。

## 本步骤承上启下
**承接 Step 17-20:**
- 任务切换机制(switch_to)为同步原语提供了上下文切换能力。
- 进程模型(process_t)为互斥锁提供了 owner 字段和优先级信息。
- 系统调用接口为用户态提供了 pthread_mutex_lock 等同步 API。
- 调度器的阻塞/唤醒机制(scheduler_block/scheduler_wakeup)是所有阻塞型同步原语的基础。

**为第五章奠基:**

第四章完成了操作系统内核态的核心功能,第五章将转向用户态:

**Step 22 — ELF 用户程序加载与启动**
- 解析 ELF 文件格式,加载代码段、数据段到进程地址空间。
- 创建用户栈,设置 argc/argv/envp 参数。
- 跳转到用户态 _start 入口,开始执行用户程序。
- 同步原语将用于保护 ELF 加载器访问文件系统和内存分配器。

**Step 23 — 基础用户态库(libc 子集)与 I/O**
- 封装系统调用为标准 C 库函数(open/read/write/close/malloc/free)。
- 实现 pthread 线程库,封装 mutex/semaphore 为 pthread_mutex_t/pthread_sem_t。
- 用户程序将使用同步原语保护共享数据结构(如全局变量、文件缓冲区)。

**Step 24 — 简易 Shell 与用户空间工具集**
- 实现命令行解释器,支持 fork/exec/wait 创建子进程。
- Shell 将使用信号量管理前台/后台进程,使用互斥锁保护作业表。

**跨章节衔接:**
- 第三章(设备与存储)提供的 VFS 和块设备驱动,将在用户程序加载时读取 ELF 文件。
- 第二章(中断与内存)提供的内存分配器(kmalloc)和页表管理(vmm),为进程创建分配内存。
- 第一章(引导与内核)建立的 64 位长模式环境,支持用户态与内核态的特权级切换。

**展望:**
完成第五章后,操作系统将具备:
- 加载并执行 ELF 格式的用户程序。
- 提供标准 C 库和 POSIX 线程库。
- 运行交互式 Shell,支持管道、重定向、作业控制。

此时,操作系统已经可以运行简单的 Unix 风格应用程序,具备了实用价值。后续的可选扩展章节(多核、网络、图形)将进一步提升系统能力,但核心功能已在前五章完成。

## 结语
第四章是操作系统教程的核心章节,涵盖了多任务操作系统的所有关键技术。从任务切换的汇编代码,到调度算法的设计,再到同步原语的实现,每一步都是操作系统工程的精华。完成本章后,你已经掌握了现代操作系统内核开发的核心技能,能够理解 Linux、Windows、macOS 等商业操作系统的底层机制。

下一章将进入用户态世界,实现 ELF 加载器和用户态库,让操作系统真正"可用"。这将是从理论到实践、从内核到应用的关键跨越。

继续前进,向着完整的操作系统迈进!
