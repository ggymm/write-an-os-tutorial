# 从零实现操作系统：Step 13 — 串口（COM1）驱动与日志子系统

所属章节：第三章「设备与存储」（Step 13–16）

## 章节概述
在完成第二章的内核基础设施（中断、内存、定时器）后，我们进入第三章「设备与存储」。本章将实现操作系统与外部世界交互的关键能力：设备驱动与持久化存储。我们将从最基础的字符设备（串口）开始，逐步构建键盘输入、块设备（硬盘）驱动，最终实现虚拟文件系统，为用户程序提供统一的文件访问接口。

第三章的学习路径：
- **Step 13（本步骤）**：串口驱动与日志子系统 — 建立稳定的调试输出通道
- **Step 14**：键盘与文本终端 — 实现用户输入与交互式控制台
- **Step 15**：块设备驱动（ATA/AHCI）— 读写硬盘，访问持久化存储
- **Step 16**：虚拟文件系统（VFS）与文件系统驱动 — 统一文件访问接口

## 本步骤目标与验收标准
本步骤将实现 16550 UART 串口驱动（COM1），建立标准化的内核日志子系统，替换之前使用的 VGA 文本输出。串口是最可靠的调试工具，不受图形模式切换影响，支持日志重定向与远程调试。

具体目标：
- 配置 COM1 串口（I/O 端口 0x3F8），设置波特率、数据位、停止位与奇偶校验。
- 实现串口字符输出（轮询方式），支持字符串与格式化输出。
- 建立日志子系统：支持日志级别（DEBUG/INFO/WARN/ERROR）、时间戳与源文件定位。
- 提供统一日志接口（`log_debug`, `log_info`, `log_warn`, `log_error`），替换 `kprintf`。
- 在 QEMU 中验证串口输出（`-serial stdio` 或重定向到文件）。

## 为什么优先实现串口
- **可靠性**：串口是最简单稳定的字符设备，不依赖图形模式，不会被屏幕切换影响。
- **调试友好**：支持日志重定向到文件、远程串口调试，便于长时间运行的内核测试。
- **标准化**：为后续设备驱动建立标准接口模式（初始化、读、写、控制）。
- **隔离关注点**：将日志输出与显示分离，VGA 可专注于用户界面，串口专注于诊断。

## 知识要点
### 16550 UART 串口架构
16550 是经典的 UART（通用异步收发器）芯片，PC 兼容机通常有 4 个串口（COM1–COM4），本步骤使用 COM1。

COM1 端口基址：0x3F8（COM2=0x2F8，COM3=0x3E8，COM4=0x2E8）

寄存器偏移（相对基址）：
| 偏移 | 名称 | 读/写 | 功能 |
|------|------|-------|------|
| +0 | 数据寄存器（THR/RBR） | 读写 | 发送/接收数据（DLAB=0） |
| +0 | 分频器低字节（DLL） | 读写 | 波特率分频器低 8 位（DLAB=1） |
| +1 | 分频器高字节（DLH） | 读写 | 波特率分频器高 8 位（DLAB=1） |
| +1 | 中断使能寄存器（IER） | 读写 | 使能接收/发送中断（DLAB=0） |
| +2 | 中断标识寄存器（IIR） | 只读 | 中断类型与 FIFO 状态 |
| +2 | FIFO 控制寄存器（FCR） | 只写 | 启用 FIFO、清空缓冲区 |
| +3 | 线路控制寄存器（LCR） | 读写 | 数据位、停止位、奇偶校验、DLAB 位 |
| +4 | 调制解调器控制寄存器（MCR） | 读写 | DTR/RTS 信号控制 |
| +5 | 线路状态寄存器（LSR） | 只读 | 发送/接收缓冲区状态、错误标志 |
| +6 | 调制解调器状态寄存器（MSR） | 只读 | CTS/DSR 等调制解调器信号 |
| +7 | 暂存寄存器（Scratch） | 读写 | 测试用寄存器 |

### 线路控制寄存器（LCR，端口 +3）
```
Bit 7:   DLAB（分频器锁存访问位，1=访问 DLL/DLH，0=访问 THR/RBR/IER）
Bit 6:   Break 信号
Bit 5-3: 奇偶校验（000=无，001=奇校验，011=偶校验）
Bit 2:   停止位（0=1 位，1=1.5/2 位）
Bit 1-0: 数据位（00=5位，01=6位，10=7位，11=8位）

示例：8 数据位，1 停止位，无奇偶校验 = 0x03
```

