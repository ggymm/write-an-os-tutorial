# 从零实现操作系统：Step 19 — 系统调用接口与 ABI 设计

所属章节：第四章「进程、系统调用与调度」（Step 17–21）

## 本步骤目标与验收标准
在完成进程模型后，本步骤将实现系统调用接口（System Call），打通用户态与内核态的桥梁。系统调用是用户程序访问内核服务的唯一合法途径，为应用程序提供文件操作、进程管理、内存分配等核心功能。

具体目标：
- 实现 x86-64 系统调用机制：使用 `syscall`/`sysret` 指令（快速路径）。
- 定义系统调用 ABI（Application Binary Interface）：参数传递规则、返回值约定。
- 实现核心系统调用：`read()`、`write()`、`open()`、`close()`、`exit()`、`fork()`、`exec()`。
- 配置系统调用入口：设置 MSR 寄存器（IA32_STAR、IA32_LSTAR、IA32_FMASK）。
- 创建用户态测试程序：验证系统调用从 Ring 3 正确陷入 Ring 0 并返回。
- 在 QEMU 中验证：用户程序通过系统调用读写文件、创建子进程。

## 为什么需要系统调用
- **特权级隔离**：用户程序（Ring 3）无法直接访问硬件或内核内存，必须通过系统调用请求内核服务。
- **安全保护**：内核验证系统调用参数，防止恶意程序破坏系统。
- **接口稳定**：系统调用 ABI 是内核与用户态的契约，保持稳定便于兼容性。
- **POSIX 标准**：提供标准 API（open/read/write/fork/exec），便于移植应用程序。

## 知识要点
### x86-64 系统调用机制
x86-64 提供两种系统调用方式：

**1. 传统方式（int 0x80）**
- 使用软件中断（Interrupt 0x80，Linux 32 位）。
- 性能开销大（需保存/恢复所有寄存器，检查 IDT）。
- 兼容性好，但已过时。

**2. 快速系统调用（syscall/sysret）**
- 使用专用指令 `syscall`（进入内核）和 `sysret`（返回用户态）。
- 通过 MSR（Model Specific Register）配置入口地址和段选择子。
- 性能高（硬件自动保存最少上下文）。
- x86-64 标准方式（Linux、macOS、Windows 均采用）。

**syscall 执行流程：**
```
1. 用户程序执行 syscall 指令：
   - 保存当前 RIP 到 RCX（返回地址）。
   - 保存 RFLAGS 到 R11。
   - 从 IA32_LSTAR MSR 加载内核入口地址到 RIP。
   - 从 IA32_STAR MSR 加载内核代码段到 CS（自动切换到 Ring 0）。
   - 禁用中断（RFLAGS.IF = 0）。

2. 内核系统调用处理器：
   - 切换到内核栈（从 TSS.rsp0 加载）。
   - 保存用户态上下文（RAX, RBX, ..., RCX, R11）。
   - 根据 RAX（系统调用号）调用对应处理函数。
   - 处理完成后恢复用户态上下文。

3. 内核执行 sysret 指令：
   - 从 R11 恢复 RFLAGS。
   - 从 RCX 恢复 RIP（返回用户程序）。
   - 从 IA32_STAR MSR 加载用户代码段到 CS（自动切换到 Ring 3）。
```

### MSR 寄存器配置
系统调用需要配置三个 MSR 寄存器：

**1. IA32_STAR（0xC0000081）**
```
Bits 63-48: 用户代码段选择子（+16 为用户数据段）
Bits 47-32: 内核代码段选择子
Bits 31-0:  保留
```
示例：内核 CS=0x08，用户 CS=0x1B（带 RPL=3）
```
IA32_STAR = (0x1B << 48) | (0x08 << 32)
```

**2. IA32_LSTAR（0xC0000082）**
- 系统调用入口地址（内核函数指针）。
- syscall 指令跳转到此地址。

**3. IA32_FMASK（0xC0000084）**
- RFLAGS 掩码，进入内核时清除的标志位。
- 通常清除 IF（中断使能）、DF（方向标志）。
```
IA32_FMASK = 0x200  // 清除 IF（bit 9）
```

### 系统调用 ABI（x86-64 Linux）
**参数传递规则：**
- **RAX**：系统调用号（0 = read, 1 = write, 2 = open, ...）。
- **RDI**：第 1 个参数。
- **RSI**：第 2 个参数。
- **RDX**：第 3 个参数。
- **R10**：第 4 个参数（注意不是 RCX，因为 RCX 被 syscall 占用）。
- **R8**：第 5 个参数。
- **R9**：第 6 个参数。

