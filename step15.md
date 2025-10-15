# 从零实现操作系统：Step 15 — 块设备驱动：ATA PIO 到 AHCI（SATA）

所属章节：第三章「设备与存储」（Step 13–16）

## 本步骤目标与验收标准
在完成字符设备驱动（串口、键盘）后，本步骤将实现块设备驱动，建立操作系统访问持久化存储（硬盘）的能力。我们将从最简单的 ATA PIO 模式开始，逐步理解磁盘 I/O 的核心概念，并为后续文件系统（Step 16）提供统一的块设备接口。

具体目标：
- 实现 ATA PIO（Programmed I/O）模式的主硬盘（Primary Master）驱动。
- 支持 LBA28 寻址（最大 128GB），读取/写入扇区（512 字节）。
- 建立块设备抽象层：定义统一的 `block_device_t` 接口（read/write/ioctl）。
- 实现设备识别（IDENTIFY DEVICE 命令），读取硬盘容量、型号等信息。
- 在 QEMU 中验证：创建虚拟硬盘，读取/写入扇区，验证数据一致性。
- （可选）了解 AHCI（高级主机控制器接口）架构，为现代 SATA 驱动做准备。

## 为什么从 ATA PIO 开始
- **简单直观**：PIO 模式通过端口 I/O 直接读写数据，无需复杂的 DMA 或中断处理。
- **广泛兼容**：所有 x86 模拟器（QEMU、Bochs、VirtualBox）都支持传统 ATA 接口。
- **教学友好**：理解 PIO 后，更容易掌握 DMA、中断驱动 I/O 与 AHCI 的高级特性。
- **渐进式学习**：本步骤提供 PIO 完整实现，并介绍 AHCI 架构，供进阶扩展。

## 知识要点
### ATA/IDE 接口架构
ATA（Advanced Technology Attachment）是 IBM PC 兼容机的标准硬盘接口。一个 ATA 控制器有两个通道（Primary/Secondary），每个通道可连接两个设备（Master/Slave），共 4 个设备。

通道与端口基址：
| 通道 | 设备 | 端口基址（命令） | 端口基址（控制） |
|------|------|------------------|------------------|
| Primary | Master/Slave | 0x1F0–0x1F7 | 0x3F6 |
| Secondary | Master/Slave | 0x170–0x177 | 0x376 |

本步骤实现 Primary Master（主通道主设备），对应端口 0x1F0。

### ATA 寄存器（Primary 通道）
| 端口 | 读操作 | 写操作 |
|------|--------|--------|
| 0x1F0 | 数据寄存器（16 位） | 数据寄存器（16 位） |
| 0x1F1 | 错误寄存器（Error） | 特性寄存器（Features） |
| 0x1F2 | 扇区计数寄存器 | 扇区计数寄存器 |
| 0x1F3 | LBA 低字节（LBA 0-7） | LBA 低字节（LBA 0-7） |
| 0x1F4 | LBA 中字节（LBA 8-15） | LBA 中字节（LBA 8-15） |
| 0x1F5 | LBA 高字节（LBA 16-23） | LBA 高字节（LBA 16-23） |
| 0x1F6 | 驱动器/磁头寄存器 | 驱动器/磁头寄存器 |
| 0x1F7 | 状态寄存器（Status） | 命令寄存器（Command） |
| 0x3F6 | 备用状态寄存器 | 设备控制寄存器 |

### 状态寄存器（端口 0x1F7 读）
```
Bit 7 (BSY):   忙标志（1=设备忙，0=空闲）
Bit 6 (DRDY):  设备就绪（1=就绪，0=未就绪）
Bit 5 (DF):    设备故障
Bit 4 (SRV):   服务请求
Bit 3 (DRQ):   数据请求（1=可传输数据，0=无数据）
Bit 0 (ERR):   错误标志（1=发生错误，检查错误寄存器）
```

操作前必须等待：`BSY=0 且 DRDY=1`（设备空闲且就绪）
数据传输前必须等待：`DRQ=1`（数据就绪）

### LBA28 寻址
LBA（Logical Block Addressing）将磁盘视为线性扇区数组（从 0 开始编号）。LBA28 使用 28 位地址，最大支持 2^28 个扇区（128GB，假设 512 字节/扇区）。

驱动器/磁头寄存器（端口 0x1F6）格式：
```
Bit 7-5:  固定为 0b111（必须设置）
Bit 6:    LBA 模式（1=LBA，0=CHS）
Bit 5:    固定为 1
Bit 4:    驱动器选择（0=Master，1=Slave）
Bit 3-0:  LBA 地址的第 24-27 位
```

