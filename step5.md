# 从零实现操作系统：Step 5 — 建立分页并进入 64 位长模式

所属章节：第一章「引导与进入内核」（Step 1–6）

本步骤在 Step 4 的基础上，扩展 stage2 的职责：在完成 ELF 加载后，由 stage2（或早期内核）构建最小的四级页表（使用 2MiB 大页做恒等映射），依次启用 PAE、LME 和分页位，切换到 64 位长模式，并在长模式下打印验证信息。Step 6 将在此基础上切换到 64 位 C 内核。

## 目标与验收标准
- 构建四级页表：PML4 → PDPT → PD（使用 2MiB 大页 PS=1）实现“低端内存恒等映射（identity map）”。
- 启用长模式：CR4.PAE=1，IA32_EFER.LME=1，CR0.PG=1，并使用含 L 位的 64 位代码段进行远跳转进入长模式。
- 在 BITS 64 代码中直接写入 0xB8000 文本显存，打印“Now in 64-bit Long Mode!”。
- 暂不引入高半内核映射（可选在后续引入）。

## 设计与地址规划
- 页表放置（示例，需确保与内核与缓冲区不冲突）：
  - `PT_BASE = 0x00300000`（示例 scratch 区，位于 3MiB）
  - `PML4 = PT_BASE + 0x0000`
  - `PDPT = PT_BASE + 0x1000`
  - `PD0  = PT_BASE + 0x2000`（映射低 1GiB，512×2MiB）
- 恒等映射范围：示例映射 [0, 1GiB)，足够覆盖 1MiB 内核以及常用内存。
- GDT：需包含 64 位代码段（L=1，D=0）与数据段。

提示：真实系统应基于 E820 内存地图选择安全的物理页来放置页表（见后续“内存探测”章节）。此处为演示，使用固定物理地址并假设无冲突。

## 切换流程（总览）
1) 构建并清零 PML4/PDPT/PD；使用 2MiB 大页填充 PD0，实现 [0,1GiB) 的恒等映射。
2) 加载 CR3=PML4。
3) 置位 CR4.PAE。
4) 置位 IA32_EFER（MSR 0xC0000080）的 LME 位（bit 8）。
5) 置位 CR0.PG，同时保持 CR0.PE=1。
6) 以 64 位代码段选择子做远跳，进入 BITS 64 代码段；重载数据段（尽管长模式下分段基本失效）。

## 示例代码片段（嵌入 stage2 的 32 位部分）
以下片段展示“构建页表 + 打开长模式”的最小实现。假设你已完成 Step 4 的 ELF 加载逻辑。

```nasm
; ===== 32 位：构建页表并进入长模式 =====
BITS 32

%define PT_BASE       0x00300000
%define PML4          (PT_BASE + 0x0000)
%define PDPT          (PT_BASE + 0x1000)
%define PD0           (PT_BASE + 0x2000)

%define PAGE_P        1
%define PAGE_W        2
%define PAGE_PS       (1 << 7)         ; PDE 大页（2MiB）

; 1) 清零三张表（每张 4KiB = 0x1000）
    mov edi, PT_BASE
    mov ecx, (0x1000*3)/4
    xor eax, eax
    rep stosd

; 2) 建立 PML4[0] -> PDPT
    mov eax, PDPT | PAGE_P | PAGE_W
    mov [PML4 + 0], eax
    mov dword [PML4 + 4], 0           ; 64 位表项高 32 位清零

; 3) 建立 PDPT[0] -> PD0
    mov eax, PD0  | PAGE_P | PAGE_W
    mov [PDPT + 0], eax
    mov dword [PDPT + 4], 0

; 4) 使用 2MiB 大页填充 PD0（映射 [0,1GiB) 为恒等映射）
    mov edi, PD0
    xor eax, eax                      ; 累加物理地址基址
    mov ecx, 512
.fill_pd:
    mov ebx, eax
    or  ebx, PAGE_P | PAGE_W | PAGE_PS
    mov [edi + 0], ebx                ; 低 32 位：基址低 + 标志
    mov dword [edi + 4], 0            ; 高 32 位清零（需 <4GiB）
    add eax, 0x200000                 ; 下一个 2MiB 大页
    add edi, 8                        ; 下一个 PDE（8 字节）
    loop .fill_pd

; 5) 加载 CR3 = PML4
    mov eax, PML4
    mov cr3, eax

; 6) 打开 PAE（CR4.PAE=1）
    mov eax, cr4
    or  eax, (1 << 5)
    mov cr4, eax

; 7) 打开 LME（IA32_EFER.LME=1, MSR=0xC0000080）
    mov ecx, 0xC0000080
    rdmsr
    or  eax, (1 << 8)
    wrmsr

; 8) 打开分页（CR0.PG=1），保持 PE=1
    mov eax, cr0
    or  eax, (1 << 31)
    mov cr0, eax

; 9) 远跳转到 64 位代码段（GDT 必须包含 64 位代码段）
    jmp 0x08:long_mode_entry

; ===== GDT：包含 64 位代码段与数据段 =====
gdt64_start:
    dq 0x0000000000000000
    dq 0x00AF9A000000FFFF      ; 64 位代码段：L=1, D=0, G=1
    dq 0x00AF92000000FFFF      ; 64 位数据段
gdt64_end:
gdt64_desc:
    dw gdt64_end - gdt64_start - 1
    dd gdt64_start

; 在切换前加载 gdt64_desc（未示于此片段，可在进入本流程前执行 lgdt）
```

## 长模式验证（BITS 64）
```nasm
; ===== 64 位：打印验证信息到 0xB8000 =====
BITS 64
long_mode_entry:
    mov ax, 0x10                ; 数据段选择子
    mov ds, ax
    mov es, ax
    mov ss, ax

    mov rdi, 0xB8000
    mov rsi, msg64
.print:
    lodsb
    test al, al
    jz .halt
    mov ah, 0x0F
    stosw
    jmp .print
.halt:
    hlt
    jmp .halt

msg64 db "Now in 64-bit Long Mode!", 0
```

注意：长模式下仍可直接写入 0xB8000（恒等映射生效）。后续进入 64 位 C 内核后可封装更友好的控制台输出。

## 构建与运行（承接 Step 4）
- 将上述“页表 + 长模式”代码并入你的 stage2，保证在完成 ELF 加载后执行切换并跳入 `long_mode_entry`（或直接跳入 64 位内核入口，见 Step 6）。
- 重新生成镜像并用 QEMU 启动：
```
qemu-system-x86_64 -drive file=boot.img,format=raw,if=floppy
```
预期：出现“Now in 64-bit Long Mode!” 文本。

## 常见问题与排查
- 跳转后黑屏/Triple Fault：
  - GDT 是否包含 64 位代码段（L=1, D=0），并在跳转前 `lgdt`？
  - 是否按顺序设置了 CR4.PAE、EFER.LME、CR0.PG？
  - CR3 是否指向有效的 PML4，页表是否正确清零与填充？
- 无法写显存：确认已对 [0,1GiB) 建立恒等映射，并且使用了 2MiB 大页（PS=1）。
- 非法指令（wrmsr/rdmsr）：需在 Ring 0 执行；确保未在用户态执行这些指令。

## 与目录的衔接（Step 6）
- 在本步验证长模式后，下一步将提供 64 位 C 内核骨架与交叉编译/链接脚本，并演示从 stage2 跳入 64 位内核入口。

