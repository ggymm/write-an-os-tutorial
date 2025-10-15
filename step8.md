# 从零实现操作系统：Step 8 — 可编程中断控制器（PIC）重映射与中断管理

所属章节：第二章「中断与内存基础设施」（Step 7–12）

本步骤在 Step 7 已建立的 IDT 与异常处理框架基础上，配置 8259 可编程中断控制器（PIC）并重映射硬件中断（IRQ）。我们将把 IRQ 0–15 从默认向量（与 CPU 异常冲突）重映射到 IDT 32–47，实现 IRQ 的注册、屏蔽、响应与 EOI（End of Interrupt）机制，并编写 IRQ 处理框架与测试用例。这为后续引入定时器、键盘等设备驱动奠定基础。

## 目标与验收标准
- 理解 8259 PIC 的主从级联架构与工作原理（Master PIC 管理 IRQ 0–7，Slave PIC 管理 IRQ 8–15）。
- 重映射 PIC：将 IRQ 0–7 映射到 IDT 32–39，IRQ 8–15 映射到 IDT 40–47，避免与 CPU 异常（0–31）冲突。
- 实现 PIC 初始化、IRQ 屏蔽/取消屏蔽、EOI 发送等基础操作。
- 编写汇编 IRQ 入口桩（32–47）与 C 语言 IRQ 分发器，支持动态注册 IRQ 处理函数。
- 在 IDT 中注册 IRQ 处理器并启用中断（`sti`），验证 PIC 配置正确（Step 9 将通过定时器 IRQ0 完整验证）。

## 为什么需要重映射 PIC
- BIOS 默认配置：Master PIC（IRQ 0–7）映射到 INT 0x08–0x0F，Slave PIC（IRQ 8–15）映射到 INT 0x70–0x77。
- 冲突问题：INT 0x08–0x0F 与 CPU 异常（8=双重错误、13=一般保护异常、14=缺页异常等）重叠，导致硬件中断触发时无法区分是 CPU 异常还是 IRQ。
- 解决方案：在进入保护模式/长模式后，必须重新初始化 PIC，将 IRQ 映射到未使用的 IDT 向量（通常 32–47）。

## 知识要点
### 8259 PIC 架构（主从级联）
- Master PIC（主片）：
  - 端口：命令寄存器 0x20，数据寄存器 0x21
  - 管理 IRQ 0–7（IRQ2 连接到 Slave PIC）
- Slave PIC（从片）：
  - 端口：命令寄存器 0xA0，数据寄存器 0xA1
  - 管理 IRQ 8–15，通过 Master 的 IRQ2 级联

### IRQ 编号与常见设备
| IRQ | 设备 | IDT 向量（重映射后） |
|-----|------|---------------------|
| 0   | 系统定时器（PIT） | 32 |
| 1   | 键盘（PS/2） | 33 |
| 2   | 级联到 Slave PIC | 34（不使用） |
| 3   | COM2 串口 | 35 |
| 4   | COM1 串口 | 36 |
| 5   | LPT2（并口） | 37 |
| 6   | 软盘控制器 | 38 |
| 7   | LPT1（并口） | 39 |
| 8   | 实时时钟（RTC） | 40 |
| 9   | 空闲/ACPI | 41 |
| 10  | 空闲 | 42 |
| 11  | 空闲 | 43 |
| 12  | PS/2 鼠标 | 44 |
| 13  | FPU 协处理器 | 45 |
| 14  | 主 IDE | 46 |
| 15  | 副 IDE | 47 |

### PIC 初始化命令字（ICW）
PIC 初始化需按顺序发送 4 个 ICW：
- ICW1（命令寄存器）：启动初始化序列，配置级联模式与触发方式。
- ICW2（数据寄存器）：设置中断向量偏移（重映射的起始 IDT 向量）。
- ICW3（数据寄存器）：配置主从级联关系（Master 指定从片连接引脚，Slave 指定自己的级联 ID）。
- ICW4（数据寄存器）：配置操作模式（8086 模式、自动 EOI 等）。