### 线路状态寄存器（LSR，端口 +5）
```
Bit 7:   接收 FIFO 错误
Bit 6:   发送器空（THR + 移位寄存器均空）
Bit 5:   发送保持寄存器空（THR 空，可写入新数据）
Bit 4:   Break 中断
Bit 3:   帧错误
Bit 2:   奇偶校验错误
Bit 1:   溢出错误
Bit 0:   数据就绪（接收缓冲区有数据）

轮询发送：等待 bit 5=1（THR 空）后写入数据寄存器
```

### 波特率计算
串口时钟频率：115200 Hz
分频器 = 115200 / 目标波特率

常用波特率与分频器：
- 115200 baud：分频器 = 1（最高速度，推荐）
- 57600 baud：分频器 = 2
- 38400 baud：分频器 = 3
- 9600 baud：分频器 = 12（经典速度）

## 实现步骤
### 1. 定义串口驱动接口（C 头文件）
kernel/include/serial.h：
```c
// serial.h — 串口驱动接口
#ifndef SERIAL_H
#define SERIAL_H

#include <stdint.h>

// COM 端口基址
#define COM1 0x3F8
#define COM2 0x2F8
#define COM3 0x3E8
#define COM4 0x2E8

// 初始化串口（设置波特率、数据位等）
void serial_init(uint16_t port, uint32_t baud);

// 发送单个字符（轮询方式）
void serial_putc(uint16_t port, char c);

// 发送字符串
void serial_puts(uint16_t port, const char* str);

// 接收单个字符（轮询方式，阻塞直到有数据）
char serial_getc(uint16_t port);

// 检查接收缓冲区是否有数据
int serial_received(uint16_t port);

#endif // SERIAL_H
```

### 2. 实现串口驱动核心功能
kernel/drivers/serial.c：
```c
// serial.c — 16550 UART 串口驱动实现
#include "serial.h"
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

// 寄存器偏移
#define SERIAL_DATA         0  // 数据寄存器（THR/RBR）
#define SERIAL_IER          1  // 中断使能寄存器
#define SERIAL_FCR          2  // FIFO 控制寄存器
#define SERIAL_LCR          3  // 线路控制寄存器
#define SERIAL_MCR          4  // 调制解调器控制寄存器
#define SERIAL_LSR          5  // 线路状态寄存器
#define SERIAL_MSR          6  // 调制解调器状态寄存器
#define SERIAL_SCRATCH      7  // 暂存寄存器

// 线路状态寄存器位
#define LSR_DATA_READY      (1 << 0)  // 接收缓冲区有数据
#define LSR_THR_EMPTY       (1 << 5)  // 发送保持寄存器空

// 初始化串口
void serial_init(uint16_t port, uint32_t baud) {
    // 计算分频器
    uint16_t divisor = 115200 / baud;

    // 禁用中断
    outb(port + SERIAL_IER, 0x00);

    // 启用 DLAB（访问分频器）
    outb(port + SERIAL_LCR, 0x80);

    // 设置分频器（波特率）
    outb(port + SERIAL_DATA, divisor & 0xFF);        // 低字节
    outb(port + SERIAL_IER, (divisor >> 8) & 0xFF);  // 高字节

    // 配置线路：8 数据位，1 停止位，无奇偶校验，禁用 DLAB
    outb(port + SERIAL_LCR, 0x03);

    // 启用 FIFO，清空接收/发送缓冲区，触发级别 14 字节
    outb(port + SERIAL_FCR, 0xC7);

    // 启用 RTS/DSR 信号（调制解调器控制）
    outb(port + SERIAL_MCR, 0x0B);

    // 测试串口（写入暂存寄存器并读回）
    outb(port + SERIAL_SCRATCH, 0xAE);
    if (inb(port + SERIAL_SCRATCH) != 0xAE) {
        // 串口不可用（可选：报错或禁用）
        return;
    }
}

// 等待发送缓冲区空
static void serial_wait_transmit(uint16_t port) {
    while ((inb(port + SERIAL_LSR) & LSR_THR_EMPTY) == 0) {
        // 忙等待
    }
}

// 发送单个字符
void serial_putc(uint16_t port, char c) {
    // 处理换行（发送 \r\n）
    if (c == '\n') {
        serial_putc(port, '\r');
    }

    serial_wait_transmit(port);
    outb(port + SERIAL_DATA, c);
}

// 发送字符串
void serial_puts(uint16_t port, const char* str) {
    while (*str) {
        serial_putc(port, *str++);
    }
}

// 检查接收缓冲区是否有数据
int serial_received(uint16_t port) {
    return inb(port + SERIAL_LSR) & LSR_DATA_READY;
}

// 接收单个字符（阻塞）
char serial_getc(uint16_t port) {
    while (!serial_received(port)) {
        // 忙等待
    }
    return inb(port + SERIAL_DATA);
}
```