示例：读取 Master 驱动器 LBA=0x12345：
- 端口 0x1F3 = 0x45（LBA 0-7）
- 端口 0x1F4 = 0x23（LBA 8-15）
- 端口 0x1F5 = 0x01（LBA 16-23）
- 端口 0x1F6 = 0xE1（0b11100001 = LBA 模式 + Master + LBA[27:24]=0001）

### ATA 命令
常用命令（写入端口 0x1F7）：
- 0xEC：IDENTIFY DEVICE（识别设备，返回 512 字节设备信息）
- 0x20：READ SECTORS（读扇区，PIO 模式）
- 0x30：WRITE SECTORS（写扇区，PIO 模式）
- 0xE7：FLUSH CACHE（刷新缓存）

### AHCI（高级主机控制器接口）
AHCI 是现代 SATA 设备的标准接口，支持：
- **本地命令队列（NCQ）**：并发处理多个命令，提升性能。
- **热插拔**：支持设备动态连接/断开。
- **高级电源管理**：自动休眠、唤醒。

AHCI 通过内存映射 I/O（MMIO）访问控制器，使用命令列表/FIS（帧信息结构）通信。本步骤重点介绍 PIO，AHCI 留作进阶扩展。

## 实现步骤
### 1. 定义块设备接口（C 头文件）
kernel/include/ata.h：
```c
// ata.h — ATA/IDE 块设备驱动接口
#ifndef ATA_H
#define ATA_H

#include <stdint.h>
#include <stdbool.h>

// ATA 端口定义（Primary 通道）
#define ATA_PRIMARY_IO      0x1F0
#define ATA_PRIMARY_CTRL    0x3F6

// ATA 寄存器偏移
#define ATA_REG_DATA        0
#define ATA_REG_ERROR       1
#define ATA_REG_FEATURES    1
#define ATA_REG_SECCOUNT    2
#define ATA_REG_LBA_LO      3
#define ATA_REG_LBA_MID     4
#define ATA_REG_LBA_HI      5
#define ATA_REG_DRIVE       6
#define ATA_REG_STATUS      7
#define ATA_REG_COMMAND     7

// 状态寄存器位
#define ATA_SR_BSY          0x80  // 忙
#define ATA_SR_DRDY         0x40  // 设备就绪
#define ATA_SR_DF           0x20  // 设备故障
#define ATA_SR_DRQ          0x08  // 数据请求
#define ATA_SR_ERR          0x01  // 错误

// ATA 命令
#define ATA_CMD_READ_PIO    0x20
#define ATA_CMD_WRITE_PIO   0x30
#define ATA_CMD_IDENTIFY    0xEC
#define ATA_CMD_FLUSH       0xE7

// 设备信息结构（IDENTIFY DEVICE 返回）
typedef struct {
    uint16_t flags;
    uint16_t unused1[9];
    char serial[20];         // 序列号（字节交换）
    uint16_t unused2[3];
    char firmware[8];        // 固件版本
    char model[40];          // 型号
    uint16_t sectors_per_int;
    uint16_t unused3;
    uint32_t capabilities;
    uint16_t unused4[9];
    uint32_t lba28_sectors;  // LBA28 模式最大扇区数
    uint16_t unused5[38];
    uint64_t lba48_sectors;  // LBA48 模式最大扇区数
    uint16_t unused6[152];
} __attribute__((packed)) ata_identify_t;

// 初始化 ATA 驱动（Primary Master）
bool ata_init(void);

// 读取扇区（LBA28，512 字节/扇区）
bool ata_read_sectors(uint32_t lba, uint8_t count, void* buffer);

// 写入扇区（LBA28）
bool ata_write_sectors(uint32_t lba, uint8_t count, const void* buffer);

// 刷新缓存
void ata_flush(void);

// 获取设备容量（扇区数）
uint32_t ata_get_sector_count(void);

#endif // ATA_H
```

