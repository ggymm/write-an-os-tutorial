# 从零实现操作系统：Step 9 — 定时器（PIT/HPET）与时钟中断

所属章节：第二章「中断与内存基础设施」（Step 7–12）

本步骤在 Step 8 已配置的 PIC 与 IRQ 管理框架基础上，配置可编程间隔定时器（PIT）生成周期性时钟中断，并注册 IRQ0 处理器实现系统滴答计数。我们将实现时钟中断处理、系统时间追踪、简单延迟函数与时钟频率校准等功能，为后续的抢占式调度（Step 20）与定时器子系统奠定基础。

## 目标与验收标准
- 理解 8253/8254 PIT 架构与工作模式（通道 0 用于系统定时器，连接到 IRQ0）。
- 配置 PIT 通道 0 为方波模式（Mode 2/3），生成可配置频率的时钟中断（默认 100 Hz）。
- 注册 IRQ0 处理器，在时钟中断中维护全局滴答计数器（tick counter）。
- 实现基于滴答计数的延迟函数（`sleep_ms`）与系统运行时间查询（`uptime_ms`）。
- 在屏幕周期性打印滴答计数或时间戳，验证时钟中断正常工作。
- 简要介绍 HPET（高精度事件定时器）作为 PIT 的现代替代方案（可选扩展）。

## 为什么需要定时器
- 时间片调度：抢占式多任务需要定时器定期触发上下文切换。
- 时间管理：操作系统需要追踪运行时间、实现延迟/超时、处理定时器事件。
- 性能分析：分析工具依赖高精度时间戳（如 RDTSC、HPET）。
- 电源管理：空闲时使用 `hlt` 等待下一个时钟中断，降低功耗。

## 知识要点
### 8253/8254 PIT 架构
PIT 包含 3 个独立计数器通道（Channel 0–2）：
- Channel 0：系统定时器，输出连接到 IRQ0（PIC Master）。
- Channel 1：DRAM 刷新（传统用途，现代系统不使用）。
- Channel 2：PC 扬声器控制（输出到系统喇叭）。

端口定义：
- 0x40：Channel 0 数据端口（读写计数器值）
- 0x41：Channel 1 数据端口
- 0x42：Channel 2 数据端口
- 0x43：命令/模式寄存器（写入配置字节）

### PIT 工作模式（Mode）
| Mode | 名称 | 输出波形 | 用途 |
|------|------|----------|------|
| 0 | 中断触发 | 单次脉冲 | 一次性定时器 |
| 1 | 硬件可重触发单次 | 单次脉冲 | 硬件触发器 |
| 2 | 速率发生器 | 周期性脉冲（下降沿） | 系统定时器 |
| 3 | 方波发生器 | 方波（对称） | 系统定时器 |
| 4 | 软件触发 | 单次脉冲 | 软件控制定时 |
| 5 | 硬件触发 | 单次脉冲 | 硬件触发器 |

本步骤使用 Mode 3（方波），频率计算公式：
```
输出频率 = 基准频率 / 分频值
基准频率（PIT） = 1193182 Hz（约 1.19 MHz）
分频值（Divisor）= 基准频率 / 期望频率

示例：100 Hz 时钟中断
  Divisor = 1193182 / 100 ≈ 11932（0x2E9C）
```

### 命令字节格式（端口 0x43）
```
Bits   Field
7-6    通道选择（00=Channel 0, 01=Channel 1, 10=Channel 2, 11=读回命令）
5-4    访问模式（01=低字节, 10=高字节, 11=先低后高）
3-1    工作模式（000=Mode 0, 001=Mode 1, ..., 111=Mode 3）
0      计数格式（0=二进制, 1=BCD）

示例：配置 Channel 0 为 Mode 3，先低后高字节，二进制计数
  命令字节 = 00 11 011 0 = 0x36
```