### 3. 实现日志子系统（支持日志级别与格式化）
kernel/include/log.h：
```c
// log.h — 内核日志子系统接口
#ifndef LOG_H
#define LOG_H

#include <stdarg.h>

// 日志级别
typedef enum {
    LOG_LEVEL_DEBUG = 0,
    LOG_LEVEL_INFO,
    LOG_LEVEL_WARN,
    LOG_LEVEL_ERROR
} log_level_t;

// 初始化日志子系统
void log_init(void);

// 设置日志级别（低于此级别的日志不输出）
void log_set_level(log_level_t level);

// 通用日志函数（内部使用）
void log_write(log_level_t level, const char* file, int line, const char* fmt, ...);

// 日志宏（自动传入文件名与行号）
#define log_debug(fmt, ...) log_write(LOG_LEVEL_DEBUG, __FILE__, __LINE__, fmt, ##__VA_ARGS__)
#define log_info(fmt, ...)  log_write(LOG_LEVEL_INFO,  __FILE__, __LINE__, fmt, ##__VA_ARGS__)
#define log_warn(fmt, ...)  log_write(LOG_LEVEL_WARN,  __FILE__, __LINE__, fmt, ##__VA_ARGS__)
#define log_error(fmt, ...) log_write(LOG_LEVEL_ERROR, __FILE__, __LINE__, fmt, ##__VA_ARGS__)

#endif // LOG_H
```

kernel/lib/log.c：
```c
// log.c — 内核日志子系统实现
#include "log.h"
#include "serial.h"
#include "timer.h"
#include <stdarg.h>
#include <stdint.h>

// 当前日志级别
static log_level_t current_level = LOG_LEVEL_DEBUG;

// 日志级别名称
static const char* level_names[] = {
    "DEBUG", "INFO", "WARN", "ERROR"
};

// 日志级别颜色（ANSI 转义码，可选）
static const char* level_colors[] = {
    "\033[36m",  // DEBUG: 青色
    "\033[32m",  // INFO: 绿色
    "\033[33m",  // WARN: 黄色
    "\033[31m"   // ERROR: 红色
};
static const char* color_reset = "\033[0m";

// 简化的格式化输出（支持 %s, %d, %x, %p）
static void log_vprintf(const char* fmt, va_list args) {
    while (*fmt) {
        if (*fmt == '%') {
            fmt++;
            switch (*fmt) {
                case 's': {
                    const char* s = va_arg(args, const char*);
                    serial_puts(COM1, s ? s : "(null)");
                    break;
                }
                case 'd': {
                    int val = va_arg(args, int);
                    char buf[12];
                    int i = 0, neg = 0;
                    if (val < 0) { neg = 1; val = -val; }
                    do { buf[i++] = '0' + (val % 10); val /= 10; } while (val);
                    if (neg) buf[i++] = '-';
                    while (i--) serial_putc(COM1, buf[i]);
                    break;
                }
                case 'x':
                case 'p': {
                    uint64_t val = va_arg(args, uint64_t);
                    char buf[17];
                    const char* hex = "0123456789abcdef";
                    int i = 0;
                    do { buf[i++] = hex[val % 16]; val /= 16; } while (val);
                    while (i < 8) buf[i++] = '0';  // 补齐 8 位
                    if (*fmt == 'p') serial_puts(COM1, "0x");
                    while (i--) serial_putc(COM1, buf[i]);
                    break;
                }
                case '%':
                    serial_putc(COM1, '%');
                    break;
            }
        } else {
            serial_putc(COM1, *fmt);
        }
        fmt++;
    }
}

// 初始化日志子系统
void log_init(void) {
    serial_init(COM1, 115200);
    log_info("Log system initialized (115200 baud)");
}

// 设置日志级别
void log_set_level(log_level_t level) {
    current_level = level;
}

// 通用日志函数
void log_write(log_level_t level, const char* file, int line, const char* fmt, ...) {
    if (level < current_level) return;

    // 输出时间戳（毫秒）
    serial_putc(COM1, '[');
    char buf[12];
    uint64_t uptime = uptime_ms();
    int i = 0;
    do { buf[i++] = '0' + (uptime % 10); uptime /= 10; } while (uptime);
    while (i--) serial_putc(COM1, buf[i]);
    serial_puts(COM1, "ms] ");

    // 输出日志级别（带颜色）
    serial_puts(COM1, level_colors[level]);
    serial_putc(COM1, '[');
    serial_puts(COM1, level_names[level]);
    serial_puts(COM1, "] ");
    serial_puts(COM1, color_reset);

    // 输出源文件与行号（仅对 WARN/ERROR）
    if (level >= LOG_LEVEL_WARN) {
        serial_putc(COM1, '(');
        serial_puts(COM1, file);
        serial_putc(COM1, ':');
        i = 0;
        do { buf[i++] = '0' + (line % 10); line /= 10; } while (line);
        while (i--) serial_putc(COM1, buf[i]);
        serial_puts(COM1, ") ");
    }

    // 输出日志消息
    va_list args;
    va_start(args, fmt);
    log_vprintf(fmt, args);
    va_end(args);

    serial_putc(COM1, '\n');
}
```

