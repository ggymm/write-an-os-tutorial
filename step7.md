# 从零实现操作系统：Step 7 — IDT 与异常处理框架

所属章节：第二章「中断与内存基础设施」（Step 7–12）

本步骤在 Step 6 已验证的 64 位 C 内核基础上，建立中断描述符表（IDT）与异常处理框架。我们将注册最小的 IDT、实现异常入口桩（ISR stub）、编写统一异常处理器打印诊断信息，并演示触发除零异常与缺页异常进行验证。这为后续引入硬件中断（PIC/APIC、定时器、键盘等）奠定基础。

## 目标与验收标准
- 定义 64 位 IDT 结构（256 个表项），每个表项 16 字节（Interrupt Gate）。
- 编写汇编 ISR 入口桩（0–31 号 CPU 异常），保存寄存器上下文并调用 C 语言统一处理器。
- 实现 C 语言异常处理器 `exception_handler`，打印异常编号、错误码、RIP、RSP 等寄存器信息到串口或 VGA。
- 使用 `lidt` 加载 IDT，演示触发除零异常（#DE）与缺页异常（#PF）并在屏幕/串口输出诊断信息。
- 暂不处理硬件中断（IRQ）与 PIC 重映射，将在 Step 8 实现。

## 为什么需要 IDT
- 异常是 CPU 硬件事件（除零、缺页、段错误等），必须通过 IDT 注册处理器才能捕获与诊断。
- 硬件中断（键盘、定时器、网卡等）也通过 IDT 分发到对应的中断服务例程（ISR）。
- 建立 IDT 是内核稳定运行与调试的第一步：无 IDT 时任何异常将导致三重错误（Triple Fault）重启。

## 知识要点
### 64 位 IDT 表项（Interrupt Gate）
每个表项 16 字节（128 位），布局如下：
```
Bits   Field
0–15   Offset 0–15     (处理器地址低 16 位)
16–31  Selector         (代码段选择子，通常 0x08)
32–39  IST              (中断栈表索引，0=不使用)
40–47  Type/Attributes  (Interrupt Gate=0x8E: P=1, DPL=0, Type=1110)
48–63  Offset 16–31     (处理器地址中间 16 位)
64–95  Offset 32–63     (处理器地址高 32 位)
96–127 Reserved         (必须为 0)
```

### x86_64 异常向量（0–31）
| 编号 | 名称 | 助记符 | 错误码 |
|------|------|--------|--------|
| 0    | 除零异常 | #DE | 无 |
| 1    | 调试异常 | #DB | 无 |
| 2    | NMI 不可屏蔽中断 | — | 无 |
| 3    | 断点异常 | #BP | 无 |
| 4    | 溢出 | #OF | 无 |
| 5    | 越界 | #BR | 无 |
| 6    | 非法指令 | #UD | 无 |
| 7    | 设备不可用 | #NM | 无 |
| 8    | 双重错误 | #DF | 有 |
| 10   | 无效 TSS | #TS | 有 |
| 11   | 段不存在 | #NP | 有 |
| 12   | 栈段错误 | #SS | 有 |
| 13   | 一般保护异常 | #GP | 有 |
| 14   | 缺页异常 | #PF | 有 |
| 16   | x87 浮点异常 | #MF | 无 |
| 17   | 对齐检查 | #AC | 有 |
| 18   | 机器检查 | #MC | 无 |
| 19   | SIMD 浮点异常 | #XM | 无 |
| 20   | 虚拟化异常 | #VE | 无 |
| 30   | 安全异常 | #SX | 有 |

说明：部分异常（8/10–14/17/30）CPU 会在栈上压入错误码（32 位），其余需手动压入 0 占位以统一栈布局。

