# 从零实现操作系统：Step 14 — 键盘与文本终端（VGA 文本模式 / TTY）

所属章节：第三章「设备与存储」（Step 13–16）

## 本步骤目标与验收标准
在完成串口日志系统后，本步骤将实现用户与操作系统交互的关键设施：键盘输入与交互式文本终端。我们将建立 PS/2 键盘驱动（中断方式），实现扫描码到 ASCII 转换，构建 TTY（TeleTypeWriter）终端子系统，支持光标定位、颜色控制与基本行编辑功能。

具体目标：
- 实现 PS/2 键盘驱动，注册 IRQ1 中断处理器，读取键盘扫描码。
- 建立扫描码到 ASCII 的映射表（支持 Shift、Ctrl、Alt 修饰键状态）。
- 实现键盘事件队列（环形缓冲区），支持异步输入。
- 构建 TTY 终端子系统：管理 VGA 文本缓冲区（80×25 字符），支持光标移动、滚动、颜色属性。
- 实现基本行编辑：退格（Backspace）、换行（Enter）、字符回显。
- 在 QEMU 中验证：按键实时回显到屏幕，支持多行输入与自动滚动。

## 为什么需要键盘与 TTY
- **用户交互基础**：键盘是最基本的输入设备，TTY 提供统一的字符输入输出接口。
- **Shell 前置条件**：交互式 Shell（Step 24）依赖键盘输入与终端输出。
- **调试友好**：支持运行时命令输入，便于测试内核功能（如内存查看、模块加载）。
- **标准化接口**：为后续字符设备与终端多路复用（virtual console）奠定基础。

## 知识要点
### PS/2 键盘架构
PS/2 键盘通过 8042 键盘控制器连接到 CPU，按键事件触发 IRQ1 中断。控制器维护两个缓冲区：输入缓冲区（CPU 写入命令）与输出缓冲区（键盘发送数据）。

端口地址：
- 0x60：数据端口（读取扫描码或写入命令数据）
- 0x64：命令/状态寄存器（读取状态或写入控制命令）

状态寄存器（端口 0x64 读）：
```
Bit 0:   输出缓冲区满（1=有数据可读，0=空）
Bit 1:   输入缓冲区满（1=控制器忙，0=可写入命令）
Bit 2:   系统标志（POST 后设置为 1）
Bit 3:   命令/数据（1=写入的是命令，0=写入的是数据）
Bit 4:   键盘锁定（1=键盘解锁，0=锁定）
Bit 5:   鼠标输出缓冲区满（PS/2 鼠标）
Bit 6:   超时错误
Bit 7:   奇偶校验错误
```

### 扫描码（Scan Code）
键盘发送 Make Code（按下）和 Break Code（释放）两种扫描码。大多数键使用 Scan Code Set 1：
- Make Code：单字节（0x01–0x58）或多字节（扩展键以 0xE0 开头）
- Break Code：Make Code + 0x80（例如 A 键按下 0x1E，释放 0x9E）

常用按键 Make Code：
| 键名 | 扫描码 | 键名 | 扫描码 | 键名 | 扫描码 |
|------|--------|------|--------|------|--------|
| ESC  | 0x01   | 1    | 0x02   | 2    | 0x03   |
| A    | 0x1E   | B    | 0x30   | C    | 0x2E   |
| Enter| 0x1C   | Space| 0x39   | Backspace | 0x0E |
| L-Shift | 0x2A | R-Shift | 0x36 | L-Ctrl | 0x1D |
| L-Alt | 0x38  | Caps Lock | 0x3A | F1 | 0x3B |

扩展键（以 0xE0 开头）：
- 方向键（上下左右）：0xE0 0x48/0x50/0x4B/0x4D
- Home/End/PgUp/PgDn：0xE0 0x47/0x4F/0x49/0x51

### VGA 文本模式缓冲区
VGA 文本模式（80 列 × 25 行）的显存映射到物理地址 0xB8000，每个字符占 2 字节：
```
Byte 0:   ASCII 字符码
Byte 1:   属性字节（颜色）
  Bits 0-3:  前景色（文本颜色）
  Bits 4-6:  背景色
  Bit 7:     闪烁标志
```