## 实现步骤
### 1. 定义 PIT 常量与接口（C 头文件）
kernel/include/timer.h：
```c
// timer.h — PIT 定时器与时钟中断接口
#ifndef TIMER_H
#define TIMER_H

#include <stdint.h>

// PIT 端口定义
#define PIT_CHANNEL0    0x40  // Channel 0 数据端口
#define PIT_CHANNEL1    0x41  // Channel 1 数据端口
#define PIT_CHANNEL2    0x42  // Channel 2 数据端口
#define PIT_COMMAND     0x43  // 命令/模式寄存器

// PIT 基准频率（Hz）
#define PIT_FREQUENCY   1193182

// 默认时钟中断频率（Hz）
#define TIMER_FREQ      100

// 初始化 PIT（配置为指定频率的时钟中断）
void timer_init(uint32_t frequency);

// 时钟中断处理器（由 IRQ0 调用）
void timer_handler(void);

// 获取系统滴答计数（自启动以来的时钟中断次数）
uint64_t timer_get_ticks(void);

// 获取系统运行时间（毫秒）
uint64_t uptime_ms(void);

// 延迟指定毫秒数（忙等待版本）
void sleep_ms(uint32_t milliseconds);

#endif // TIMER_H
```

### 2. PIT 初始化与时钟中断处理实现
kernel/arch/x86_64/timer.c：
```c
// timer.c — PIT 定时器配置与时钟中断处理
#include "timer.h"
#include "pic.h"
#include <stdint.h>

// 端口 I/O 内联函数
static inline void outb(uint16_t port, uint8_t val) {
    __asm__ volatile("outb %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint8_t inb(uint16_t port) {
    uint8_t ret;
    __asm__ volatile("inb %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

// 全局滴答计数器（每次时钟中断递增）
static volatile uint64_t ticks = 0;

// 当前时钟频率（Hz）
static uint32_t timer_frequency = 0;

extern void kprintf(const char* fmt, ...);

// 初始化 PIT（配置 Channel 0 为指定频率的方波）
void timer_init(uint32_t frequency) {
    // 计算分频值
    uint32_t divisor = PIT_FREQUENCY / frequency;
    if (divisor > 65535) divisor = 65535;  // 限制在 16 位范围内
    if (divisor < 1) divisor = 1;

    timer_frequency = frequency;

    // 发送命令字节：Channel 0, 先低后高字节, Mode 3（方波）, 二进制
    outb(PIT_COMMAND, 0x36);

    // 写入分频值（先低字节，后高字节）
    outb(PIT_CHANNEL0, (uint8_t)(divisor & 0xFF));
    outb(PIT_CHANNEL0, (uint8_t)((divisor >> 8) & 0xFF));

    // 注册 IRQ0 处理器
    irq_register_handler(0, timer_handler);

    kprintf("[TIMER] PIT initialized: %d Hz (divisor=%d)\n", frequency, divisor);
}

// 时钟中断处理器（由 IRQ0 调用）
void timer_handler(void) {
    ticks++;

    // 可选：每秒打印一次（调试用）
    if (ticks % timer_frequency == 0) {
        uint64_t seconds = ticks / timer_frequency;
        kprintf("[TIMER] Uptime: %d seconds (%d ticks)\n", (uint32_t)seconds, (uint32_t)ticks);
    }
}

// 获取系统滴答计数
uint64_t timer_get_ticks(void) {
    return ticks;
}

// 获取系统运行时间（毫秒）
uint64_t uptime_ms(void) {
    return (ticks * 1000) / timer_frequency;
}

// 延迟指定毫秒数（忙等待版本，不推荐用于生产环境）
void sleep_ms(uint32_t milliseconds) {
    uint64_t target = ticks + (milliseconds * timer_frequency) / 1000;
    while (ticks < target) {
        __asm__ volatile("hlt");  // 等待下一个时钟中断
    }
}
```

说明：
- `timer_handler` 在每次时钟中断时递增 `ticks`，并在每秒打印一次信息（可按需调整或禁用）。
- `sleep_ms` 使用 `hlt` 等待中断，比纯忙等待节省 CPU 资源，但仍为阻塞式延迟。
- 生产环境应实现非阻塞定时器队列（维护超时事件列表并在时钟中断中触发回调）。

