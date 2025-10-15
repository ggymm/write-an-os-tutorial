# 从零实现操作系统：Step 6 — 64 位 C 内核骨架与交叉编译/链接脚本

所属章节：第一章「引导与进入内核」（Step 1–6）

本步骤在 Step 5 已验证的 64 位长模式基础上，构建一个最小可运行的 64 位 C 内核：使用汇编入口设置栈并调用 `kmain`，在 `kmain` 中写入 0xB8000 打印文本。我们提供交叉编译（`x86_64-elf-` 前缀）与 clang 两种构建方式示例，并给出简洁的链接脚本。为简化，本步使用“恒等映射 + 物理 1MiB 加载”的布局；高半内核映射可在后续扩展中引入。

## 目标与验收标准
- 产出 `kernel64.elf`（ELF64）并将其写入镜像指定扇区。
- stage2：完成内核读取（EDD 0x42）、建立长模式并跳转到内核 64 位入口符号。
- 内核启动，`kmain` 直接写 0xB8000 打印“Hello from 64-bit C kernel!” 并停机。

## 工程结构（建议）
- `code/kernel64/`
  - `start64.asm`：64 位入口（设置 RSP、调用 `kmain`）。
  - `kernel64.c`：最小内核。
  - `link64.ld`：链接脚本（VMA=1MiB 恒等映射）。

## 入口与内核源码
start64.asm（nasm -f elf64）：
```nasm
; start64.asm — 64 位入口，设置栈并调用 kmain
BITS 64
global kentry
extern kmain

section .text
kentry:
    cli
    lea rsp, [stack_top]
    call kmain
.halt:
    hlt
    jmp .halt

section .bss
align 16
stack:     resb 4096*4   ; 16 KiB 栈
stack_top:
```

kernel64.c（使用 freestanding 选项编译）：
```c
// kernel64.c — 最小 64 位 C 内核
#include <stdint.h>

static volatile uint16_t* const VGA = (uint16_t*)0xB8000;

static void putc_at(int row, int col, char c, uint8_t attr) {
    VGA[row * 80 + col] = ((uint16_t)attr << 8) | (uint8_t)c;
}

void kmain(void) {
    const char* s = "Hello from 64-bit C kernel!";
    int col = 0;
    while (*s) {
        putc_at(0, col++, *s++, 0x0F);
    }
    for (;;) __asm__ __volatile__("hlt");
}
```

link64.ld（VMA=物理 1MiB，恒等映射；入口 `kentry`）：
```ld
ENTRY(kentry)
SECTIONS
{
  . = 0x00100000; /* 物理地址 1MiB */
  .text : ALIGN(16) { *(.text*) }
  .rodata : ALIGN(16) { *(.rodata*) }
  .data : ALIGN(16) { *(.data*) }
  .bss  : ALIGN(16) { *(.bss*) *(COMMON) }
}
```

## 构建（两种工具链方式）
方式 A：交叉编译器（推荐）
```
x86_64-elf-nasm -v  # 若无该前缀的 nasm，可直接用 nasm
nasm -f elf64 code/kernel64/start64.asm -o code/kernel64/start64.o
x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone -O2 \
  -c code/kernel64/kernel64.c -o code/kernel64/kernel64.o
x86_64-elf-ld -nostdlib -z max-page-size=0x1000 -T code/kernel64/link64.ld \
  -o kernel64.elf code/kernel64/start64.o code/kernel64/kernel64.o
```

方式 B：clang（无交叉链时可选）
```
nasm -f elf64 code/kernel64/start64.asm -o code/kernel64/start64.o
clang --target=x86_64-unknown-elf -ffreestanding -fno-pic -fno-stack-protector \
  -mno-red-zone -O2 -c code/kernel64/kernel64.c -o code/kernel64/kernel64.o
ld.lld -nostdlib -z max-page-size=0x1000 -T code/kernel64/link64.ld \
  -o kernel64.elf code/kernel64/start64.o code/kernel64/kernel64.o
```