颜色值（4 位，0–15）：
```
0=黑  1=蓝  2=绿  3=青  4=红  5=洋红  6=棕  7=浅灰
8=深灰  9=亮蓝  10=亮绿  11=亮青  12=亮红  13=亮洋红  14=黄  15=白
```

示例：白色文本（前景15）+ 蓝色背景（背景1）= 0x1F

### VGA 光标控制
VGA 控制器通过索引/数据端口对（0x3D4/0x3D5）控制硬件光标位置：
```c
void set_cursor(uint16_t pos) {
    outb(0x3D4, 0x0F);           // 光标位置低 8 位寄存器
    outb(0x3D5, pos & 0xFF);
    outb(0x3D4, 0x0E);           // 光标位置高 8 位寄存器
    outb(0x3D5, (pos >> 8) & 0xFF);
}
```
位置计算：`pos = row * 80 + col`（0-based）

## 实现步骤
### 1. 定义键盘驱动接口（C 头文件）
kernel/include/keyboard.h：
```c
// keyboard.h — PS/2 键盘驱动接口
#ifndef KEYBOARD_H
#define KEYBOARD_H

#include <stdint.h>
#include <stdbool.h>

// 特殊键码（非 ASCII）
#define KEY_ESCAPE       0x01
#define KEY_BACKSPACE    0x08
#define KEY_TAB          0x09
#define KEY_ENTER        0x0A
#define KEY_LEFT_CTRL    0x1D
#define KEY_LEFT_SHIFT   0x2A
#define KEY_RIGHT_SHIFT  0x36
#define KEY_LEFT_ALT     0x38
#define KEY_CAPS_LOCK    0x3A
#define KEY_F1           0x3B
#define KEY_F12          0x58
#define KEY_UP           0xE0
#define KEY_DOWN         0xE1
#define KEY_LEFT         0xE2
#define KEY_RIGHT        0xE3

// 键盘事件结构
typedef struct {
    uint8_t scancode;    // 原始扫描码
    char ascii;          // 转换后 ASCII（0 表示无对应字符）
    bool pressed;        // true=按下，false=释放
    bool shift;          // Shift 状态
    bool ctrl;           // Ctrl 状态
    bool alt;            // Alt 状态
} key_event_t;

// 初始化键盘驱动
void keyboard_init(void);

// 检查键盘缓冲区是否有数据
bool keyboard_has_data(void);

// 读取一个键盘事件（阻塞）
key_event_t keyboard_read(void);

// 读取一个 ASCII 字符（阻塞，忽略非 ASCII 键）
char keyboard_getchar(void);

#endif // KEYBOARD_H
```

### 2. 实现键盘驱动核心功能
kernel/drivers/keyboard.c：
```c
// keyboard.c — PS/2 键盘驱动实现
#include "keyboard.h"
#include "irq.h"
#include "log.h"
#include <stdint.h>
#include <stdbool.h>

// 端口 I/O
static inline void outb(uint16_t port, uint8_t val) {
    __asm__ volatile("outb %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint8_t inb(uint16_t port) {
    uint8_t ret;
    __asm__ volatile("inb %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

// 8042 控制器端口
#define KBD_DATA_PORT    0x60
#define KBD_STATUS_PORT  0x64
#define KBD_CMD_PORT     0x64

// 扫描码到 ASCII 映射表（US 键盘布局）
static const char scancode_to_ascii[] = {
    0,    0x1B, '1',  '2',  '3',  '4',  '5',  '6',   // 0x00-0x07
    '7',  '8',  '9',  '0',  '-',  '=',  '\b', '\t',  // 0x08-0x0F
    'q',  'w',  'e',  'r',  't',  'y',  'u',  'i',   // 0x10-0x17
    'o',  'p',  '[',  ']',  '\n', 0,    'a',  's',   // 0x18-0x1F
    'd',  'f',  'g',  'h',  'j',  'k',  'l',  ';',   // 0x20-0x27
    '\'', '`',  0,    '\\', 'z',  'x',  'c',  'v',   // 0x28-0x2F
    'b',  'n',  'm',  ',',  '.',  '/',  0,    '*',   // 0x30-0x37
    0,    ' ',  0,    0,    0,    0,    0,    0,     // 0x38-0x3F (F1-F6)
    0,    0,    0,    0,    0,    0,    0,    '7',   // 0x40-0x47 (F7-F10, NumPad)
    '8',  '9',  '-',  '4',  '5',  '6',  '+',  '1',   // 0x48-0x4F
    '2',  '3',  '0',  '.',  0,    0,    0,    0,     // 0x50-0x57 (F11, F12)
};

