# 从零实现操作系统：Step 3 — 两阶段引导器：BIOS 读扇区并加载二阶段

所属章节：第一章「引导与进入内核」（Step 1–6）

本步骤将 Step 2 的“进入保护模式”重构为二阶段引导流程：
- 第一阶段（stage1，512B，MBR/引导扇区）保持在 16 位实模式，使用 BIOS 磁盘中断读取若干扇区，将“二阶段加载器（stage2）”搬入内存；
- 第二阶段（stage2）在更充裕的空间内完成启用 A20、建立 GDT、切换到 32 位保护模式，并打印验证信息。后续 Step 4 将在 stage2 中解析 ELF 内核并跳转。

为什么要拆分：受 512 字节限制与 BIOS 调用仅能在实模式使用的约束，拆分后既保留了稳定的读盘能力，又为更复杂的加载逻辑和长模式切换（Step 5）留足空间与清晰边界。

## 目标与验收标准
- stage1：保留在 512B 内，使用 BIOS INT 13h 读取从 LBA=1 开始的若干扇区到内存 0x0000:0x8000，并跳转到此处执行。
- stage2：在 0x8000 处运行，启用 A20、建立最小 GDT、切换到 32 位保护模式，并写显存 0xB8000 打印成功信息。
- 镜像布局明确：LBA0=stage1，LBA1..N=stage2。

## 磁盘与地址规划
- 本步骤沿用 1.44MB 软盘镜像（QEMU `if=floppy`），使用 CHS 方式读盘，几何参数：80 柱面 × 2 磁头 × 18 扇区/道。
- stage2 起始扇区：Cylinder=0, Head=0, Sector=2（即 LBA=1）。
- 一次读扇区数：示例读取 16 个扇区（8KiB），便于不跨越首道，减少示例复杂度。
- stage2 加载地址：实模式 `ES:BX = 0x0000:0x8000`（线性地址 0x8000）。
- stage2 组装为 `ORG 0x8000`，以便 GDT 基址等绝对地址正确。

提示：若需要更大 stage2，可改为循环按道读取，或使用 INT 13h 扩展读（AH=0x42，LBA 模式）。这将在后续扩展中给出建议。

## stage1.asm（实模式，读取 stage2 并跳转）
```nasm
; stage1.asm — 512B 一阶段引导：读盘并跳转到 stage2
BITS 16
ORG 0x7C00

%define STAGE2_LOAD_SEG 0x0000
%define STAGE2_LOAD_OFS 0x8000     ; 0x0000:0x8000 = 0x00008000
%define STAGE2_SECTORS  16         ; 示例：读取 16 个扇区（8KiB）

start:
    cli
    xor ax, ax
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov sp, 0x7C00

    mov [boot_drive], dl           ; BIOS 传入的启动盘号（0x00=fd0, 0x80=hd0）

    ; 打印加载提示
    mov si, msg_loading
    call print

    ; 设置目标缓冲区 ES:BX
    mov ax, STAGE2_LOAD_SEG
    mov es, ax
    mov bx, STAGE2_LOAD_OFS

    ; CHS：从 (C=0, H=0, S=2) 开始读取 STAGE2_SECTORS 个扇区
    mov ah, 0x02                    ; 读扇区
    mov al, STAGE2_SECTORS          ; 扇区数（<= 18，避免跨道演示简单）
    mov ch, 0x00                    ; 柱面 0
    mov dh, 0x00                    ; 磁头 0
    mov cl, 0x02                    ; 扇区号从 1 开始，这里=2
    mov dl, [boot_drive]            ; 启动盘号
    int 0x13
    jc  disk_error

    ; 跳转到 stage2（使用远跳可选，这里近跳 + 保持 CS 不变也可）
    jmp STAGE2_LOAD_SEG:STAGE2_LOAD_OFS

disk_error:
    mov si, msg_disk_err
    call print
hang:
    cli
    hlt
    jmp hang

; --- 文本输出：BIOS int 10h, AH=0x0E ---
print:
    mov ah, 0x0E
.next:
    lodsb
    test al, al
    jz .done
    int 0x10
    jmp .next
.done:
    ret

boot_drive db 0
msg_loading db "Stage1: Loading Stage2...", 0x0D, 0x0A, 0
msg_disk_err db "Disk read error!", 0x0D, 0x0A, 0

times 510-($-$$) db 0
dw 0xAA55
```