### 2. 实现 ATA 驱动核心功能
kernel/drivers/ata.c：
```c
// ata.c — ATA PIO 模式驱动实现
#include "ata.h"
#include "log.h"
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

// 端口 I/O
static inline void outb(uint16_t port, uint8_t val) {
    __asm__ volatile("outb %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint8_t inb(uint16_t port) {
    uint8_t ret;
    __asm__ volatile("inb %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

static inline void outw(uint16_t port, uint16_t val) {
    __asm__ volatile("outw %0, %1" : : "a"(val), "Nd"(port));
}

static inline uint16_t inw(uint16_t port) {
    uint16_t ret;
    __asm__ volatile("inw %1, %0" : "=a"(ret) : "Nd"(port));
    return ret;
}

// 延迟 400ns（读取备用状态寄存器 4 次）
static void ata_io_wait(uint16_t ctrl_port) {
    for (int i = 0; i < 4; i++) {
        inb(ctrl_port);
    }
}

// 等待设备就绪（BSY=0, DRDY=1）
static bool ata_wait_ready(uint16_t io_base) {
    uint8_t status;
    int timeout = 10000;

    while (timeout--) {
        status = inb(io_base + ATA_REG_STATUS);
        if (!(status & ATA_SR_BSY) && (status & ATA_SR_DRDY)) {
            return true;
        }
    }

    log_error("ATA wait ready timeout (status=0x%x)", status);
    return false;
}

// 等待数据就绪（DRQ=1）
static bool ata_wait_drq(uint16_t io_base) {
    uint8_t status;
    int timeout = 10000;

    while (timeout--) {
        status = inb(io_base + ATA_REG_STATUS);
        if (status & ATA_SR_DRQ) {
            return true;
        }
        if (status & ATA_SR_ERR) {
            log_error("ATA error flag set (error=0x%x)", inb(io_base + ATA_REG_ERROR));
            return false;
        }
    }

    log_error("ATA wait DRQ timeout");
    return false;
}

// 设备信息（全局缓存）
static ata_identify_t device_info;
static bool device_present = false;

// 字符串字节交换（ATA 设备信息字符串格式）
static void swap_string(char* str, int len) {
    for (int i = 0; i < len; i += 2) {
        char tmp = str[i];
        str[i] = str[i + 1];
        str[i + 1] = tmp;
    }
}

// 初始化 ATA 驱动
bool ata_init(void) {
    uint16_t io_base = ATA_PRIMARY_IO;
    uint16_t ctrl_port = ATA_PRIMARY_CTRL;

    // 选择 Master 驱动器（0xA0 = 1010 0000 = LBA 模式 + Master）
    outb(io_base + ATA_REG_DRIVE, 0xA0);
    ata_io_wait(ctrl_port);

    // 发送 IDENTIFY 命令
    outb(io_base + ATA_REG_COMMAND, ATA_CMD_IDENTIFY);
    ata_io_wait(ctrl_port);

    // 检查设备是否存在
    uint8_t status = inb(io_base + ATA_REG_STATUS);
    if (status == 0) {
        log_warn("ATA: No device detected on Primary Master");
        return false;
    }

    // 等待数据就绪
    if (!ata_wait_drq(io_base)) {
        return false;
    }

    // 读取 512 字节设备信息
    uint16_t* buffer = (uint16_t*)&device_info;
    for (int i = 0; i < 256; i++) {
        buffer[i] = inw(io_base + ATA_REG_DATA);
    }

    // 处理字符串（字节交换并去除尾部空格）
    swap_string(device_info.serial, 20);
    swap_string(device_info.firmware, 8);
    swap_string(device_info.model, 40);

    device_present = true;

    log_info("ATA device detected:");
    log_info("  Model: %.40s", device_info.model);
    log_info("  Firmware: %.8s", device_info.firmware);
    log_info("  Serial: %.20s", device_info.serial);
    log_info("  Sectors (LBA28): %d (%d MB)",
             device_info.lba28_sectors,
             device_info.lba28_sectors / 2048);

    return true;
}

// 读取扇区（LBA28）
bool ata_read_sectors(uint32_t lba, uint8_t count, void* buffer) {
    if (!device_present) return false;

    uint16_t io_base = ATA_PRIMARY_IO;
    uint16_t ctrl_port = ATA_PRIMARY_CTRL;

    // 等待设备就绪
    if (!ata_wait_ready(io_base)) return false;

    // 选择驱动器并设置 LBA 高 4 位
    outb(io_base + ATA_REG_DRIVE, 0xE0 | ((lba >> 24) & 0x0F));

    // 设置扇区计数与 LBA 地址
    outb(io_base + ATA_REG_SECCOUNT, count);
    outb(io_base + ATA_REG_LBA_LO, lba & 0xFF);
    outb(io_base + ATA_REG_LBA_MID, (lba >> 8) & 0xFF);
    outb(io_base + ATA_REG_LBA_HI, (lba >> 16) & 0xFF);

    // 发送读命令
    outb(io_base + ATA_REG_COMMAND, ATA_CMD_READ_PIO);

    uint16_t* buf = (uint16_t*)buffer;
    for (int sector = 0; sector < count; sector++) {
        // 等待数据就绪
        if (!ata_wait_drq(io_base)) return false;

        // 读取 512 字节（256 个 16 位字）
        for (int i = 0; i < 256; i++) {
            buf[sector * 256 + i] = inw(io_base + ATA_REG_DATA);
        }

        ata_io_wait(ctrl_port);
    }

    return true;
}

// 写入扇区（LBA28）
bool ata_write_sectors(uint32_t lba, uint8_t count, const void* buffer) {
    if (!device_present) return false;

    uint16_t io_base = ATA_PRIMARY_IO;
    uint16_t ctrl_port = ATA_PRIMARY_CTRL;

    // 等待设备就绪
    if (!ata_wait_ready(io_base)) return false;

    // 选择驱动器并设置 LBA 高 4 位
    outb(io_base + ATA_REG_DRIVE, 0xE0 | ((lba >> 24) & 0x0F));

    // 设置扇区计数与 LBA 地址
    outb(io_base + ATA_REG_SECCOUNT, count);
    outb(io_base + ATA_REG_LBA_LO, lba & 0xFF);
    outb(io_base + ATA_REG_LBA_MID, (lba >> 8) & 0xFF);
    outb(io_base + ATA_REG_LBA_HI, (lba >> 16) & 0xFF);

    // 发送写命令
    outb(io_base + ATA_REG_COMMAND, ATA_CMD_WRITE_PIO);

    const uint16_t* buf = (const uint16_t*)buffer;
    for (int sector = 0; sector < count; sector++) {
        // 等待数据就绪
        if (!ata_wait_drq(io_base)) return false;

        // 写入 512 字节（256 个 16 位字）
        for (int i = 0; i < 256; i++) {
            outw(io_base + ATA_REG_DATA, buf[sector * 256 + i]);
        }

        ata_io_wait(ctrl_port);
    }

    // 刷新缓存
    ata_flush();
    return true;
}

// 刷新缓存
void ata_flush(void) {
    uint16_t io_base = ATA_PRIMARY_IO;
    outb(io_base + ATA_REG_COMMAND, ATA_CMD_FLUSH);
    ata_wait_ready(io_base);
}

// 获取设备容量（扇区数）
uint32_t ata_get_sector_count(void) {
    return device_present ? device_info.lba28_sectors : 0;
}
```