可选：生成扇区对齐的原始镜像（不推荐替代 ELF 解析，仅调试时可用）
```
objcopy -O binary kernel64.elf kernel64.bin
```

## 更新 stage2：从长模式跳转到 64 位内核入口
本步沿用 Step 4 的“在 32 位下解析 ELF”的思路，但改为解析 ELF64。由于我们将内核链接在低于 4GiB 的物理地址（1MiB），可以在 32 位下读取 ELF64 的 64 位字段的低 32 位部分完成加载。

ELF64 关键偏移（相对文件起始）：
- e_entry @ 0x18（64 位）
- e_phoff @ 0x20（64 位）
- e_phentsize @ 0x36（16 位，典型 56）
- e_phnum @ 0x38（16 位）
程序头（Elf64_Phdr，典型 56 字节）偏移：
- p_type @ +0x00（4）=1 时加载
- p_offset @ +0x08（8）
- p_paddr  @ +0x18（8）
- p_filesz @ +0x20（8）
- p_memsz  @ +0x28（8）

加载流程（承接 Step 4）：
1) 实模式下用 EDD 0x42 将 `kernel64.elf` 读入内存缓冲（如 2MiB）。
2) 切入 32 位保护模式，解析 ELF64 程序头表，拷贝每个 PT_LOAD：
   - 源 = `FILE_BASE + p_offset`
   - 目的 = `p_paddr`（低 32 位），拷贝 `p_filesz`，将 `[p_paddr + p_filesz .. p_paddr + p_memsz)` 清零。
3) 构建页表并进入长模式（Step 5 的代码）。
4) 从 `e_entry`（低 32 位）做无条件跳转（在 BITS 64 下执行）：
```
; BITS 64 下，使用 RAX 取 64 位入口（此处仅用低 32 位）
mov eax, dword [KERNEL_FILE_LOAD + 0x18]  ; e_entry 低 32 位
jmp rax
```

注意：
- 本步将 `e_entry` 与各段的物理加载地址限制在 < 4GiB 范围内，便于在 32 位解析和拷贝；若需 >4GiB 或高半内核 VMA，请在后续引入高地址映射并在 64 位下完成搬运。
- 若暂不编写 ELF64 解析，可采用“扁平二进制”方式：将 `kernel64.bin` 直接写入 LBA 固定位置（如 32），并在 loader 中跳到 1MiB；但这会绕过 ELF 的段与对齐规则，不推荐长期使用。

## 打包镜像（示例）
假设：
- stage1.bin 写入 LBA0
- stage2.bin 写入 LBA1..N
- kernel64.elf 写入自定义 LBA（如 64）

计算扇区数并写入镜像：
```
# macOS
KSECT=$(( ( $(stat -f%z kernel64.elf) + 511 ) / 512 ))
# Linux
# KSECT=$(( ( $(stat -c%s kernel64.elf) + 511 ) / 512 ))

truncate -s 1440k boot.img
dd if=stage1.bin of=boot.img conv=notrunc
dd if=stage2.bin of=boot.img bs=512 seek=1 conv=notrunc
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc
```

更新 stage2 宏（示例）：
```
nasm -f bin stage2.asm -o stage2.bin -D KERNEL_LBA=64 -D KERNEL_SECTORS=$KSECT
```

## 运行验证
```
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy
```
预期：
- stage1 打印加载提示 → stage2 读入 ELF64 → 构建页表进入长模式 → 跳到 `kentry` → `kmain` 在屏幕打印 “Hello from 64-bit C kernel!”。

## 后续建议（与目录衔接）
- Step 7–12：IDT/异常、PIC/APIC、定时器、内存管理器与内核堆，完善运行时环境。
- 可选：在 Step 6 后半段将内核迁移到“高半地址”（如 `0xFFFFFFFF80000000`），在 stage2/内核中引入双映射（物理恒等 + 高半映射）并更新链接脚本（VMA/LMA 分离）。