注意：示例一次读取 16 个扇区，确保你的 stage2.bin 大小 ≤ 16×512=8192 字节。若更大，请增大 `STAGE2_SECTORS` 或实现跨道读取（或改用 Int13h 扩展读）。

## stage2.asm（启用 A20、GDT、进入保护模式并打印）
```nasm
; stage2.asm — 二阶段加载器：A20 + GDT + 保护模式 + VGA 输出
BITS 16
ORG 0x8000

start:
    cli
    call enable_a20
    lgdt [gdt_desc]

    mov eax, cr0
    or  eax, 1                    ; 置位 PE
    mov cr0, eax
    jmp 0x08:pm_entry             ; 远跳转加载 CS

; --- 启用 A20（端口 0x92 快速方式） ---
enable_a20:
    in   al, 0x92
    or   al, 0000_0010b
    out  0x92, al
    ret

; --- GDT：空/代码/数据，平坦 4GiB，粒度 4KiB ---
gdt_start:
    dq 0x0000000000000000
    dq 0x00CF9A000000FFFF         ; 代码段
    dq 0x00CF92000000FFFF         ; 数据段
gdt_end:

gdt_desc:
    dw gdt_end - gdt_start - 1
    dd gdt_start                  ; 绝对物理地址（依赖 ORG 0x8000）

; --- 进入保护模式后的代码 ---
BITS 32
pm_entry:
    mov ax, 0x10                  ; 数据段选择子
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax
    mov ss, ax
    mov esp, 0x9FC00              ; 临时栈（低于 1MiB）

    mov edi, 0xB8000
    mov esi, msg_pm
.print:
    lodsb
    test al, al
    jz .done
    mov ah, 0x0F
    stosw
    jmp .print
.done:
    cli
.halt:
    hlt
    jmp .halt

msg_pm db "Stage2: Now in 32-bit Protected Mode!", 0
```

说明：本文件基本复用了 Step 2 的切换逻辑，仅将 `ORG` 调整为 `0x8000`，作为被 stage1 搬运到内存后的执行起点。

## 构建与运行
1) 生成二进制：
```
nasm -f bin stage1.asm -o stage1.bin
nasm -f bin stage2.asm -o stage2.bin
```

2) 组装镜像（1.44MB 软盘）：
```
truncate -s 1440k boot.img
dd if=stage1.bin of=boot.img conv=notrunc
dd if=stage2.bin of=boot.img bs=512 seek=1 conv=notrunc
```

3) 启动验证：
```
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy
```

你应先看到 “Stage1: Loading Stage2...”，随后进入保护模式并在文本模式屏幕显示 “Stage2: Now in 32-bit Protected Mode!”。

校验点：
- 若 stage2.bin 大于 `STAGE2_SECTORS*512`，需增大常量或采用分批读取；
- 修改 `STAGE2_LOAD_SEG/OFS` 时，需同步更新 stage2.asm 的 `ORG` 与跳转地址。

## 常见问题与排查
- 读盘失败（卡死或打印 Disk read error）：
  - 检查 `DL` 是否为 BIOS 传入值（已存入 `boot_drive`）；
  - 确认使用 `if=floppy` 启动，且 `seek=1` 正确写入了 stage2；
  - 确认一次读取扇区数未超过 18（单道限制）。
- 跳转后崩溃：
  - `ES:BX` 与 stage2 的 `ORG` 是否一致（0x0000:0x8000）；
  - stage2 中 GDT 基址是否依赖了正确的 ORG；
  - 是否完成了远跳转加载新的 CS 后再进入 32 位代码。
- 屏幕无输出：
  - 检查 `print` 例程与字符串是否以 0 结尾；
  - 保护模式输出是否写入了 0xB8000，属性字节是否正确（0x0F）。

## 与目录的衔接（Step 4–6）
- Step 4 — 二阶段加载器：解析 ELF 内核并跳转（在 stage2 中实现读取更多扇区 + 简易 ELF 加载器）。
- Step 5 — 建立分页并进入 64 位长模式（在 stage2 或早期内核中完成页表与长模式切换）。
- Step 6 — 64 位 C 内核骨架与交叉编译/链接脚本（完成从汇编引导到 C 内核的过渡）。