### 3. 更新内核入口（初始化定时器）
kernel64.c（更新 kmain）：
```c
#include "idt.h"
#include "pic.h"
#include "timer.h"

extern void kprintf(const char* fmt, ...);

void kmain(void) {
    kprintf("Kernel started in 64-bit mode\n");

    // 初始化 IDT（异常 + IRQ 处理器）
    idt_init();

    // 初始化 PIC（重映射 IRQ）
    pic_init();

    // 初始化定时器（100 Hz 时钟中断）
    timer_init(TIMER_FREQ);

    // 启用硬件中断
    __asm__ volatile("sti");
    kprintf("[KMAIN] Interrupts enabled\n");

    // 测试：延迟 3 秒
    kprintf("[TEST] Sleeping for 3 seconds...\n");
    sleep_ms(3000);
    kprintf("[TEST] Woke up! Uptime: %d ms\n", (uint32_t)uptime_ms());

    // 主循环（等待中断）
    kprintf("Kernel is idle, waiting for interrupts...\n");
    for (;;) {
        __asm__ volatile("hlt");
    }
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o kprintf.o

kernel64.elf: $(OBJS)
	x86_64-elf-ld -nostdlib -T link64.ld -o $@ $^

timer.o: kernel/arch/x86_64/timer.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证
```bash
# 构建内核
make kernel64.elf

# 更新镜像
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 启动 QEMU
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy
```

预期输出：
```
Kernel started in 64-bit mode
[IDT] Initialized with 32 exception handlers + 16 IRQ handlers
[PIC] Initialized: IRQ 0-7 -> IDT 32-39, IRQ 8-15 -> IDT 40-47
[TIMER] PIT initialized: 100 Hz (divisor=11932)
[KMAIN] Interrupts enabled
[TEST] Sleeping for 3 seconds...
[TIMER] Uptime: 1 seconds (100 ticks)
[TIMER] Uptime: 2 seconds (200 ticks)
[TIMER] Uptime: 3 seconds (300 ticks)
[TEST] Woke up! Uptime: 3000 ms
Kernel is idle, waiting for interrupts...
[TIMER] Uptime: 4 seconds (400 ticks)
[TIMER] Uptime: 5 seconds (500 ticks)
...
```

说明：屏幕每秒打印一次时间信息，说明时钟中断正常工作。`sleep_ms(3000)` 在约 3 秒后返回，验证延迟函数正确。

## 常见问题与排查
- 时钟中断未触发（无输出）：
  - 检查 `sti` 是否执行（确认中断已启用）。
  - 确认 IRQ0 已注册并取消屏蔽（`irq_register_handler` 自动调用 `pic_unmask_irq`）。
  - 检查 PIT 命令字节（0x36）与分频值是否正确写入。
- 时钟频率不准确：
  - 验证分频值计算：`divisor = 1193182 / frequency`。
  - 在虚拟机中，时钟精度可能受主机调度影响（正常现象）。
  - 使用 RDTSC 指令或 HPET 可获得更高精度。
- `sleep_ms` 延迟不准确：
  - 检查 `timer_frequency` 是否正确设置。
  - 忙等待版本有 ±1 个时钟周期的误差（100 Hz = ±10 ms）。
- 系统卡死：
  - 确认 `timer_handler` 未死循环或触发异常。
  - 检查 `ticks` 是否正常递增（可在处理器中打印）。

## 进阶：读取 PIT 计数器当前值
PIT 计数器从分频值倒计数到 0，可用于微秒级延迟或性能测量：
```c
// 读取 Channel 0 当前计数值（需发送锁存命令）
uint16_t pit_read_count(void) {
    outb(PIT_COMMAND, 0x00);  // 锁存 Channel 0 计数值
    uint8_t low = inb(PIT_CHANNEL0);
    uint8_t high = inb(PIT_CHANNEL0);
    return (high << 8) | low;
}
```

## 可选扩展：HPET（高精度事件定时器）
HPET 是 PIT 的现代替代品，提供更高精度（通常 ≥10 MHz）与多通道支持。
- 基址从 ACPI 表（HPET Table）或 MMIO 地址 0xFED00000 获取。
- 支持单次与周期模式，可用于高精度定时器与时间戳。
- 配置复杂度高于 PIT，建议在 Step 25（ACPI 解析）后实现。

HPET 基本结构（MMIO 寄存器）：
```
0x00  GENERAL_CAPABILITIES_ID      （只读，包含时钟周期与计数器数量）
0x10  GENERAL_CONFIGURATION        （读写，启用/禁用 HPET）
0xF0  MAIN_COUNTER_VALUE            （主计数器，64 位）
0x100 TIMER0_CONFIG_CAPABILITY      （定时器 0 配置与能力）
0x108 TIMER0_COMPARATOR_VALUE       （定时器 0 比较值）
...
```

示例：启用 HPET 并配置定时器 0 为周期模式（伪代码）：
```c
volatile uint64_t* hpet_base = (uint64_t*)0xFED00000;
uint64_t caps = hpet_base[0x00 / 8];
uint32_t period_fs = caps >> 32;  // 时钟周期（飞秒）

