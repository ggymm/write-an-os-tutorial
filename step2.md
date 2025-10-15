# 从零实现操作系统：Step 2 — 启用 A20、建立 GDT 并切换到保护模式

所属章节：第一章「引导与进入内核」（Step 1–6）

本步骤在 Step 1 的最小引导基础上，完成三件事：启用 A20 线、建立最小 GDT、切换到 32 位保护模式，并通过直接写 VGA 显存完成可视化验证。其产物将作为后续“两阶段引导器”和“解析 ELF 内核”的基线。

## 目标与验收标准
- 启用 A20（可访问 1MiB 以上内存）。
- 建立最小 GDT：空描述符/代码段/数据段，平坦 4GiB。
- 设置 CR0.PE 并远跳转进入 32 位保护模式，正确重载数据段与栈。
- 在保护模式下直接写 0xB8000 文本显存，打印验证信息。
- 保持单扇区（512B）的一阶段引导范式；若空间紧张，优先精简字符串，二阶段将在 Step 3 承接更大逻辑。

## 知识要点
- A20 线：默认关闭会产生 1MiB 环回；常用“端口 0x92 快速 A20”启用，必要时可在后续补充 8042 键盘控制器路径。
- GDT：本步采用平坦模型（base=0, limit=4GiB-1，粒度 4KiB），仅建立 32 位 Ring0 代码段与数据段。
- 切换流程：`cli → A20 → lgdt → cr0.PE=1 → 远跳转`；进入保护模式后需重载段寄存器并设置栈。
- 显存输出：文本模式 0xB8000，每字符两字节（字符+属性），便于无 BIOS 中断情况下验证。

## 实现步骤
1) 启用 A20（端口 0x92）。
2) 定义 GDT 与 GDTR（依赖 `ORG 0x7C00` 的绝对地址）。
3) 置位 `CR0.PE` 并使用“远跳”刷新流水线与 CS。
4) 在 32 位下重载段寄存器、设置栈并写显存输出字符串。

## 最小示例（可直接替换 boot.asm 内容）
```nasm
; Step 2: A20 + GDT + Protected Mode + VGA 输出
BITS 16
ORG 0x7C00

start:
    cli
    call enable_a20
    lgdt [gdt_desc]

    mov eax, cr0
    or  eax, 1                  ; 置位 PE 位
    mov cr0, eax
    jmp 0x08:protected_entry    ; 远跳转，刷新流水线并加载 CS

; --- 启用 A20：端口 0x92（在 QEMU/Bochs 上可用） ---
enable_a20:
    in   al, 0x92
    or   al, 0000_0010b         ; 置位 bit1
    out  0x92, al
    ret

; --- GDT：空/代码/数据，平坦 4GiB，32 位，粒度 4KiB ---
gdt_start:
    dq 0x0000000000000000       ; 空描述符
    dq 0x00CF9A000000FFFF       ; 代码段：base=0, limit=4GiB-1, 可执行/可读
    dq 0x00CF92000000FFFF       ; 数据段：base=0, limit=4GiB-1, 可读写
gdt_end:

gdt_desc:
    dw gdt_end - gdt_start - 1
    dd gdt_start                ; 绝对物理地址（依赖 ORG 0x7C00）

; --- 进入保护模式后的代码 ---
BITS 32
protected_entry:
    mov ax, 0x10                ; 数据段选择子（GDT 第 3 项）
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax
    mov ss, ax
    mov esp, 0x9FC00            ; 简单设置一个栈（低于 1MiB）

    ; 直接写文本模式显存 0xB8000：每字符两字节（字符 + 属性）
    mov edi, 0xB8000
    mov esi, msg_pm
.print:
    lodsb
    test al, al
    jz .done
    mov ah, 0x0F                ; 白字黑底
    stosw
    jmp .print
.done:
    cli
.halt:
    hlt
    jmp .halt

msg_pm db "Now in 32-bit Protected Mode!", 0

; --- 引导扇区尾部签名 ---
times 510-($-$$) db 0
dw 0xAA55
```

## 构建与运行
- `nasm -f bin boot.asm -o boot.bin`
- `truncate -s 1440k boot.img && dd if=boot.bin of=boot.img conv=notrunc`
- `qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy`

屏幕应显示“Now in 32-bit Protected Mode!”（白字黑底）。若二进制超出 512 字节，请精简字符串与注释；若仍超出，将在 Step 3 引入二阶段加载器承接更多逻辑。

## 常见问题与排查
- 黑屏/卡死：检查 `ORG 0x7C00`、`dw 0xAA55` 是否位于 510–511 字节；确认 `conv=notrunc`。
- 无法进入保护模式：是否执行了远跳转；GDT 地址是否正确（依赖 ORG）。
- 进入后异常：是否重载了 DS/ES/FS/GS/SS；是否设置了可用的栈。
- 输出异常：确认写入地址 0xB8000、属性字节（0x0F）。

## 与目录的衔接（Step 3–6）
- Step 3 两阶段引导器：保留本步的一阶段仅做“进入保护模式 + 读盘”，使用 BIOS 中断读取多个扇区，将更大的二阶段加载到内存并跳转。
- Step 4 二阶段加载器：在受控环境中解析 ELF 内核映像（支持段加载与重定位），再跳转到内核入口。
- Step 5 建立分页并进入 64 位长模式：以 identity map + 高半内核为目标，完成长模式切换。
- Step 6 64 位 C 内核骨架：引入交叉编译器与链接脚本，提供可编译运行的最小 64 位内核。