// Shift 键映射（大写字母与符号）
static const char scancode_to_ascii_shift[] = {
    0,    0x1B, '!',  '@',  '#',  '$',  '%',  '^',   // 0x00-0x07
    '&',  '*',  '(',  ')',  '_',  '+',  '\b', '\t',  // 0x08-0x0F
    'Q',  'W',  'E',  'R',  'T',  'Y',  'U',  'I',   // 0x10-0x17
    'O',  'P',  '{',  '}',  '\n', 0,    'A',  'S',   // 0x18-0x1F
    'D',  'F',  'G',  'H',  'J',  'K',  'L',  ':',   // 0x20-0x27
    '"',  '~',  0,    '|',  'Z',  'X',  'C',  'V',   // 0x28-0x2F
    'B',  'N',  'M',  '<',  '>',  '?',  0,    '*',   // 0x30-0x37
    0,    ' ',  0,    0,    0,    0,    0,    0,     // 0x38-0x3F
};

// 修饰键状态
static bool shift_pressed = false;
static bool ctrl_pressed = false;
static bool alt_pressed = false;
static bool caps_lock = false;

// 键盘事件环形缓冲区
#define KBD_BUFFER_SIZE 128
static key_event_t kbd_buffer[KBD_BUFFER_SIZE];
static volatile uint32_t kbd_read_pos = 0;
static volatile uint32_t kbd_write_pos = 0;

// 环形缓冲区操作
static inline uint32_t next_pos(uint32_t pos) {
    return (pos + 1) % KBD_BUFFER_SIZE;
}

static bool buffer_full(void) {
    return next_pos(kbd_write_pos) == kbd_read_pos;
}

static bool buffer_empty(void) {
    return kbd_write_pos == kbd_read_pos;
}

static void buffer_push(key_event_t event) {
    if (!buffer_full()) {
        kbd_buffer[kbd_write_pos] = event;
        kbd_write_pos = next_pos(kbd_write_pos);
    }
}

static key_event_t buffer_pop(void) {
    key_event_t event = {0};
    if (!buffer_empty()) {
        event = kbd_buffer[kbd_read_pos];
        kbd_read_pos = next_pos(kbd_read_pos);
    }
    return event;
}

// 扫描码转 ASCII
static char scancode_to_char(uint8_t scancode) {
    if (scancode >= sizeof(scancode_to_ascii)) return 0;

    bool use_shift = shift_pressed ^ caps_lock;  // 异或：Shift 或 CapsLock 单独按下
    char c = use_shift ? scancode_to_ascii_shift[scancode] : scancode_to_ascii[scancode];

    // CapsLock 只影响字母
    if (caps_lock && c >= 'a' && c <= 'z') {
        c = c - 'a' + 'A';
    }

    return c;
}