### EOI（End of Interrupt）
- 硬件中断处理完成后，必须向 PIC 发送 EOI 命令（0x20），通知 PIC 可以响应下一个同级或更低优先级的中断。
- Slave PIC 的中断需向两个 PIC 都发送 EOI（先 Slave 后 Master）。

## 实现步骤
### 1. 定义 PIC 常量与接口（C 头文件）
kernel/include/pic.h：
```c
// pic.h — 8259 PIC 重映射与中断管理接口
#ifndef PIC_H
#define PIC_H

#include <stdint.h>

// PIC 端口定义
#define PIC1_CMD    0x20  // Master PIC 命令寄存器
#define PIC1_DATA   0x21  // Master PIC 数据寄存器
#define PIC2_CMD    0xA0  // Slave PIC 命令寄存器
#define PIC2_DATA   0xA1  // Slave PIC 数据寄存器

// ICW1 标志
#define ICW1_ICW4       0x01  // 需要 ICW4
#define ICW1_SINGLE     0x02  // 单片模式（非级联）
#define ICW1_INTERVAL4  0x04  // 调用地址间隔 4（MCS-80/85 模式）
#define ICW1_LEVEL      0x08  // 电平触发（默认边沿触发）
#define ICW1_INIT       0x10  // 初始化命令

// ICW4 标志
#define ICW4_8086       0x01  // 8086/88 模式
#define ICW4_AUTO       0x02  // 自动 EOI
#define ICW4_BUF_SLAVE  0x08  // 缓冲模式/从片
#define ICW4_BUF_MASTER 0x0C  // 缓冲模式/主片
#define ICW4_SFNM       0x10  // 特殊全嵌套模式

// PIC EOI 命令
#define PIC_EOI         0x20

// IRQ 到 IDT 向量的映射偏移
#define PIC1_OFFSET     32    // Master PIC 重映射到 IDT 32–39
#define PIC2_OFFSET     40    // Slave PIC 重映射到 IDT 40–47

// IRQ 处理函数类型
typedef void (*irq_handler_t)(void);

// 初始化 PIC（重映射 IRQ 到 IDT 32–47）
void pic_init(void);

// 发送 EOI 到指定 IRQ
void pic_send_eoi(uint8_t irq);

// 屏蔽/取消屏蔽指定 IRQ
void pic_mask_irq(uint8_t irq);
void pic_unmask_irq(uint8_t irq);

// 注册/注销 IRQ 处理函数
void irq_register_handler(uint8_t irq, irq_handler_t handler);
void irq_unregister_handler(uint8_t irq);

// 禁用 PIC（用于后续切换到 APIC）
void pic_disable(void);

#endif // PIC_H
```