## 实现步骤
### 1. 定义 IDT 结构与表项（C 头文件）
kernel/include/idt.h：
```c
// idt.h — 64 位 IDT 结构定义与接口
#ifndef IDT_H
#define IDT_H

#include <stdint.h>

// IDT Gate 类型与属性标志
#define IDT_TYPE_INTERRUPT  0x8E  // P=1, DPL=0, Type=Interrupt Gate (64-bit)
#define IDT_TYPE_TRAP       0x8F  // P=1, DPL=0, Type=Trap Gate (64-bit)

// IDT 表项（16 字节）
typedef struct __attribute__((packed)) {
    uint16_t offset_low;    // 处理器地址 0–15
    uint16_t selector;      // 代码段选择子（通常 0x08）
    uint8_t  ist;           // 中断栈表索引（0=不使用）
    uint8_t  type_attr;     // 类型与属性
    uint16_t offset_mid;    // 处理器地址 16–31
    uint32_t offset_high;   // 处理器地址 32–63
    uint32_t zero;          // 保留（必须为 0）
} idt_entry_t;

// IDTR 寄存器结构（10 字节）
typedef struct __attribute__((packed)) {
    uint16_t limit;         // IDT 大小 - 1（字节）
    uint64_t base;          // IDT 基址
} idtr_t;

// 初始化 IDT（注册 0–31 异常处理器并加载 IDTR）
void idt_init(void);

// 设置 IDT 表项（由初始化代码调用）
void idt_set_gate(uint8_t vector, uint64_t handler, uint16_t selector, uint8_t type_attr);

#endif // IDT_H
```

### 2. 汇编 ISR 入口桩（保存上下文并调用 C 处理器）
kernel/arch/x86_64/isr.asm（nasm -f elf64）：
```nasm
; isr.asm — 异常入口桩与上下文保存/恢复（64 位）

BITS 64

; 导出所有 ISR 入口符号（0–31）
global isr0, isr1, isr2, isr3, isr4, isr5, isr6, isr7
global isr8, isr9, isr10, isr11, isr12, isr13, isr14, isr15
global isr16, isr17, isr18, isr19, isr20, isr21, isr22, isr23
global isr24, isr25, isr26, isr27, isr28, isr29, isr30, isr31

; 导入 C 语言统一异常处理器
extern exception_handler

; 宏：无错误码的异常入口（压入 0 占位）
%macro ISR_NOERR 1
isr%1:
    push qword 0           ; 占位错误码
    push qword %1          ; 异常向量号
    jmp isr_common
%endmacro

; 宏：有错误码的异常入口（CPU 已压入错误码）
%macro ISR_ERR 1
isr%1:
    push qword %1          ; 异常向量号（错误码已由 CPU 压入）
    jmp isr_common
%endmacro

; 定义所有 ISR 入口（0–31）
ISR_NOERR 0   ; #DE 除零
ISR_NOERR 1   ; #DB 调试
ISR_NOERR 2   ; NMI
ISR_NOERR 3   ; #BP 断点
ISR_NOERR 4   ; #OF 溢出
ISR_NOERR 5   ; #BR 越界
ISR_NOERR 6   ; #UD 非法指令
ISR_NOERR 7   ; #NM 设备不可用
ISR_ERR   8   ; #DF 双重错误（有错误码）
ISR_NOERR 9   ; 保留
ISR_ERR   10  ; #TS 无效 TSS
ISR_ERR   11  ; #NP 段不存在
ISR_ERR   12  ; #SS 栈段错误
ISR_ERR   13  ; #GP 一般保护
ISR_ERR   14  ; #PF 缺页异常
ISR_NOERR 15  ; 保留
ISR_NOERR 16  ; #MF x87 浮点
ISR_ERR   17  ; #AC 对齐检查
ISR_NOERR 18  ; #MC 机器检查
ISR_NOERR 19  ; #XM SIMD 浮点
ISR_NOERR 20  ; #VE 虚拟化异常
ISR_NOERR 21
ISR_NOERR 22
ISR_NOERR 23
ISR_NOERR 24
ISR_NOERR 25
ISR_NOERR 26
ISR_NOERR 27
ISR_NOERR 28
ISR_NOERR 29
ISR_ERR   30  ; #SX 安全异常
ISR_NOERR 31

; 通用异常处理桩：保存所有寄存器并调用 C 处理器
isr_common:
    ; 保存所有通用寄存器（顺序与 interrupt_frame_t 结构对齐）
    push r15
    push r14
    push r13
    push r12
    push r11
    push r10
    push r9
    push r8
    push rbp
    push rdi
    push rsi
    push rdx
    push rcx
    push rbx
    push rax

    ; 传递栈指针作为参数（RDI = 第一个参数）
    mov rdi, rsp
    cld                    ; 清除方向标志
    call exception_handler

    ; 恢复所有通用寄存器
    pop rax
    pop rbx
    pop rcx
    pop rdx
    pop rsi
    pop rdi
    pop rbp
    pop r8
    pop r9
    pop r10
    pop r11
    pop r12
    pop r13
    pop r14
    pop r15

    ; 清除错误码与向量号（各占 8 字节）
    add rsp, 16

    ; 返回到被中断代码（CPU 恢复 CS/RIP/RFLAGS/SS/RSP）
    iretq
```