### 4. 更新内核入口（使用日志子系统）
kernel64.c（更新 kmain）：
```c
#include "idt.h"
#include "pic.h"
#include "timer.h"
#include "pmm.h"
#include "vmm.h"
#include "kheap.h"
#include "log.h"

void kmain(void) {
    // 初始化日志系统
    log_init();

    log_info("=== Chapter 3: Device Drivers & Storage ===");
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

    // 测试不同日志级别
    log_debug("This is a debug message (verbose)");
    log_info("System initialization complete");
    log_warn("This is a warning (check configuration)");

    log_info("Serial port driver and logging subsystem online");
    log_info("Ready for Step 14: Keyboard & TTY");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kheap.o \
       serial.o log.o kprintf.o

serial.o: kernel/drivers/serial.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

log.o: kernel/lib/log.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证（QEMU 串口输出）
```bash
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 方式 1：串口输出到标准输出
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy -serial stdio

# 方式 2：串口重定向到文件
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy -serial file:kernel.log
cat kernel.log
```

预期输出（串口）：
```
[0ms] [INFO] Log system initialized (115200 baud)
[1ms] [INFO] === Chapter 3: Device Drivers & Storage ===
[1ms] [INFO] Kernel started in 64-bit mode
[10ms] [INFO] Interrupts enabled
[10ms] [DEBUG] This is a debug message (verbose)
[11ms] [INFO] System initialization complete
[11ms] [WARN] (kernel64.c:25) This is a warning (check configuration)
[12ms] [INFO] Serial port driver and logging subsystem online
[12ms] [INFO] Ready for Step 14: Keyboard & TTY
```

## 常见问题与排查
- 串口无输出：
  - 检查 QEMU 是否使用 `-serial stdio` 或 `-serial file:log.txt`。
  - 确认波特率配置正确（推荐 115200）。
  - 验证端口基址（COM1=0x3F8）。
- 输出乱码：
  - 检查线路配置（8N1：8 数据位，无奇偶校验，1 停止位）。
  - 确认分频器计算正确。
- 日志级别不生效：
  - 检查 `log_set_level` 调用。
  - 确认宏展开正确（`log_debug` 等）。

## 进阶扩展
### 1. 中断驱动 I/O
当前使用轮询方式（busy-wait），可改用中断：
- 注册 IRQ4（COM1）处理器。
- 启用接收/发送中断（IER 寄存器）。
- 使用环形缓冲区（ring buffer）存储接收数据。

### 2. DMA 传输
对于高速数据传输，可配置 DMA 控制器直接读写串口缓冲区，减少 CPU 开销。

### 3. 日志持久化
将日志缓冲到内存，定期写入磁盘文件（需先实现文件系统，Step 16）。

## 第三章承上启下
**承接第二章成果：**
- 利用中断机制（Step 7–8）处理串口接收中断（后续优化）
- 使用动态内存分配（Step 12）管理日志缓冲区
- 依赖定时器（Step 9）生成日志时间戳

**为后续步骤奠基：**
- Step 14 将实现键盘驱动（IRQ1），复用串口的字符设备接口模式
- Step 15 的块设备驱动将采用类似的初始化/读写/中断处理结构
- Step 16 的 VFS 将统一字符设备与块设备的访问接口

完成本步骤后，内核拥有了标准化的日志输出能力，后续所有模块都可使用统一的日志接口进行诊断与调试，极大提升开发效率与系统可维护性。