### 3. 定义块设备抽象层
kernel/include/block.h：
```c
// block.h — 块设备抽象层接口
#ifndef BLOCK_H
#define BLOCK_H

#include <stdint.h>
#include <stdbool.h>

// 块设备类型
typedef enum {
    BLOCK_TYPE_ATA,
    BLOCK_TYPE_AHCI,
    BLOCK_TYPE_RAMDISK
} block_type_t;

// 块设备操作函数指针
typedef struct block_device block_device_t;
struct block_device {
    char name[32];              // 设备名称（如 "hda", "sda"）
    block_type_t type;          // 设备类型
    uint32_t block_size;        // 块大小（通常 512 字节）
    uint64_t block_count;       // 总块数

    // 操作函数
    bool (*read)(block_device_t* dev, uint64_t block, uint32_t count, void* buffer);
    bool (*write)(block_device_t* dev, uint64_t block, uint32_t count, const void* buffer);
    void (*flush)(block_device_t* dev);
};

// 注册块设备
void block_register_device(block_device_t* dev);

// 获取块设备（按名称）
block_device_t* block_get_device(const char* name);

#endif // BLOCK_H
```

kernel/drivers/block.c：
```c
// block.c — 块设备抽象层实现
#include "block.h"
#include "log.h"
#include <string.h>

#define MAX_BLOCK_DEVICES 16

static block_device_t* devices[MAX_BLOCK_DEVICES];
static int device_count = 0;

// 注册块设备
void block_register_device(block_device_t* dev) {
    if (device_count >= MAX_BLOCK_DEVICES) {
        log_error("Too many block devices");
        return;
    }

    devices[device_count++] = dev;
    log_info("Block device registered: %s (%d blocks, %d bytes/block)",
             dev->name, dev->block_count, dev->block_size);
}

// 获取块设备
block_device_t* block_get_device(const char* name) {
    for (int i = 0; i < device_count; i++) {
        if (strcmp(devices[i]->name, name) == 0) {
            return devices[i];
        }
    }
    return NULL;
}
```