**返回值约定：**
- **RAX**：返回值（成功返回非负数，失败返回负数错误码）。
- 错误码：-ENOENT（文件不存在）、-ENOMEM（内存不足）等。

**调用者保存寄存器：**
- RCX、R11 被 syscall/sysret 破坏，调用者需保存。
- RAX、RDI、RSI、RDX、R8、R9、R10 可能被内核修改。

**被调用者保存寄存器：**
- RBX、RBP、R12-R15 必须由内核保存/恢复。

### 系统调用表
系统调用表是函数指针数组，通过系统调用号索引：

```c
typedef long (*syscall_handler_t)(long, long, long, long, long, long);

syscall_handler_t syscall_table[MAX_SYSCALLS] = {
    [0] = sys_read,
    [1] = sys_write,
    [2] = sys_open,
    [3] = sys_close,
    [60] = sys_exit,
    [57] = sys_fork,
    [59] = sys_execve,
    // ...
};
```

### 用户态包装函数
用户态程序不直接使用 syscall 指令，而是调用包装函数（libc 提供）：

```c
ssize_t read(int fd, void* buf, size_t count) {
    long ret;
    __asm__ volatile(
        "mov $0, %%rax\n"      // 系统调用号 0 (read)
        "mov %1, %%rdi\n"      // 参数 1: fd
        "mov %2, %%rsi\n"      // 参数 2: buf
        "mov %3, %%rdx\n"      // 参数 3: count
        "syscall\n"
        "mov %%rax, %0\n"
        : "=r"(ret)
        : "r"((long)fd), "r"(buf), "r"(count)
        : "rax", "rdi", "rsi", "rdx", "rcx", "r11", "memory"
    );
    return (ssize_t)ret;
}
```

## 实现步骤
### 1. 定义系统调用接口
kernel/include/syscall.h：
```c
// syscall.h — 系统调用接口定义
#ifndef SYSCALL_H
#define SYSCALL_H

#include <stdint.h>

// 系统调用号（Linux 兼容）
#define SYS_read        0
#define SYS_write       1
#define SYS_open        2
#define SYS_close       3
#define SYS_stat        4
#define SYS_fstat       5
#define SYS_lseek       8
#define SYS_mmap        9
#define SYS_munmap      11
#define SYS_brk         12
#define SYS_getpid      39
#define SYS_fork        57
#define SYS_execve      59
#define SYS_exit        60
#define SYS_wait4       61
#define SYS_kill        62

#define MAX_SYSCALLS    256

// 错误码（负数）
#define EPERM           1   // 操作不允许
#define ENOENT          2   // 文件不存在
#define EINTR           4   // 系统调用中断
#define EIO             5   // I/O 错误
#define ENOMEM          12  // 内存不足
#define EACCES          13  // 权限拒绝
#define EFAULT          14  // 地址错误
#define EBUSY           16  // 设备忙
#define EEXIST          17  // 文件已存在
#define EINVAL          22  // 参数错误
#define ENOSYS          38  // 功能未实现

// 系统调用处理函数类型
typedef long (*syscall_handler_t)(long, long, long, long, long, long);

// 初始化系统调用
void syscall_init(void);

// 系统调用处理函数（汇编调用）
void syscall_entry(void);

// 系统调用实现
long sys_read(int fd, void* buf, size_t count);
long sys_write(int fd, const void* buf, size_t count);
long sys_open(const char* pathname, int flags, int mode);
long sys_close(int fd);
long sys_exit(int status);
long sys_getpid(void);
long sys_fork(void);
long sys_execve(const char* pathname, char* const argv[], char* const envp[]);

#endif // SYSCALL_H
```