### 3. C 语言中断帧结构与异常处理器
kernel/arch/x86_64/idt.c：
```c
// idt.c — IDT 初始化与异常处理器实现
#include "idt.h"
#include <stdint.h>

// 中断帧结构（与 isr.asm 栈布局对齐）
typedef struct {
    // 通用寄存器（由 isr_common 压入）
    uint64_t rax, rbx, rcx, rdx, rsi, rdi, rbp;
    uint64_t r8, r9, r10, r11, r12, r13, r14, r15;

    // 异常信息（由 ISR 宏压入）
    uint64_t vector;        // 异常向量号
    uint64_t error_code;    // 错误码（无错误码时为 0）

    // CPU 自动压入（中断时）
    uint64_t rip;
    uint64_t cs;
    uint64_t rflags;
    uint64_t rsp;
    uint64_t ss;
} __attribute__((packed)) interrupt_frame_t;

// IDT 表（256 个表项，共 4096 字节）
static idt_entry_t idt[256];
static idtr_t idtr;

// 外部汇编 ISR 入口符号（0–31）
extern void isr0(void);  extern void isr1(void);  extern void isr2(void);  extern void isr3(void);
extern void isr4(void);  extern void isr5(void);  extern void isr6(void);  extern void isr7(void);
extern void isr8(void);  extern void isr9(void);  extern void isr10(void); extern void isr11(void);
extern void isr12(void); extern void isr13(void); extern void isr14(void); extern void isr15(void);
extern void isr16(void); extern void isr17(void); extern void isr18(void); extern void isr19(void);
extern void isr20(void); extern void isr21(void); extern void isr22(void); extern void isr23(void);
extern void isr24(void); extern void isr25(void); extern void isr26(void); extern void isr27(void);
extern void isr28(void); extern void isr29(void); extern void isr30(void); extern void isr31(void);

// 异常名称表（用于调试输出）
static const char* exception_names[32] = {
    "Division Error",           "Debug Exception",      "NMI Interrupt",        "Breakpoint",
    "Overflow",                 "BOUND Range Exceeded", "Invalid Opcode",       "Device Not Available",
    "Double Fault",             "Coprocessor Segment",  "Invalid TSS",          "Segment Not Present",
    "Stack-Segment Fault",      "General Protection",   "Page Fault",           "Reserved",
    "x87 FPU Error",            "Alignment Check",      "Machine Check",        "SIMD Exception",
    "Virtualization Exception", "Reserved", "Reserved", "Reserved",
    "Reserved", "Reserved", "Reserved", "Reserved",
    "Reserved", "Reserved", "Security Exception", "Reserved"
};

// 设置 IDT 表项
void idt_set_gate(uint8_t vector, uint64_t handler, uint16_t selector, uint8_t type_attr) {
    idt[vector].offset_low  = handler & 0xFFFF;
    idt[vector].offset_mid  = (handler >> 16) & 0xFFFF;
    idt[vector].offset_high = (handler >> 32) & 0xFFFFFFFF;
    idt[vector].selector    = selector;
    idt[vector].ist         = 0;  // 不使用 IST（中断栈表）
    idt[vector].type_attr   = type_attr;
    idt[vector].zero        = 0;
}

// 简易串口/VGA 输出（假设已在前面实现，这里使用占位）
extern void kprintf(const char* fmt, ...);

// 统一异常处理器（由 isr_common 调用）
void exception_handler(interrupt_frame_t* frame) {
    // 打印异常信息到串口/屏幕
    kprintf("\n*** EXCEPTION: %s (Vector %d) ***\n",
            exception_names[frame->vector], frame->vector);
    kprintf("Error Code: 0x%016lX\n", frame->error_code);
    kprintf("RIP: 0x%016lX  RSP: 0x%016lX\n", frame->rip, frame->rsp);
    kprintf("CS: 0x%04lX  SS: 0x%04lX  RFLAGS: 0x%016lX\n",
            frame->cs, frame->ss, frame->rflags);
    kprintf("RAX: 0x%016lX  RBX: 0x%016lX\n", frame->rax, frame->rbx);
    kprintf("RCX: 0x%016lX  RDX: 0x%016lX\n", frame->rcx, frame->rdx);
    kprintf("RSI: 0x%016lX  RDI: 0x%016lX\n", frame->rsi, frame->rdi);

    // 特殊处理：缺页异常（读取 CR2 寄存器获取错误地址）
    if (frame->vector == 14) {
        uint64_t cr2;
        __asm__ volatile("mov %%cr2, %0" : "=r"(cr2));
        kprintf("Page Fault Address (CR2): 0x%016lX\n", cr2);

        // 解析错误码
        kprintf("  Caused by: %s, %s, %s mode\n",
            (frame->error_code & 1) ? "page-protection violation" : "non-present page",
            (frame->error_code & 2) ? "write" : "read",
            (frame->error_code & 4) ? "user" : "kernel");
    }

    // 停机（避免三重错误）
    kprintf("\nSystem Halted.\n");
    for (;;) __asm__ volatile("cli; hlt");
}

// 初始化 IDT（注册所有异常处理器并加载 IDTR）
void idt_init(void) {
    // 清空 IDT
    for (int i = 0; i < 256; i++) {
        idt[i].offset_low = 0;
        idt[i].offset_mid = 0;
        idt[i].offset_high = 0;
        idt[i].selector = 0;
        idt[i].ist = 0;
        idt[i].type_attr = 0;
        idt[i].zero = 0;
    }

    // 注册所有 CPU 异常（0–31），使用代码段选择子 0x08
    void (*isrs[32])(void) = {
        isr0, isr1, isr2, isr3, isr4, isr5, isr6, isr7,
        isr8, isr9, isr10, isr11, isr12, isr13, isr14, isr15,
        isr16, isr17, isr18, isr19, isr20, isr21, isr22, isr23,
        isr24, isr25, isr26, isr27, isr28, isr29, isr30, isr31
    };

    for (int i = 0; i < 32; i++) {
        idt_set_gate(i, (uint64_t)isrs[i], 0x08, IDT_TYPE_INTERRUPT);
    }

    // 设置 IDTR
    idtr.limit = sizeof(idt) - 1;
    idtr.base = (uint64_t)&idt;

    // 加载 IDT
    __asm__ volatile("lidt %0" : : "m"(idtr));

    kprintf("[IDT] Initialized with %d exception handlers\n", 32);
}
```