### 2. PIC 初始化与管理实现（C 代码）
kernel/arch/x86_64/pic.c：
```c
// pic.c — 8259 PIC 重映射、IRQ 管理与 EOI 实现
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

// I/O 延迟（等待 PIC 响应，使用端口 0x80 作为无操作延迟）
static inline void io_wait(void) {
    outb(0x80, 0);
}

// IRQ 处理函数表（16 个 IRQ）
static irq_handler_t irq_handlers[16] = {0};

extern void kprintf(const char* fmt, ...);

// 初始化 PIC（重映射 IRQ 0–7 到 32–39，IRQ 8–15 到 40–47）
void pic_init(void) {
    // 保存当前屏蔽字（mask）
    uint8_t mask1 = inb(PIC1_DATA);
    uint8_t mask2 = inb(PIC2_DATA);

    // ICW1：启动初始化序列（级联模式 + 需要 ICW4）
    outb(PIC1_CMD, ICW1_INIT | ICW1_ICW4);
    io_wait();
    outb(PIC2_CMD, ICW1_INIT | ICW1_ICW4);
    io_wait();

    // ICW2：设置中断向量偏移
    outb(PIC1_DATA, PIC1_OFFSET);  // Master: IRQ 0–7 映射到 IDT 32–39
    io_wait();
    outb(PIC2_DATA, PIC2_OFFSET);  // Slave: IRQ 8–15 映射到 IDT 40–47
    io_wait();

    // ICW3：配置级联
    outb(PIC1_DATA, 0x04);  // Master: 告知 IRQ2 连接 Slave（bit 2 = 1）
    io_wait();
    outb(PIC2_DATA, 0x02);  // Slave: 告知自己的级联 ID 为 2
    io_wait();

    // ICW4：设置 8086 模式（非自动 EOI）
    outb(PIC1_DATA, ICW4_8086);
    io_wait();
    outb(PIC2_DATA, ICW4_8086);
    io_wait();

    // 恢复屏蔽字（默认屏蔽所有 IRQ，后续按需开启）
    outb(PIC1_DATA, mask1);
    outb(PIC2_DATA, mask2);

    kprintf("[PIC] Initialized: IRQ 0-7 -> IDT 32-39, IRQ 8-15 -> IDT 40-47\n");
}

// 发送 EOI 到指定 IRQ
void pic_send_eoi(uint8_t irq) {
    if (irq >= 8) {
        // Slave PIC 的中断：需向两个 PIC 发送 EOI
        outb(PIC2_CMD, PIC_EOI);
    }
    // 总是向 Master PIC 发送 EOI
    outb(PIC1_CMD, PIC_EOI);
}

// 屏蔽指定 IRQ（禁用该 IRQ）
void pic_mask_irq(uint8_t irq) {
    uint16_t port;
    uint8_t value;

    if (irq < 8) {
        port = PIC1_DATA;
    } else {
        port = PIC2_DATA;
        irq -= 8;
    }

    value = inb(port) | (1 << irq);
    outb(port, value);
}

// 取消屏蔽指定 IRQ（启用该 IRQ）
void pic_unmask_irq(uint8_t irq) {
    uint16_t port;
    uint8_t value;

    if (irq < 8) {
        port = PIC1_DATA;
    } else {
        port = PIC2_DATA;
        irq -= 8;
    }

    value = inb(port) & ~(1 << irq);
    outb(port, value);
}

// 禁用 PIC（屏蔽所有 IRQ，用于切换到 APIC）
void pic_disable(void) {
    outb(PIC1_DATA, 0xFF);
    outb(PIC2_DATA, 0xFF);
    kprintf("[PIC] Disabled (all IRQs masked)\n");
}

// 注册 IRQ 处理函数
void irq_register_handler(uint8_t irq, irq_handler_t handler) {
    if (irq >= 16) return;
    irq_handlers[irq] = handler;
    pic_unmask_irq(irq);  // 自动取消屏蔽该 IRQ
}

// 注销 IRQ 处理函数
void irq_unregister_handler(uint8_t irq) {
    if (irq >= 16) return;
    pic_mask_irq(irq);    // 屏蔽该 IRQ
    irq_handlers[irq] = 0;
}

// C 语言 IRQ 分发器（由汇编 IRQ 桩调用）
void irq_dispatcher(uint8_t irq) {
    // 调用注册的处理函数
    if (irq < 16 && irq_handlers[irq]) {
        irq_handlers[irq]();
    } else {
        // 未注册的 IRQ（杂散中断）
        kprintf("[IRQ] Spurious interrupt: IRQ %d\n", irq);
    }

    // 发送 EOI
    pic_send_eoi(irq);
}
```