### 4. 封装 ATA 为块设备
kernel/drivers/ata.c（添加到文件末尾）：
```c
// ATA 块设备包装函数
static bool ata_block_read(block_device_t* dev, uint64_t block, uint32_t count, void* buffer) {
    return ata_read_sectors((uint32_t)block, (uint8_t)count, buffer);
}

static bool ata_block_write(block_device_t* dev, uint64_t block, uint32_t count, const void* buffer) {
    return ata_write_sectors((uint32_t)block, (uint8_t)count, buffer);
}

static void ata_block_flush(block_device_t* dev) {
    ata_flush();
}

// 注册 ATA 为块设备
void ata_register_block_device(void) {
    static block_device_t ata_dev = {
        .name = "hda",
        .type = BLOCK_TYPE_ATA,
        .block_size = 512,
        .block_count = 0,
        .read = ata_block_read,
        .write = ata_block_write,
        .flush = ata_block_flush
    };

    ata_dev.block_count = ata_get_sector_count();
    block_register_device(&ata_dev);
}
```

更新 ata.h（添加声明）：
```c
void ata_register_block_device(void);
```

### 5. 更新内核入口（测试 ATA 驱动）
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
#include "ata.h"
#include "block.h"

void test_ata_driver(void) {
    log_info("=== Testing ATA Block Device ===");

    // 分配测试缓冲区
    uint8_t* write_buffer = kmalloc(512);
    uint8_t* read_buffer = kmalloc(512);

    // 准备测试数据
    for (int i = 0; i < 512; i++) {
        write_buffer[i] = i & 0xFF;
    }

    // 写入扇区 100
    log_info("Writing test pattern to sector 100...");
    if (ata_write_sectors(100, 1, write_buffer)) {
        log_info("Write successful");
    } else {
        log_error("Write failed");
        goto cleanup;
    }

    // 读取扇区 100
    log_info("Reading back sector 100...");
    if (ata_read_sectors(100, 1, read_buffer)) {
        log_info("Read successful");
    } else {
        log_error("Read failed");
        goto cleanup;
    }

    // 验证数据
    bool match = true;
    for (int i = 0; i < 512; i++) {
        if (read_buffer[i] != write_buffer[i]) {
            match = false;
            log_error("Data mismatch at offset %d: expected 0x%x, got 0x%x",
                      i, write_buffer[i], read_buffer[i]);
            break;
        }
    }

    if (match) {
        log_info("Data verification successful!");
    }

cleanup:
    kfree(write_buffer);
    kfree(read_buffer);
}