### 4. 简易内核打印函数（kprintf）
为了输出诊断信息，我们需要一个简单的 kprintf 实现。以下是基于 VGA 文本模式的最小实现（后续 Step 13 将引入完整串口驱动）。

kernel/lib/kprintf.c：
```c
// kprintf.c — 最小内核打印（仅支持 %s, %d, %x, %lX）
#include <stdint.h>
#include <stdarg.h>

static volatile uint16_t* const VGA = (uint16_t*)0xB8000;
static int vga_row = 0, vga_col = 0;
static const uint8_t vga_attr = 0x0F;  // 白字黑底

static void vga_putc(char c) {
    if (c == '\n') {
        vga_col = 0;
        vga_row++;
    } else if (c == '\r') {
        vga_col = 0;
    } else {
        VGA[vga_row * 80 + vga_col] = ((uint16_t)vga_attr << 8) | (uint8_t)c;
        vga_col++;
    }

    if (vga_col >= 80) {
        vga_col = 0;
        vga_row++;
    }

    if (vga_row >= 25) {
        // 简单滚屏（将第 1–24 行复制到 0–23 行，清空第 24 行）
        for (int i = 0; i < 24 * 80; i++) VGA[i] = VGA[i + 80];
        for (int i = 24 * 80; i < 25 * 80; i++) VGA[i] = ((uint16_t)vga_attr << 8) | ' ';
        vga_row = 24;
    }
}

static void print_str(const char* s) {
    while (*s) vga_putc(*s++);
}

static void print_uint(uint64_t n, int base, int width) {
    char buf[32];
    const char* digits = "0123456789ABCDEF";
    int i = 0;

    do {
        buf[i++] = digits[n % base];
        n /= base;
    } while (n);

    while (i < width) buf[i++] = '0';
    while (i--) vga_putc(buf[i]);
}

void kprintf(const char* fmt, ...) {
    va_list args;
    va_start(args, fmt);

    while (*fmt) {
        if (*fmt == '%') {
            fmt++;
            int width = 0;
            while (*fmt >= '0' && *fmt <= '9') {
                width = width * 10 + (*fmt - '0');
                fmt++;
            }

            if (*fmt == 'l') {
                fmt++;  // 跳过 'l'（支持 %lX）
            }

            switch (*fmt) {
                case 's': print_str(va_arg(args, const char*)); break;
                case 'd': print_uint(va_arg(args, int), 10, width); break;
                case 'x': print_uint(va_arg(args, unsigned), 16, width); break;
                case 'X': print_uint(va_arg(args, uint64_t), 16, width); break;
                case '%': vga_putc('%'); break;
            }
        } else {
            vga_putc(*fmt);
        }
        fmt++;
    }

    va_end(args);
}
```