// IRQ1 中断处理器
static void keyboard_handler(void) {
    uint8_t scancode = inb(KBD_DATA_PORT);

    // 扩展键码（0xE0）暂不处理
    if (scancode == 0xE0) return;

    // 判断按下/释放
    bool pressed = !(scancode & 0x80);
    uint8_t key = scancode & 0x7F;  // 移除释放标志

    // 更新修饰键状态
    if (key == KEY_LEFT_SHIFT || key == KEY_RIGHT_SHIFT) {
        shift_pressed = pressed;
    } else if (key == KEY_LEFT_CTRL) {
        ctrl_pressed = pressed;
    } else if (key == KEY_LEFT_ALT) {
        alt_pressed = pressed;
    } else if (key == KEY_CAPS_LOCK && pressed) {
        caps_lock = !caps_lock;  // 切换状态
    }

    // 只处理按下事件（忽略释放）
    if (!pressed) return;

    // 转换为 ASCII
    char ascii = scancode_to_char(key);

    // 构建键盘事件
    key_event_t event = {
        .scancode = key,
        .ascii = ascii,
        .pressed = pressed,
        .shift = shift_pressed,
        .ctrl = ctrl_pressed,
        .alt = alt_pressed
    };

    buffer_push(event);
}

// 初始化键盘驱动
void keyboard_init(void) {
    // 注册 IRQ1 处理器
    irq_register_handler(1, keyboard_handler);
    log_info("PS/2 keyboard driver initialized (IRQ1)");
}

// 检查键盘缓冲区是否有数据
bool keyboard_has_data(void) {
    return !buffer_empty();
}

// 读取一个键盘事件（阻塞）
key_event_t keyboard_read(void) {
    while (buffer_empty()) {
        __asm__ volatile("hlt");  // 等待中断
    }
    return buffer_pop();
}

// 读取一个 ASCII 字符（阻塞，忽略非 ASCII 键）
char keyboard_getchar(void) {
    while (true) {
        key_event_t event = keyboard_read();
        if (event.ascii != 0) {
            return event.ascii;
        }
    }
}
```

### 3. 实现 TTY 终端子系统
kernel/include/tty.h：
```c
// tty.h — 文本终端（TTY）接口
#ifndef TTY_H
#define TTY_H

#include <stdint.h>

// VGA 颜色常量
typedef enum {
    VGA_COLOR_BLACK = 0,
    VGA_COLOR_BLUE,
    VGA_COLOR_GREEN,
    VGA_COLOR_CYAN,
    VGA_COLOR_RED,
    VGA_COLOR_MAGENTA,
    VGA_COLOR_BROWN,
    VGA_COLOR_LIGHT_GREY,
    VGA_COLOR_DARK_GREY,
    VGA_COLOR_LIGHT_BLUE,
    VGA_COLOR_LIGHT_GREEN,
    VGA_COLOR_LIGHT_CYAN,
    VGA_COLOR_LIGHT_RED,
    VGA_COLOR_LIGHT_MAGENTA,
    VGA_COLOR_YELLOW,
    VGA_COLOR_WHITE
} vga_color_t;

// 初始化 TTY
void tty_init(void);

// 清空屏幕
void tty_clear(void);

// 设置颜色（前景色与背景色）
void tty_set_color(vga_color_t fg, vga_color_t bg);

// 输出单个字符
void tty_putchar(char c);

// 输出字符串
void tty_puts(const char* str);

// 格式化输出（简化版 printf）
void tty_printf(const char* fmt, ...);

// 设置光标位置（0-based）
void tty_set_cursor(uint16_t row, uint16_t col);

// 启用/禁用光标
void tty_enable_cursor(uint8_t start, uint8_t end);
void tty_disable_cursor(void);

#endif // TTY_H
```

kernel/drivers/tty.c：
```c
// tty.c — 文本终端（TTY）实现
#include "tty.h"
#include <stdint.h>
#include <stdarg.h>