### 2. 实现系统调用入口（汇编）
kernel/arch/x86_64/syscall_entry.S：
```asm
; syscall_entry.S — 系统调用入口（x86-64）
[BITS 64]

extern syscall_handler
extern tss_set_rsp0

global syscall_entry

; syscall 入口（硬件自动执行）
; RCX = 用户态 RIP（返回地址）
; R11 = 用户态 RFLAGS
; RAX = 系统调用号
; RDI, RSI, RDX, R10, R8, R9 = 参数 1-6
syscall_entry:
    ; 保存用户态栈指针
    mov [gs:8], rsp          ; 假设 GS 指向 per-CPU 数据，偏移 8 存储用户 RSP

    ; 切换到内核栈（从 TSS.rsp0 加载，这里简化为固定地址）
    ; 实际应从当前进程的 PCB 获取内核栈
    extern current_process
    mov rsp, [current_process]
    mov rsp, [rsp + 192]     ; 偏移到 main_thread->kernel_stack_top

    ; 保存用户态上下文（按 System V ABI）
    push r11                 ; 保存 RFLAGS
    push rcx                 ; 保存 RIP
    push rbx
    push rbp
    push r12
    push r13
    push r14
    push r15

    ; 调整参数（R10 → RCX，因为内核函数使用 C 调用约定）
    mov rcx, r10

    ; 调用 C 语言系统调用分发器
    ; long syscall_handler(long nr, long arg1, ..., long arg6)
    ; RAX=nr, RDI=arg1, RSI=arg2, RDX=arg3, RCX=arg4, R8=arg5, R9=arg6
    call syscall_handler     ; 返回值在 RAX

    ; 恢复用户态上下文
    pop r15
    pop r14
    pop r13
    pop r12
    pop rbp
    pop rbx
    pop rcx                  ; 恢复 RIP
    pop r11                  ; 恢复 RFLAGS

    ; 恢复用户态栈指针
    mov rsp, [gs:8]

    ; 返回用户态（sysret 指令）
    ; RCX → RIP, R11 → RFLAGS
    o64 sysret               ; 64 位 sysret
```

### 3. 实现系统调用分发器（C）
kernel/syscall/syscall.c：
```c
// syscall.c — 系统调用核心实现
#include "syscall.h"
#include "log.h"
#include "process.h"
#include "vfs.h"
#include <string.h>

// MSR 寄存器地址
#define MSR_STAR        0xC0000081
#define MSR_LSTAR       0xC0000082
#define MSR_FMASK       0xC0000084

// 写入 MSR
static inline void wrmsr(uint32_t msr, uint64_t value) {
    uint32_t low = value & 0xFFFFFFFF;
    uint32_t high = value >> 32;
    __asm__ volatile("wrmsr" : : "c"(msr), "a"(low), "d"(high));
}

// 系统调用表
static syscall_handler_t syscall_table[MAX_SYSCALLS];

// 系统调用分发器（从汇编调用）
long syscall_handler(long nr, long arg1, long arg2, long arg3,
                     long arg4, long arg5, long arg6) {
    if (nr < 0 || nr >= MAX_SYSCALLS || !syscall_table[nr]) {
        log_warn("Invalid syscall: %d", nr);
        return -ENOSYS;
    }

    // 调用对应处理函数
    return syscall_table[nr](arg1, arg2, arg3, arg4, arg5, arg6);
}

// 系统调用实现：read
long sys_read(int fd, void* buf, size_t count) {
    if (fd < 0 || fd >= 256 || !buf) return -EINVAL;

    process_t* proc = process_current();
    if (!proc || !proc->fd_table[fd]) return -EBADF;

    vfs_node_t* node = (vfs_node_t*)proc->fd_table[fd];
    return vfs_read(node, 0, count, buf);
}

// 系统调用实现：write
long sys_write(int fd, const void* buf, size_t count) {
    if (fd < 0 || fd >= 256 || !buf) return -EINVAL;

    // 特殊处理标准输出（fd=1）
    if (fd == 1) {
        for (size_t i = 0; i < count; i++) {
            tty_putchar(((const char*)buf)[i]);
        }
        return count;
    }

    process_t* proc = process_current();
    if (!proc || !proc->fd_table[fd]) return -EBADF;

    vfs_node_t* node = (vfs_node_t*)proc->fd_table[fd];
    return vfs_write(node, 0, count, buf);
}

// 系统调用实现：open
long sys_open(const char* pathname, int flags, int mode) {
    if (!pathname) return -EINVAL;

    vfs_node_t* node = vfs_open(pathname, flags);
    if (!node) return -ENOENT;

    // 分配文件描述符
    process_t* proc = process_current();
    for (int fd = 3; fd < 256; fd++) {  // 0,1,2 保留给 stdin/stdout/stderr
        if (!proc->fd_table[fd]) {
            proc->fd_table[fd] = node;
            return fd;
        }
    }

    vfs_close(node);
    return -EMFILE;  // 文件描述符耗尽
}

// 系统调用实现：close
long sys_close(int fd) {
    if (fd < 3 || fd >= 256) return -EINVAL;  // 不允许关闭 stdin/stdout/stderr

    process_t* proc = process_current();
    if (!proc || !proc->fd_table[fd]) return -EBADF;

    vfs_node_t* node = (vfs_node_t*)proc->fd_table[fd];
    vfs_close(node);
    proc->fd_table[fd] = NULL;
    return 0;
}

// 系统调用实现：exit
long sys_exit(int status) {
    process_exit(status);
    return 0;  // 不会到达
}

// 系统调用实现：getpid
long sys_getpid(void) {
    process_t* proc = process_current();
    return proc ? proc->pid : -1;
}

// 系统调用实现：fork（简化版，Step 20 完善）
long sys_fork(void) {
    log_warn("fork() not implemented yet");
    return -ENOSYS;
}

// 系统调用实现：execve（简化版，Step 22 完善）
long sys_execve(const char* pathname, char* const argv[], char* const envp[]) {
    log_warn("execve() not implemented yet");
    return -ENOSYS;
}

// 初始化系统调用
void syscall_init(void) {
    // 注册系统调用
    syscall_table[SYS_read] = (syscall_handler_t)sys_read;
    syscall_table[SYS_write] = (syscall_handler_t)sys_write;
    syscall_table[SYS_open] = (syscall_handler_t)sys_open;
    syscall_table[SYS_close] = (syscall_handler_t)sys_close;
    syscall_table[SYS_exit] = (syscall_handler_t)sys_exit;
    syscall_table[SYS_getpid] = (syscall_handler_t)sys_getpid;
    syscall_table[SYS_fork] = (syscall_handler_t)sys_fork;
    syscall_table[SYS_execve] = (syscall_handler_t)sys_execve;

    // 配置 MSR 寄存器
    extern void syscall_entry(void);

    // IA32_STAR: 内核 CS=0x08, 用户 CS=0x1B (带 RPL=3)
    wrmsr(MSR_STAR, ((uint64_t)0x1B << 48) | ((uint64_t)0x08 << 32));

    // IA32_LSTAR: 系统调用入口地址
    wrmsr(MSR_LSTAR, (uint64_t)syscall_entry);

    // IA32_FMASK: 清除 IF（中断使能）
    wrmsr(MSR_FMASK, 0x200);

    log_info("System call interface initialized");
}
```

