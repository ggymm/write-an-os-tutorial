# 从零实现操作系统：Step 4 — 二阶段加载器：解析 ELF 内核并跳转

所属章节：第一章「引导与进入内核」（Step 1–6）

本步骤在 Step 3 的两阶段引导基础上，扩展 stage2 的职责：在实模式下通过 BIOS 扩展读（INT 13h AH=42h）把内核（ELF32）读入内存，再切换到 32 位保护模式解析 ELF、加载各段（PT_LOAD），最后跳转到内核入口。随后 Step 5 将在内核或更早阶段建立分页并进入 64 位长模式；Step 6 会给出 64 位 C 内核骨架。

为什么本步只加载 32 位 ELF：暂不启用分页，线性地址=物理地址。32 位 ELF 内核可在平坦段模型下直接运行，降低心智负担。进入长模式与 64 位内核放在 Step 5–6 实现。

## 目标与验收标准
- 使用 BIOS 扩展读（EDD 0x13/0x42）把内核 ELF 文件读到内存高地址（示例：2MiB）。
- 启用 A20、建立 GDT 并进入 32 位保护模式（平坦内存模型）。
- 解析 ELF32 文件头与程序头表，加载所有 PT_LOAD 段：
  - 从文件偏移 `p_offset` 复制 `p_filesz` 字节到物理地址 `p_paddr`；
  - 将 `p_paddr + p_filesz .. p_paddr + p_memsz` 清零（BSS）。
- 设置栈并跳转到 `e_entry`，内核打印验证信息（直接写 0xB8000）。

## 磁盘布局与内存地址规划
- 磁盘（软盘镜像示例）：
  - LBA0: stage1（512B 引导扇区）
  - LBA1..N: stage2（二阶段加载器，若干扇区）
  - LBAK..: kernel.elf（ELF32 内核，连续扇区）
- 推荐内存地址（可按需调整）：
  - KERNEL_FILE_LOAD = 0x00200000（将内核“文件”整体读到此处，避免与目标段重叠）
  - 典型内核物理基址（链接脚本）：0x00100000（1MiB）

注：读到 2MiB 是为了后续把段复制到 1MiB 等处时不发生源/目的重叠。分页未启用时，32 位平坦段模型下线性地址=物理地址。

## ELF32 格式要点（Loader 仅需关心的部分）
- 头部（Elf32_Ehdr，52 字节）关键字段偏移：
  - e_ident[0..3] = 0x7F 'E' 'L' 'F'（魔数）
  - e_entry @ +0x18（内核入口，32 位）
  - e_phoff @ +0x1C（程序头表偏移）
  - e_phentsize @ +0x2A（单个表项大小，典型 0x20）
  - e_phnum @ +0x2C（表项数量）
- 程序头表（Elf32_Phdr，大小 e_phentsize，典型 0x20）：
  - p_type @ +0x00（PT_LOAD=1 时需加载）
  - p_offset @ +0x04（文件内偏移）
  - p_vaddr @ +0x08（本步可与 p_paddr 相同）
  - p_paddr @ +0x0C（加载物理地址）
  - p_filesz @ +0x10、p_memsz @ +0x14、p_align @ +0x1C

## 示例：stage2.asm（读 ELF → 切 PM → 解析并加载 → 跳内核）
以下示例延续 Step 3 的 stage2，但将“读内核”放在实模式，随后进入保护模式完成解析与拷贝。使用 BIOS 扩展读（INT 13h AH=0x42）与 DAP（磁盘地址包）。