// 启用 HPET
hpet_base[0x10 / 8] = 1;

// 配置定时器 0：周期模式，启用中断
hpet_base[0x100 / 8] = (1 << 2) | (1 << 3) | (1 << 6);  // 周期 + 32 位 + 中断启用
uint64_t ticks_per_ms = (1000000000000ULL / period_fs);  // 每毫秒的 HPET 滴答数
hpet_base[0x108 / 8] = ticks_per_ms * 10;  // 10 ms 周期
```

说明：HPET 配置涉及 ACPI 表解析、MMIO 映射与中断路由（IOAPIC），将在后续可选章节详细介绍。

## 时钟频率选择建议
- 100 Hz（本步骤默认）：适合桌面系统，时间片 10 ms，响应性较好。
- 1000 Hz（服务器/实时系统）：时间片 1 ms，响应更快但中断开销高。
- 250 Hz（折中方案）：平衡响应性与 CPU 开销。
- 可变频率（Tickless Kernel）：动态调整下一个中断时间，降低空闲时的唤醒次数（需复杂的定时器队列管理）。

## 与目录的衔接（Step 10–20）
- Step 10 — 内存探测（E820）与物理页帧分配器：解析 BIOS E820 内存地图，实现物理页分配与释放。
- Step 11 — 虚拟内存与页表管理：实现页表映射、取消映射与权限管理。
- Step 12 — 内核堆与内存分配器：实现 kmalloc/kfree 与 slab 分配器。
- Step 20 — 调度器：时间片轮转到优先级可抢占（利用时钟中断实现抢占式调度）。

完成本步骤后，你的内核已具备时间追踪与周期性中断能力，可以实现延迟、超时、调度器等依赖时间的功能，为构建完整的多任务操作系统奠定基础。

## 附录：时间测量精度对比
| 方法 | 精度 | 用途 | 优点 | 缺点 |
|------|------|------|------|------|
| PIT | ~838 ns（1.19 MHz） | 系统时钟、调度 | 简单、兼容性好 | 精度低、单通道 |
| RDTSC | <1 ns（CPU 频率） | 性能分析、微秒级延迟 | 极高精度 | 多核不同步、频率变化 |
| HPET | ~100 ns（≥10 MHz） | 高精度定时器、多媒体 | 高精度、多通道 | 配置复杂、需 ACPI |
| APIC Timer | ~1 μs | 每核独立定时器 | SMP 友好 | 需 APIC 支持 |

建议：系统时钟使用 PIT（或 HPET），性能测量使用 RDTSC（需校准并处理多核同步问题）。