### 4. 创建用户态测试程序
userspace/test_syscall.c：
```c
// test_syscall.c — 用户态系统调用测试
#include <stdint.h>

// 系统调用号
#define SYS_write   1
#define SYS_getpid  39
#define SYS_exit    60

// 系统调用包装函数
static inline long syscall3(long nr, long arg1, long arg2, long arg3) {
    long ret;
    __asm__ volatile(
        "mov %1, %%rax\n"
        "mov %2, %%rdi\n"
        "mov %3, %%rsi\n"
        "mov %4, %%rdx\n"
        "syscall\n"
        "mov %%rax, %0\n"
        : "=r"(ret)
        : "r"(nr), "r"(arg1), "r"(arg2), "r"(arg3)
        : "rax", "rdi", "rsi", "rdx", "rcx", "r11", "memory"
    );
    return ret;
}

static inline long syscall0(long nr) {
    long ret;
    __asm__ volatile(
        "mov %1, %%rax\n"
        "syscall\n"
        "mov %%rax, %0\n"
        : "=r"(ret)
        : "r"(nr)
        : "rax", "rcx", "r11", "memory"
    );
    return ret;
}

// 简化的 write
ssize_t write(int fd, const void* buf, size_t count) {
    return syscall3(SYS_write, fd, (long)buf, count);
}

// 简化的 getpid
int getpid(void) {
    return syscall0(SYS_getpid);
}

// 简化的 exit
void exit(int status) {
    syscall0(SYS_exit);
    while (1);  // 不应到达
}

// 用户程序入口
void _start(void) {
    const char* msg = "Hello from user space! PID=";
    write(1, msg, 31);

    int pid = getpid();
    // 简化的整数转字符串
    char buf[16];
    int i = 0;
    do {
        buf[i++] = '0' + (pid % 10);
        pid /= 10;
    } while (pid > 0);

    // 反转并输出
    for (int j = i - 1; j >= 0; j--) {
        write(1, &buf[j], 1);
    }

    write(1, "\n", 1);

    exit(0);
}
```