### 3. 汇编 IRQ 入口桩（保存上下文并调用分发器）
kernel/arch/x86_64/irq.asm（nasm -f elf64）：
```nasm
; irq.asm — 硬件中断（IRQ）入口桩与上下文保存/恢复（64 位）

BITS 64

; 导出所有 IRQ 入口符号（32–47，对应 IRQ 0–15）
global irq0, irq1, irq2, irq3, irq4, irq5, irq6, irq7
global irq8, irq9, irq10, irq11, irq12, irq13, irq14, irq15

; 导入 C 语言 IRQ 分发器
extern irq_dispatcher

; 宏：IRQ 入口（压入 IRQ 编号）
%macro IRQ 2
irq%1:
    push qword 0           ; 占位错误码（IRQ 无错误码）
    push qword %2          ; IRQ 编号（0–15）
    jmp irq_common
%endmacro

; 定义所有 IRQ 入口（IRQ 0–15）
IRQ  0,  0   ; 系统定时器
IRQ  1,  1   ; 键盘
IRQ  2,  2   ; 级联（不使用）
IRQ  3,  3   ; COM2
IRQ  4,  4   ; COM1
IRQ  5,  5   ; LPT2
IRQ  6,  6   ; 软盘
IRQ  7,  7   ; LPT1
IRQ  8,  8   ; RTC
IRQ  9,  9   ; 空闲/ACPI
IRQ 10, 10   ; 空闲
IRQ 11, 11   ; 空闲
IRQ 12, 12   ; PS/2 鼠标
IRQ 13, 13   ; FPU
IRQ 14, 14   ; 主 IDE
IRQ 15, 15   ; 副 IDE

; 通用 IRQ 处理桩：保存所有寄存器并调用 C 分发器
irq_common:
    ; 保存所有通用寄存器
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

    ; 传递 IRQ 编号作为参数（RDI = 栈上的 IRQ 编号）
    mov rdi, [rsp + 15*8]  ; 栈偏移：15 个寄存器 + 错误码占位 + IRQ 编号
    cld
    call irq_dispatcher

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

    ; 清除错误码占位与 IRQ 编号（各占 8 字节）
    add rsp, 16

    ; 返回到被中断代码
    iretq
```

### 4. 更新 IDT 初始化（注册 IRQ 处理器）
kernel/arch/x86_64/idt.c（新增 IRQ 注册部分）：
```c
// 在 idt.c 中添加 IRQ 入口外部声明
extern void irq0(void);  extern void irq1(void);  extern void irq2(void);  extern void irq3(void);
extern void irq4(void);  extern void irq5(void);  extern void irq6(void);  extern void irq7(void);
extern void irq8(void);  extern void irq9(void);  extern void irq10(void); extern void irq11(void);
extern void irq12(void); extern void irq13(void); extern void irq14(void); extern void irq15(void);

// 在 idt_init 函数末尾添加 IRQ 注册
void idt_init(void) {
    // ... （原有的异常处理器注册代码）

    // 注册硬件中断（IRQ 0–15 映射到 IDT 32–47）
    void (*irqs[16])(void) = {
        irq0, irq1, irq2, irq3, irq4, irq5, irq6, irq7,
        irq8, irq9, irq10, irq11, irq12, irq13, irq14, irq15
    };

    for (int i = 0; i < 16; i++) {
        idt_set_gate(32 + i, (uint64_t)irqs[i], 0x08, IDT_TYPE_INTERRUPT);
    }

    // 设置 IDTR 并加载 IDT
    idtr.limit = sizeof(idt) - 1;
    idtr.base = (uint64_t)&idt;
    __asm__ volatile("lidt %0" : : "m"(idtr));

    kprintf("[IDT] Initialized with %d exception handlers + %d IRQ handlers\n", 32, 16);
}
```

### 5. 更新内核入口（初始化 PIC 并启用中断）
kernel64.c（更新 kmain）：
```c
#include "idt.h"
#include "pic.h"

extern void kprintf(const char* fmt, ...);

void kmain(void) {
    kprintf("Kernel started in 64-bit mode\n");

    // 初始化 IDT（异常 + IRQ 处理器）
    idt_init();

    // 初始化 PIC（重映射 IRQ）
    pic_init();

    // 启用硬件中断（Step 9 将通过定时器验证）
    __asm__ volatile("sti");
    kprintf("[KMAIN] Interrupts enabled\n");

    // 主循环（等待中断）
    kprintf("Kernel is idle, waiting for interrupts...\n");
    for (;;) {
        __asm__ volatile("hlt");  // 等待下一个中断
    }
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o kprintf.o

kernel64.elf: $(OBJS)
	x86_64-elf-ld -nostdlib -T link64.ld -o $@ $^

irq.o: kernel/arch/x86_64/irq.asm
	nasm -f elf64 $< -o $@

pic.o: kernel/arch/x86_64/pic.c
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
[KMAIN] Interrupts enabled
Kernel is idle, waiting for interrupts...
```