### 5. 更新内核入口（调用 idt_init）
kernel64.c（更新 kmain）：
```c
#include "idt.h"

extern void kprintf(const char* fmt, ...);

void kmain(void) {
    kprintf("Kernel started in 64-bit mode\n");

    // 初始化 IDT
    idt_init();

    // 测试：触发除零异常
    kprintf("\nTriggering divide-by-zero exception...\n");
    int x = 42;
    int y = 0;
    int z = x / y;  // 触发 #DE（Vector 0）

    // 不会执行到这里
    kprintf("This line should never be printed.\n");
    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（示例 Makefile 片段）
```makefile
# 假设目录结构：
# kernel/
#   kernel64.c
#   arch/x86_64/
#     start64.asm
#     isr.asm
#     idt.c
#   lib/
#     kprintf.c
#   include/
#     idt.h

OBJS = start64.o kernel64.o isr.o idt.o kprintf.o

kernel64.elf: $(OBJS)
	x86_64-elf-ld -nostdlib -T link64.ld -o $@ $^

start64.o: kernel/arch/x86_64/start64.asm
	nasm -f elf64 $< -o $@

isr.o: kernel/arch/x86_64/isr.asm
	nasm -f elf64 $< -o $@

%.o: kernel/%.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

%.o: kernel/lib/%.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证
```bash
# 构建内核
make kernel64.elf

# 更新镜像（承接 Step 6 的流程）
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 启动 QEMU
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy
```

预期输出：
```
Kernel started in 64-bit mode
[IDT] Initialized with 32 exception handlers

Triggering divide-by-zero exception...

*** EXCEPTION: Division Error (Vector 0) ***
Error Code: 0x0000000000000000
RIP: 0x0000000000100XXX  RSP: 0x000000000009FXXX
CS: 0x0008  SS: 0x0010  RFLAGS: 0x0000000000000246
RAX: 0x000000000000002A  RBX: 0x0000000000000000
...
System Halted.
```

## 可选扩展：测试缺页异常
在 kmain 中添加：
```c
// 触发缺页异常：访问未映射的高地址
kprintf("\nTriggering page fault...\n");
volatile uint64_t* bad_ptr = (uint64_t*)0xDEADBEEF0000;
uint64_t val = *bad_ptr;  // 触发 #PF（Vector 14）
```

预期输出（额外显示 CR2 寄存器与错误码解析）：
```
*** EXCEPTION: Page Fault (Vector 14) ***
Error Code: 0x0000000000000000
...
Page Fault Address (CR2): 0x0000DEADBEEF0000
  Caused by: non-present page, read, kernel mode
System Halted.
```

## 常见问题与排查
- 三重错误（系统重启）：
  - 检查 IDT 表项格式是否正确（特别是 type_attr=0x8E）。
  - 确认 `lidt` 使用了正确的 IDTR 结构（10 字节对齐）。
  - 确认 ISR 入口地址正确（使用 `nm kernel64.elf | grep isr` 验证）。
- 异常处理器不打印信息：
  - 检查 kprintf 实现与 VGA 地址（0xB8000）是否正确。
  - 确认汇编与 C 的栈帧对齐（interrupt_frame_t 顺序必须与 isr.asm 一致）。
- 寄存器值不准确：
  - 检查 isr_common 是否保存/恢复了所有通用寄存器。
  - 确认错误码占位（无错误码时压入 0）。

## 与目录的衔接（Step 8–12）
- Step 8 — 可编程中断控制器（PIC）重映射与中断管理：将 IRQ 0–15 重映射到 IDT 32–47，实现硬件中断分发。
- Step 9 — 定时器（PIT/HPET）与时钟中断：注册 IRQ0 处理器并实现时间片调度基础。
- Step 10 — 内存探测（E820）与物理页帧分配器：解析 BIOS E820 内存地图并实现 buddy/bitmap 分配器。
- Step 11 — 虚拟内存与页表管理：实现页表分配、映射、取消映射与权限管理。
- Step 12 — 内核堆与内存分配器：实现 kmalloc/kfree 与 slab 分配器。

完成本步骤后，你的内核已具备异常捕获与诊断能力，可以在稳定的异常处理框架基础上继续开发硬件中断、内存管理与设备驱动。