### 5. 更新内核入口（启用系统调用）
kernel64.c（更新 kmain）：
```c
#include "syscall.h"

void kmain(void) {
    // 初始化 TTY
    tty_init();
    tty_set_color(VGA_COLOR_LIGHT_GREEN, VGA_COLOR_BLACK);
    tty_puts("=== Step 19: System Call Interface & ABI ===\n");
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

    // 初始化进程管理与系统调用
    log_info("=== Initializing System Call Interface ===");
    tss_init();
    task_init();
    process_init();
    syscall_init();

    // 测试系统调用（从内核态调用）
    log_info("Testing system calls...");

    const char* test_msg = "Syscall test: write() from kernel\n";
    long ret = sys_write(1, test_msg, 35);
    log_info("sys_write() returned: %d", ret);

    long pid = sys_getpid();
    log_info("sys_getpid() returned: %d", pid);

    log_info("System call interface ready");
    log_info("Ready for Step 20: Scheduler & Priority");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kheap.o \
       serial.o log.o keyboard.o tty.o ata.o block.o vfs.o fat32.o \
       switch.o tss.o task.o process.o syscall_entry.o syscall.o

syscall_entry.o: kernel/arch/x86_64/syscall_entry.S
	nasm -f elf64 $< -o $@

syscall.o: kernel/syscall/syscall.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

# 用户态程序编译（Step 22 会详细说明）
test_syscall: userspace/test_syscall.c
	x86_64-elf-gcc -nostdlib -static -fno-pic -fno-stack-protector \
	  -o test_syscall userspace/test_syscall.c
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
[22ms] [INFO] === Initializing System Call Interface ===
[22ms] [INFO] System call interface initialized
[23ms] [INFO] Testing system calls...
Syscall test: write() from kernel
[24ms] [INFO] sys_write() returned: 35
[24ms] [INFO] sys_getpid() returned: 0
[25ms] [INFO] System call interface ready
[25ms] [INFO] Ready for Step 20: Scheduler & Priority
```

## 常见问题与排查
- 三重错误（Triple Fault）：
  - 检查 MSR 配置是否正确（STAR、LSTAR、FMASK）。
  - 确认系统调用入口地址有效。
  - 验证内核栈切换逻辑。
- 段错误（Segmentation Fault）：
  - 确认 GDT 包含用户代码段（CS=0x1B, RPL=3）和用户数据段（DS=0x23, RPL=3）。
  - 检查 TSS.rsp0 设置正确。
- 系统调用返回后程序崩溃：
  - 验证 RCX（返回地址）和 R11（RFLAGS）正确保存/恢复。
  - 检查用户栈是否有效。
- 参数传递错误：
  - 确认参数寄存器顺序（RDI, RSI, RDX, R10, R8, R9）。
  - 注意 R10 与 RCX 的转换（syscall 占用 RCX）。

## 进阶扩展
### 1. 完整的系统调用表
实现更多系统调用：
- 进程管理：`fork()`、`exec()`、`wait()`、`kill()`。
- 文件系统：`stat()`、`lseek()`、`mkdir()`、`unlink()`。
- 内存管理：`mmap()`、`munmap()`、`brk()`。
- 网络：`socket()`、`bind()`、`listen()`、`accept()`。

### 2. 参数验证与安全
- 检查用户态指针有效性（在用户空间范围内）。
- 防止时间-检查-使用（TOCTOU）漏洞。
- 实现 copy_from_user() / copy_to_user()。

### 3. 系统调用追踪（strace）
- 记录每个系统调用的参数与返回值。
- 用于调试与性能分析。

### 4. vDSO（虚拟动态共享对象）
- 将部分系统调用映射到用户空间（如 `gettimeofday()`）。
- 无需陷入内核，性能极高。

## 本步骤承上启下
**承接 Step 17-18：**
- 任务切换机制支持用户态/内核态切换。
- 进程模型提供文件描述符表、地址空间。

**为后续步骤奠基：**
- **Step 20**：调度器将通过时钟中断触发系统调用抢占。
- **Step 22**：ELF 加载器将创建用户进程，通过系统调用与内核交互。
- **Step 23**：用户态库（libc）将封装系统调用为标准 API。

完成本步骤后，操作系统具备了用户态与内核态的双重运行模式，用户程序可通过标准系统调用接口访问内核服务。这是现代操作系统安全与隔离的基石，也是构建用户态应用生态的关键。下一步将实现调度器，根据优先级与时间片公平分配 CPU 时间。