说明：此时内核已配置好 PIC 并启用中断，但所有 IRQ 都被屏蔽（默认状态）。在 Step 9 中，我们将取消屏蔽 IRQ0（定时器）并注册处理函数，从而看到周期性的时钟中断输出。

## 测试：手动触发杂散中断（可选）
为验证 IRQ 分发器工作正常，可在 kmain 中添加测试代码：
```c
// 测试：取消屏蔽 IRQ1（键盘）但不注册处理函数，观察杂散中断输出
pic_unmask_irq(1);
kprintf("[TEST] IRQ1 (keyboard) unmasked, press a key...\n");
```

在 QEMU 中按键，应看到输出：
```
[IRQ] Spurious interrupt: IRQ 1
```

说明：键盘中断被触发，但因未注册处理函数，irq_dispatcher 打印杂散中断警告并发送 EOI。

## 常见问题与排查
- 系统挂起或重启：
  - 检查 PIC 初始化顺序是否正确（ICW1–ICW4）。
  - 确认 `io_wait()` 在每个 PIC 命令后调用（某些硬件需要延迟）。
  - 确认 IRQ 入口在 IDT 中正确注册到 32–47。
- EOI 未发送导致中断停止：
  - 检查 `pic_send_eoi` 是否在 IRQ 处理函数返回前调用。
  - 确认 Slave PIC 的中断（IRQ 8–15）向两个 PIC 都发送 EOI。
- IRQ 处理函数未被调用：
  - 使用 `pic_unmask_irq` 确认 IRQ 已取消屏蔽。
  - 检查汇编 IRQ 桩是否正确传递 IRQ 编号到 `irq_dispatcher`。
  - 确认 `sti` 指令已执行（`cli` 会禁用所有中断）。

## 进阶：理解杂散中断（Spurious IRQ）
- Master PIC 的杂散中断通常在 IRQ7，Slave PIC 在 IRQ15。
- 杂散中断可能由硬件噪声或 PIC 配置时序问题导致。
- 正确处理：检查 ISR（In-Service Register）位，若未置位则不发送 EOI。

示例代码（增强版 irq_dispatcher）：
```c
void irq_dispatcher(uint8_t irq) {
    // 杂散 IRQ7：检查 Master PIC ISR
    if (irq == 7) {
        outb(PIC1_CMD, 0x0B);  // 读取 ISR
        if (!(inb(PIC1_CMD) & 0x80)) {
            return;  // 真正的杂散中断，不发送 EOI
        }
    }

    // 杂散 IRQ15：检查 Slave PIC ISR
    if (irq == 15) {
        outb(PIC2_CMD, 0x0B);
        if (!(inb(PIC2_CMD) & 0x80)) {
            outb(PIC1_CMD, PIC_EOI);  // 仍需向 Master 发送 EOI
            return;
        }
    }

    // 调用注册的处理函数
    if (irq < 16 && irq_handlers[irq]) {
        irq_handlers[irq]();
    }

    pic_send_eoi(irq);
}
```

## 与目录的衔接（Step 9–12）
- Step 9 — 定时器（PIT/HPET）与时钟中断：注册 IRQ0 处理器，配置 PIT 生成周期性时钟中断，实现系统滴答计数与简单延迟函数。
- Step 10 — 内存探测（E820）与物理页帧分配器：解析 BIOS E820 内存地图，实现 bitmap 或 buddy 物理页分配器。
- Step 11 — 虚拟内存与页表管理：实现页表映射/取消映射、权限管理与 TLB 刷新。
- Step 12 — 内核堆与内存分配器：实现 kmalloc/kfree 与 slab 分配器，为动态内存分配提供支持。

完成本步骤后，你的内核已具备完整的硬件中断管理能力，可以响应定时器、键盘等外部设备事件，为实现抢占式调度、设备驱动与用户交互打下坚实基础。