void kmain(void) {
    // 初始化 TTY
    tty_init();
    tty_set_color(VGA_COLOR_LIGHT_CYAN, VGA_COLOR_BLACK);
    tty_puts("=== Step 15: Block Device Driver (ATA PIO) ===\n\n");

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

    // 初始化 ATA 驱动
    if (ata_init()) {
        ata_register_block_device();
        test_ata_driver();
    } else {
        log_error("ATA initialization failed");
    }

    log_info("Block device subsystem ready");
    log_info("Ready for Step 16: Virtual File System (VFS)");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kheap.o \
       serial.o log.o keyboard.o tty.o ata.o block.o

ata.o: kernel/drivers/ata.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

block.o: kernel/drivers/block.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 创建虚拟硬盘并运行（QEMU）
```bash
# 创建 64MB 虚拟硬盘
qemu-img create -f raw disk.img 64M

# 构建内核
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 启动 QEMU（附加虚拟硬盘）
qemu-system-x86_64 \
  -drive file=boot.img,format=raw,if=floppy \
  -drive file=disk.img,format=raw,if=ide \
  -serial stdio
```

预期输出（串口日志）：
```
[0ms] [INFO] Log system initialized (115200 baud)
[1ms] [INFO] Kernel started in 64-bit mode
[15ms] [INFO] Interrupts enabled
[16ms] [INFO] PS/2 keyboard driver initialized (IRQ1)
[20ms] [INFO] ATA device detected:
[20ms] [INFO]   Model: QEMU HARDDISK
[20ms] [INFO]   Firmware: 2.5+
[20ms] [INFO]   Serial: QM00001
[21ms] [INFO]   Sectors (LBA28): 131072 (64 MB)
[21ms] [INFO] Block device registered: hda (131072 blocks, 512 bytes/block)
[22ms] [INFO] === Testing ATA Block Device ===
[22ms] [INFO] Writing test pattern to sector 100...
[25ms] [INFO] Write successful
[25ms] [INFO] Reading back sector 100...
[27ms] [INFO] Read successful
[27ms] [INFO] Data verification successful!
[28ms] [INFO] Block device subsystem ready
[28ms] [INFO] Ready for Step 16: Virtual File System (VFS)
```

## 常见问题与排查
- 设备未检测到（status=0）：
  - 确认 QEMU 启动时附加了虚拟硬盘（`-drive file=disk.img,if=ide`）。
  - 检查端口地址（Primary Master = 0x1F0）。
- 等待超时（BSY 或 DRQ）：
  - 增加超时计数器。
  - 检查状态寄存器读取逻辑。
  - 验证 I/O 延迟（`ata_io_wait`）是否正确。
- 数据验证失败：
  - 检查读写缓冲区对齐（16 位访问）。
  - 确认扇区计数与 LBA 地址正确。
  - 验证字节序（x86 是小端序）。
- 设备信息乱码：
  - 确认字节交换函数（`swap_string`）正确执行。
  - ATA 设备字符串为大端序，需交换。

## 进阶扩展
### 1. 支持 LBA48 寻址
LBA48 使用 48 位地址，支持 128PB 磁盘：
- 扇区计数寄存器扩展为 16 位（两次写入）。
- LBA 地址扩展为 48 位（每个寄存器写两次）。
- 使用命令 0x24（READ SECTORS EXT）。

### 2. DMA 传输（Bus Master DMA）
PIO 模式每个字节都需 CPU 参与，效率低。DMA 由硬件直接传输：
- 配置 DMA 控制器（Bus Master 寄存器）。
- 使用 PRD（Physical Region Descriptor）表描述内存区域。
- 命令 0xC8（READ DMA）启动传输。

### 3. 中断驱动 I/O
当前使用轮询方式，改用中断提升效率：
- 注册 IRQ14（Primary 通道）处理器。
- 命令完成时触发中断，唤醒等待进程。

### 4. AHCI（SATA）驱动
AHCI 通过 PCI 枚举发现控制器，使用 MMIO 访问：
- 解析 PCI 配置空间，获取 ABAR（AHCI Base Address Register）。
- 初始化端口（Port）与命令列表（Command List）。
- 构建 FIS（Frame Information Structure）发送命令。
- 支持 NCQ（Native Command Queuing）并发处理。

示例：AHCI 端口初始化伪代码
```c
// 1. 停止端口（清除 PxCMD.ST 和 PxCMD.FRE）
ahci_port->cmd &= ~(HBA_PxCMD_ST | HBA_PxCMD_FRE);
while (ahci_port->cmd & HBA_PxCMD_CR);  // 等待停止

// 2. 分配命令列表与 FIS 接收区域
ahci_port->clb = phys_addr(command_list);
ahci_port->fb = phys_addr(fis_base);

// 3. 启动端口
ahci_port->cmd |= HBA_PxCMD_FRE;
ahci_port->cmd |= HBA_PxCMD_ST;
```

### 5. 块缓存（Buffer Cache）
频繁访问的块缓存到内存，减少磁盘 I/O：
- 使用 LRU（最近最少使用）策略管理缓存。
- 脏页（Dirty Page）标记，延迟写回。
- 读取时先查缓存，未命中再访问磁盘。

## 本章承上启下
**承接前步骤成果：**
- 利用端口 I/O（Step 2–6）与硬件通信
- 使用动态内存分配（Step 12）管理缓冲区
- 结合日志系统（Step 13）诊断设备状态

**为后续步骤奠基：**
- Step 16 的 VFS 将直接使用块设备接口读写文件系统
- 文件系统驱动（FAT32/Ext2）依赖块设备提供扇区访问
- 用户程序（Step 22–23）通过文件系统访问持久化存储

完成本步骤后，操作系统具备了访问持久化存储的能力，为文件系统实现铺平道路。块设备抽象层统一了不同存储设备的接口，未来可轻松扩展 AHCI、NVMe、虚拟磁盘等设备。下一步将实现虚拟文件系统（VFS），提供统一的文件操作接口，彻底解决数据持久化问题。