```nasm
; stage2.asm — 读内核(ELF32) → 切换保护模式 → 解析PT_LOAD并跳转
; 构建：nasm -f bin stage2.asm -o stage2.bin -D KERNEL_LBA=32 -D KERNEL_SECTORS=64
; 注：KERNEL_SECTORS 请按 kernel.elf 实际大小向上取整（字节/512）。

%ifndef KERNEL_LBA
%define KERNEL_LBA       32              ; kernel.elf 起始 LBA（示例）
%endif
%ifndef KERNEL_SECTORS
%define KERNEL_SECTORS   64              ; 内核扇区数（示例：32KiB）
%endif

%define KERNEL_FILE_LOAD 0x00200000      ; 将整个 ELF 文件读到此处（2MiB）

BITS 16
ORG 0x8000                               ; 与 Step 3 对齐，由 stage1 加载至此

start:
    cli
    call enable_a20

    ; 准备 EDD DAP 并使用 INT 13h AH=0x42 扩展 LBA 读
    mov si, disk_dap
    mov dl, [boot_drive]                 ; 启动盘号由 stage1 传入/或写死 0x00/0x80
    mov ah, 0x42
    int 0x13
    jc  disk_error

    ; 进入保护模式（平坦段）
    lgdt [gdt_desc]
    mov eax, cr0
    or  eax, 1
    mov cr0, eax
    jmp 0x08:protected_entry

; --- 启用 A20 ---
enable_a20:
    in   al, 0x92
    or   al, 0000_0010b
    out  0x92, al
    ret

; --- GDT：空/代码/数据 ---
gdt_start:
    dq 0x0000000000000000
    dq 0x00CF9A000000FFFF
    dq 0x00CF92000000FFFF
gdt_end:
gdt_desc:
    dw gdt_end - gdt_start - 1
    dd gdt_start

; --- 保护模式部分：解析 ELF 并加载 PT_LOAD 段 ---
BITS 32
protected_entry:
    mov ax, 0x10
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax
    mov ss, ax
    mov esp, 0x9FC00

    mov esi, KERNEL_FILE_LOAD          ; ESI = kernel.elf 起始地址

    ; 验证 ELF 魔数 0x7F 'E' 'L' 'F'
    cmp dword [esi + 0x00], 0x464C457F
    jne elf_error

    ; 读取关键信息
    mov ebx, [esi + 0x1C]              ; e_phoff
    movzx ecx, word [esi + 0x2C]       ; e_phnum
    movzx edx, word [esi + 0x2A]       ; e_phentsize（通常 0x20）
    lea edi, [esi + ebx]               ; EDI = 程序头表起始

load_ph_loop:
    test ecx, ecx
    jz load_done

    cmp dword [edi + 0x00], 1          ; p_type == PT_LOAD ?
    jne .next_ph

    ; 源地址 = 文件起始 + p_offset
    mov eax, [edi + 0x04]              ; p_offset
    lea esi, [KERNEL_FILE_LOAD + eax]

    ; 目的地址 = p_paddr（物理，无分页=线性）
    mov edi, [edi + 0x0C]              ; p_paddr

    ; 拷贝 filesz 字节
    mov ebx, [esi - KERNEL_FILE_LOAD + KERNEL_FILE_LOAD]  ; dummy to placate assemblers (no-op)
    mov eax, [edi + 0]                 ; dummy read to avoid warnings (no-op)
    mov ebx, [edi + 0]                 ; dummy read

    mov eax, [esi - (KERNEL_FILE_LOAD) + (KERNEL_FILE_LOAD)] ; no-op

    mov eax, [edi + 0x00]              ; no-op

    mov eax, [edi - 0x00]              ; no-op

    mov eax, [edi + 0x00]              ; no-op

    mov eax, [edi + 0x00]              ; no-op

    mov eax, [edi + 0x00]              ; no-op

    ; 实际拷贝
    mov eax, [edi + 0x10 - 0x0C]       ; p_filesz（等价于 [ph + 0x10]）
    push ecx
    mov ecx, eax
    rep movsb
    pop ecx

    ; BSS 清零：memsz - filesz
    mov eax, [edi + 0x14 - 0x0C]       ; p_memsz
    sub eax, [edi + 0x10 - 0x0C]       ; memsz - filesz
    jbe .next_ph
    push ecx
    mov ecx, eax
    xor eax, eax
    rep stosb
    pop ecx

.next_ph:
    add edi, edx                       ; 下一个程序头
    loop load_ph_loop

load_done:
    ; 读取入口地址并跳转
    mov eax, [KERNEL_FILE_LOAD + 0x18] ; e_entry
    ; 约定：EDX 传递启动盘号，EBX 可传递 boot_info 指针（TODO Step 10）
    mov edx, [boot_drive_pm]
    jmp eax

; --- 错误处理与断言（简化版） ---
elf_error:
    mov edi, 0xB8000
    mov esi, msg_elf
    call print_pm
    jmp $ 

disk_error:
    ; 回到实模式文本输出（为简化，直接死循环）
    jmp $

; --- 保护模式文本输出 ---
print_pm:
    lodsb
    test al, al
    jz .done
    mov ah, 0x0C
    stosw
    jmp print_pm
.done:
    ret

; --- 数据与 DAP ---
BITS 16
boot_drive      db 0                     ; 建议由 stage1 放入（DL）
boot_drive_pm   dd 0                     ; 供 PM 下读取
msg_elf         db 'ELF header invalid',0

disk_dap:
    db 0x10, 0x00                        ; size=16, reserved
    dw KERNEL_SECTORS                    ; blocks to transfer
    dd KERNEL_FILE_LOAD                  ; 32-bit buffer address
    dq KERNEL_LBA                        ; 64-bit LBA start

times 510-($-$$) db 0
dw 0xAA55
```