// 端口 I/O
static inline void outb(uint16_t port, uint8_t val) {
    __asm__ volatile("outb %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint8_t inb(uint16_t port) {
    uint8_t ret;
    __asm__ volatile("inb %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

// VGA 文本模式常量
#define VGA_WIDTH  80
#define VGA_HEIGHT 25
#define VGA_MEMORY 0xB8000

// VGA 控制寄存器
#define VGA_CTRL_REG  0x3D4
#define VGA_DATA_REG  0x3D5

// 终端状态
static uint16_t* vga_buffer = (uint16_t*)VGA_MEMORY;
static uint16_t terminal_row = 0;
static uint16_t terminal_col = 0;
static uint8_t terminal_color = 0x0F;  // 白色文本 + 黑色背景

// 组合颜色
static inline uint8_t vga_entry_color(vga_color_t fg, vga_color_t bg) {
    return fg | (bg << 4);
}

// 组合字符与颜色
static inline uint16_t vga_entry(unsigned char c, uint8_t color) {
    return (uint16_t)c | ((uint16_t)color << 8);
}

// 更新硬件光标
static void update_cursor(void) {
    uint16_t pos = terminal_row * VGA_WIDTH + terminal_col;
    outb(VGA_CTRL_REG, 0x0F);
    outb(VGA_DATA_REG, (uint8_t)(pos & 0xFF));
    outb(VGA_CTRL_REG, 0x0E);
    outb(VGA_DATA_REG, (uint8_t)((pos >> 8) & 0xFF));
}

// 滚动屏幕
static void scroll(void) {
    // 向上移动一行
    for (uint16_t row = 0; row < VGA_HEIGHT - 1; row++) {
        for (uint16_t col = 0; col < VGA_WIDTH; col++) {
            vga_buffer[row * VGA_WIDTH + col] = vga_buffer[(row + 1) * VGA_WIDTH + col];
        }
    }

    // 清空最后一行
    for (uint16_t col = 0; col < VGA_WIDTH; col++) {
        vga_buffer[(VGA_HEIGHT - 1) * VGA_WIDTH + col] = vga_entry(' ', terminal_color);
    }

    terminal_row = VGA_HEIGHT - 1;
}

// 初始化 TTY
void tty_init(void) {
    terminal_row = 0;
    terminal_col = 0;
    terminal_color = vga_entry_color(VGA_COLOR_WHITE, VGA_COLOR_BLACK);

    tty_clear();
    tty_enable_cursor(0, 15);  // 全字符高度光标
}

// 清空屏幕
void tty_clear(void) {
    for (uint16_t row = 0; row < VGA_HEIGHT; row++) {
        for (uint16_t col = 0; col < VGA_WIDTH; col++) {
            vga_buffer[row * VGA_WIDTH + col] = vga_entry(' ', terminal_color);
        }
    }
    terminal_row = 0;
    terminal_col = 0;
    update_cursor();
}

// 设置颜色
void tty_set_color(vga_color_t fg, vga_color_t bg) {
    terminal_color = vga_entry_color(fg, bg);
}

// 输出单个字符
void tty_putchar(char c) {
    if (c == '\n') {
        // 换行
        terminal_col = 0;
        if (++terminal_row >= VGA_HEIGHT) {
            scroll();
        }
    } else if (c == '\r') {
        // 回车
        terminal_col = 0;
    } else if (c == '\b') {
        // 退格
        if (terminal_col > 0) {
            terminal_col--;
            vga_buffer[terminal_row * VGA_WIDTH + terminal_col] = vga_entry(' ', terminal_color);
        } else if (terminal_row > 0) {
            terminal_row--;
            terminal_col = VGA_WIDTH - 1;
        }
    } else if (c == '\t') {
        // 制表符（4 空格）
        terminal_col = (terminal_col + 4) & ~3;
        if (terminal_col >= VGA_WIDTH) {
            terminal_col = 0;
            if (++terminal_row >= VGA_HEIGHT) scroll();
        }
    } else {
        // 普通字符
        vga_buffer[terminal_row * VGA_WIDTH + terminal_col] = vga_entry(c, terminal_color);
        if (++terminal_col >= VGA_WIDTH) {
            terminal_col = 0;
            if (++terminal_row >= VGA_HEIGHT) scroll();
        }
    }
    update_cursor();
}

// 输出字符串
void tty_puts(const char* str) {
    while (*str) {
        tty_putchar(*str++);
    }
}

// 简化的格式化输出
void tty_printf(const char* fmt, ...) {
    va_list args;
    va_start(args, fmt);

    while (*fmt) {
        if (*fmt == '%') {
            fmt++;
            switch (*fmt) {
                case 's': {
                    const char* s = va_arg(args, const char*);
                    tty_puts(s ? s : "(null)");
                    break;
                }
                case 'd': {
                    int val = va_arg(args, int);
                    char buf[12];
                    int i = 0, neg = 0;
                    if (val < 0) { neg = 1; val = -val; }
                    do { buf[i++] = '0' + (val % 10); val /= 10; } while (val);
                    if (neg) buf[i++] = '-';
                    while (i--) tty_putchar(buf[i]);
                    break;
                }
                case 'x': {
                    uint32_t val = va_arg(args, uint32_t);
                    char buf[9];
                    const char* hex = "0123456789abcdef";
                    int i = 0;
                    do { buf[i++] = hex[val % 16]; val /= 16; } while (val);
                    tty_puts("0x");
                    while (i--) tty_putchar(buf[i]);
                    break;
                }
                case 'c':
                    tty_putchar((char)va_arg(args, int));
                    break;
                case '%':
                    tty_putchar('%');
                    break;
            }
        } else {
            tty_putchar(*fmt);
        }
        fmt++;
    }

    va_end(args);
}

// 设置光标位置
void tty_set_cursor(uint16_t row, uint16_t col) {
    if (row >= VGA_HEIGHT) row = VGA_HEIGHT - 1;
    if (col >= VGA_WIDTH) col = VGA_WIDTH - 1;
    terminal_row = row;
    terminal_col = col;
    update_cursor();
}

// 启用光标（start/end 为扫描线位置，0-15）
void tty_enable_cursor(uint8_t start, uint8_t end) {
    outb(VGA_CTRL_REG, 0x0A);
    outb(VGA_DATA_REG, (inb(VGA_DATA_REG) & 0xC0) | start);
    outb(VGA_CTRL_REG, 0x0B);
    outb(VGA_DATA_REG, (inb(VGA_DATA_REG) & 0xE0) | end);
}

// 禁用光标
void tty_disable_cursor(void) {
    outb(VGA_CTRL_REG, 0x0A);
    outb(VGA_DATA_REG, 0x20);
}
```

### 4. 更新内核入口（整合键盘与 TTY）
kernel64.c（更新 kmain）：
```c
#include "idt.h"
#include "pic.h"
#include "timer.h"
#include "pmm.h"
#include "vmm.h"
#include "kheap.h"
#include "log.h"
#include "keyboard.h"
#include "tty.h"

void kmain(void) {
    // 初始化 TTY（先于日志系统，便于早期显示）
    tty_init();
    tty_set_color(VGA_COLOR_LIGHT_GREEN, VGA_COLOR_BLACK);
    tty_puts("=== Step 14: Keyboard & TTY ===\n\n");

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

    // 初始化键盘驱动
    keyboard_init();

    // TTY 交互式测试
    tty_set_color(VGA_COLOR_WHITE, VGA_COLOR_BLACK);
    tty_puts("Keyboard driver online. Type something (Ctrl+C to exit):\n");
    tty_set_color(VGA_COLOR_YELLOW, VGA_COLOR_BLACK);
    tty_puts("> ");

    // 简易交互循环
    while (true) {
        char c = keyboard_getchar();

        // Ctrl+C 退出
        if (c == 3) {  // ASCII 3 = Ctrl+C
            tty_set_color(VGA_COLOR_WHITE, VGA_COLOR_BLACK);
            tty_puts("\nExiting interactive mode...\n");
            break;
        }

        // 回显字符
        tty_putchar(c);

        // Enter 键：换行并显示新提示符
        if (c == '\n') {
            tty_set_color(VGA_COLOR_YELLOW, VGA_COLOR_BLACK);
            tty_puts("> ");
        }
    }

    log_info("Keyboard & TTY test complete");
    log_info("Ready for Step 15: Block Device Driver (ATA/AHCI)");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kheap.o \
       serial.o log.o keyboard.o tty.o

keyboard.o: kernel/drivers/keyboard.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

tty.o: kernel/drivers/tty.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证（QEMU）
```bash
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 启动 QEMU（串口输出到标准输出）
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy -serial stdio

# 或使用 VGA 窗口（无串口）
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy
```

预期行为：
1. 屏幕显示绿色标题："=== Step 14: Keyboard & TTY ==="
2. 白色提示信息："Keyboard driver online. Type something..."
3. 黄色输入提示符："> "
4. 键盘输入实时回显到屏幕（支持字母、数字、符号）
5. 按 Enter 换行并显示新提示符
6. 按 Backspace 删除前一个字符
7. 按 Ctrl+C 退出交互模式
8. 串口输出日志（如果启用 `-serial stdio`）

串口日志示例：
```
[0ms] [INFO] Log system initialized (115200 baud)
[1ms] [INFO] Kernel started in 64-bit mode
[15ms] [INFO] Interrupts enabled
[16ms] [INFO] PS/2 keyboard driver initialized (IRQ1)
[500ms] [INFO] Keyboard & TTY test complete
[500ms] [INFO] Ready for Step 15: Block Device Driver (ATA/AHCI)
```

## 常见问题与排查
- 键盘无响应：
  - 检查 IRQ1 是否已注册（`irq_register_handler(1, keyboard_handler)`）。
  - 确认中断已启用（`sti` 指令）。
  - 验证 PIC 是否正确初始化（Step 8）。
- 字符回显错误：
  - 检查扫描码到 ASCII 映射表是否正确。
  - 确认 Shift/CapsLock 状态逻辑（异或操作）。
- 光标不显示：
  - 调用 `tty_enable_cursor(0, 15)` 启用光标。
  - 检查光标更新函数 `update_cursor()` 是否在每次输出后调用。
- 屏幕滚动异常：
  - 验证 `scroll()` 函数内存拷贝逻辑（向上移动一行）。
  - 确保最后一行清空（填充空格）。
- Backspace 删除不正确：
  - 处理行首退格（跳转到上一行末尾）。
  - 确保清空字符位置（写入空格）。

## 进阶扩展
### 1. 完整键盘映射
当前仅支持基本 ASCII 键，可扩展：
- 扩展键（方向键、Home/End/PgUp/PgDn）：处理 0xE0 前缀。
- 功能键（F1–F12）：映射到特殊操作（如 F1=帮助）。
- 数字键盘：处理 Num Lock 状态。

### 2. 行编辑功能
实现类似 readline 的行编辑：
- 左右方向键：移动光标位置。
- 删除键（Delete）：删除光标处字符。
- Home/End：跳转到行首/行尾。
- 命令历史：上下方向键浏览历史输入。

### 3. 多虚拟终端（Virtual Console）
支持 Alt+F1/F2/F3 切换多个虚拟终端（类似 Linux TTY1-TTY7）：
- 为每个虚拟终端分配独立缓冲区。
- 切换时保存/恢复 VGA 缓冲区内容。
- 每个终端独立维护光标位置与颜色。

### 4. ANSI 转义序列支持
解析 ANSI 转义码实现高级格式：
- `\033[31m`：设置前景色为红色。
- `\033[2J`：清空屏幕。
- `\033[H`：光标归位。

## 本章承上启下
**承接前步骤成果：**
- 利用 IRQ1 中断机制（Step 8）捕获键盘事件
- 使用动态内存分配（Step 12）管理键盘缓冲区
- 结合串口日志（Step 13）输出调试信息

**为后续步骤奠基：**
- Step 15 的块设备驱动将采用类似的中断驱动 I/O 模式
- Step 24 的 Shell 将直接使用键盘输入与 TTY 输出
- 用户程序（Step 22–23）通过系统调用访问 TTY（标准输入/输出）

完成本步骤后，操作系统具备了完整的用户交互能力：键盘输入与屏幕输出。这是构建交互式系统（Shell、编辑器、调试器）的基础，也是操作系统从"批处理"向"交互式"演进的关键里程碑。下一步将实现块设备驱动，为文件系统与持久化存储做准备。