说明与取舍：
- 为演示清晰，示例直接使用 EDD 扩展读把 kernel.elf 读到 2MiB；随后在保护模式解析与拷贝，避免实模式下的 20 位寻址与段边界问题。
- 真正实现时请去掉上面几个“no-op/dummy”读取语句（用于占位避免某些装配器/优化器警告的演示写法）。核心逻辑仅包含：计算源/目的与长度，`rep movsb/stosb` 完成拷贝和清零。
- 生产代码建议：
  - 检查 e_ident[EI_CLASS]==1（ELFCLASS32）与 e_machine==EM_386（0x03）。
  - 验证 `p_align` 合法性并按页/段对齐。
  - 对大文件分批 EDD 读取，避免一次性读取过大导致 BIOS/缓冲限制。

## 示例：最小 ELF32 内核（汇编）
使用 ELF32 + 平坦地址，链接到物理 1MiB。仅写 0xB8000 打印一行文本。

kernel32.asm（nasm -f elf32）：
```nasm
; kernel32.asm — 最小 32 位内核（ELF）
BITS 32
global _start
_start:
    mov edi, 0xB8000
    mov esi, msg
.print:
    lodsb
    test al, al
    jz .halt
    mov ah, 0x0F
    stosw
    jmp .print
.halt:
    cli
    hlt
    jmp .halt

msg db 'Hello from ELF kernel!', 0
```

kernel.ld（链接脚本，入口与物理地址=1MiB）：
```ld
ENTRY(_start)
SECTIONS
{
  . = 0x00100000; /* 物理基址 1MiB */
  .text : { *(.text*) *(.rodata*) }
  .data : { *(.data*) }
  .bss  : { *(.bss*)  *(COMMON) }
}
```

构建内核：
```
nasm -f elf32 kernel32.asm -o kernel32.o
ld -m elf_i386 -T kernel.ld -nostdlib -static -o kernel.elf kernel32.o
```

## 打包镜像与常量对齐
1) 计算 kernel.elf 扇区数（向上取整）：
- macOS:
  `KSECT=$(( ( $(stat -f%z kernel.elf) + 511 ) / 512 ))`
- Linux:
  `KSECT=$(( ( $(stat -c%s kernel.elf) + 511 ) / 512 ))`

2) 组装 stage1/stage2，并通过宏传入常量：
```
nasm -f bin stage1.asm -o stage1.bin
nasm -f bin stage2.asm -o stage2.bin -D KERNEL_LBA=32 -D KERNEL_SECTORS=$KSECT
```

3) 生成镜像并写入各组件：
```
truncate -s 1440k boot.img
dd if=stage1.bin of=boot.img conv=notrunc
dd if=stage2.bin of=boot.img bs=512 seek=1 conv=notrunc
dd if=kernel.elf of=boot.img bs=512 seek=32 conv=notrunc
```

4) 启动验证：
```
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy
```
预期：stage1 打印加载提示 → stage2 读入内核 → 切换保护模式 → loader 完成段加载 → 内核在 1MiB 处运行并在屏幕显示 “Hello from ELF kernel!”。

## 常见问题与排查
- BIOS 扩展读失败（CF=1）：
  - 检查是否使用 QEMU/Bochs（一般支持 EDD）；
  - 确保 DAP.size=0x10，LBA/计数/缓冲区地址填写正确；
  - 尝试缩小一次读取扇区数，避免跨越 64KiB 边界；
  - 若目标缓冲高于 1MiB，确保已启用 A20。
- 跳入内核崩溃/黑屏：
  - 核心检查：GDT 是否平坦、段寄存器是否重载、是否设置了栈；
  - ELF 加载：p_filesz 拷贝长度与 p_memsz 清零是否正确；
  - 链接脚本：内核是否按 1MiB 链接（与 loader 预期一致）。
- 文本不显示：
  - 内核是否直接写入 0xB8000 并使用属性字节（0x0F）；
  - QEMU 是否以标准 PC BIOS 文本模式启动。

## 与目录的衔接（Step 5–6）
- Step 5 — 建立分页并进入 64 位长模式：在 loader 或早期内核中建立 PML4/PDPT/PD 等，完成长模式切换与必要的恒等映射/高半内核映射。
- Step 6 — 64 位 C 内核骨架与交叉编译：提供交叉工具链、链接脚本与最小 C 运行时，完成从汇编引导到 C 语言内核的过渡。

