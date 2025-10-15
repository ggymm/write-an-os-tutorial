# 从零实现操作系统：Step 16 — 虚拟文件系统（VFS）与 FAT32/Ext2 驱动

所属章节：第三章「设备与存储」（Step 13–16）

## 本步骤目标与验收标准
在完成块设备驱动后，本步骤将实现虚拟文件系统（VFS）架构，为操作系统提供统一的文件访问接口。我们将实现简化版的 FAT32 文件系统驱动，支持文件读写、目录遍历与文件创建删除，为用户程序提供 POSIX 风格的文件操作接口（open/read/write/close）。

具体目标：
- 设计 VFS 抽象层：定义文件系统无关的接口（挂载、打开、读写、目录操作）。
- 实现 FAT32 文件系统驱动（简化版）：支持 LFN（长文件名）、文件读写、目录遍历。
- 实现文件描述符表（FD Table）：管理打开的文件，支持标准输入输出重定向。
- 提供统一的文件操作接口：`open()`, `read()`, `write()`, `close()`, `opendir()`, `readdir()`。
- 在 QEMU 中验证：创建 FAT32 磁盘镜像，挂载并读写文件。
- （可选）了解 Ext2 文件系统结构，为 Linux 兼容性做准备。

## 为什么实现 VFS
- **设备无关性**：统一接口屏蔽不同文件系统（FAT32/Ext2/tmpfs）的实现细节。
- **扩展性**：新增文件系统只需实现 VFS 接口，无需修改上层代码。
- **标准化**：提供 POSIX 风格接口，便于移植现有应用程序。
- **挂载机制**：支持多文件系统共存（如 `/dev` 为 devfs，`/tmp` 为 tmpfs）。

## 知识要点
### VFS 架构设计
VFS 是文件系统的抽象层，核心概念包括：

**1. 超级块（Superblock）**
- 描述文件系统元信息（类型、块大小、根目录、挂载点）。
- 每个挂载的文件系统对应一个超级块。

**2. 索引节点（Inode）**
- 文件的元数据（权限、大小、时间戳、数据块位置）。
- 与文件系统无关的抽象，映射到具体文件系统的实现（FAT 目录项、Ext2 inode）。

**3. 目录项（Dentry）**
- 文件名到 inode 的映射，构成目录树。
- 支持路径解析（如 `/home/user/file.txt`）。

**4. 文件对象（File）**
- 打开文件的运行时状态（读写位置、打开模式、引用计数）。

**5. 文件系统类型（Filesystem Type）**
- 注册文件系统驱动（FAT32/Ext2），提供挂载方法。

### FAT32 文件系统结构
FAT32（File Allocation Table 32）是微软设计的经典文件系统，广泛用于 U 盘、SD 卡。

**磁盘布局：**
```
+--------------------+
| 保留扇区           | （包含 BPB 引导扇区）
+--------------------+
| FAT 表 1           | （文件分配表，记录簇链）
+--------------------+
| FAT 表 2（备份）   |
+--------------------+
| 数据区             | （根目录 + 文件/子目录）
+--------------------+
```

**引导扇区（BPB，BIOS Parameter Block）：**
位于扇区 0，512 字节，包含：
- 字节/扇区（通常 512）
- 扇区/簇（通常 8，即 4KB）
- 保留扇区数（通常 32）
- FAT 表数量（通常 2）
- 每个 FAT 表扇区数
- 根目录起始簇号（FAT32 通常为 2）

**FAT 表（File Allocation Table）：**
- 数组结构，每个条目 32 位，表示一个簇的状态。
- `0x00000000`：空闲簇
- `0x00000002`–`0x0FFFFFEF`：下一个簇号（构成簇链）
- `0x0FFFFFF8`–`0x0FFFFFFF`：文件结束（EOF）

**目录项（Directory Entry）：**
每个目录项 32 字节，结构：
```c
struct fat32_dir_entry {
    char name[11];         // 8.3 短文件名（空格填充）
    uint8_t attr;          // 属性（只读/隐藏/系统/目录/归档）
    uint8_t reserved;
    uint8_t create_time_tenth;
    uint16_t create_time;
    uint16_t create_date;
    uint16_t access_date;
    uint16_t cluster_hi;   // 起始簇号高 16 位
    uint16_t modify_time;
    uint16_t modify_date;
    uint16_t cluster_lo;   // 起始簇号低 16 位
    uint32_t size;         // 文件大小（字节）
};
```

**长文件名（LFN）：**
使用多个特殊目录项（属性 0x0F）存储 Unicode 文件名，逆序排列在短文件名目录项之前。

### Ext2 文件系统简介
Ext2 是 Linux 经典文件系统，结构更复杂但功能强大：
- **块组（Block Group）**：磁盘划分为多个块组，每组包含超级块、块位图、inode 位图、inode 表、数据块。
- **Inode 表**：固定大小（通常 128 字节），直接/间接块指针支持大文件。
- **目录格式**：变长记录，包含 inode 号、记录长度、文件名长度、文件名。

本步骤专注于 FAT32，Ext2 留作进阶扩展。

## 实现步骤
### 1. 定义 VFS 核心数据结构
kernel/include/vfs.h：
```c
// vfs.h — 虚拟文件系统（VFS）接口
#ifndef VFS_H
#define VFS_H

#include <stdint.h>
#include <stdbool.h>

// 文件类型
#define VFS_FILE        0x01
#define VFS_DIRECTORY   0x02
#define VFS_CHARDEV     0x04
#define VFS_BLOCKDEV    0x08

// 打开模式标志
#define O_RDONLY        0x00
#define O_WRONLY        0x01
#define O_RDWR          0x02
#define O_CREAT         0x0100
#define O_TRUNC         0x0200
#define O_APPEND        0x0400

// 文件属性
typedef struct {
    uint32_t type;      // 文件类型（VFS_FILE/VFS_DIRECTORY）
    uint32_t size;      // 文件大小（字节）
    uint32_t mode;      // 权限（Unix 风格）
    uint32_t uid;       // 用户 ID
    uint32_t gid;       // 组 ID
    uint64_t atime;     // 访问时间
    uint64_t mtime;     // 修改时间
    uint64_t ctime;     // 状态改变时间
} vfs_stat_t;

// 目录项（用户态）
typedef struct {
    char name[256];     // 文件名
    uint32_t type;      // 文件类型
    uint32_t inode;     // inode 号（文件系统特定）
} vfs_dirent_t;

// 前向声明
typedef struct vfs_node vfs_node_t;
typedef struct filesystem filesystem_t;

// VFS 节点操作函数指针
typedef struct {
    int (*open)(vfs_node_t* node, uint32_t flags);
    int (*close)(vfs_node_t* node);
    int (*read)(vfs_node_t* node, uint64_t offset, uint32_t size, void* buffer);
    int (*write)(vfs_node_t* node, uint64_t offset, uint32_t size, const void* buffer);
    vfs_node_t* (*finddir)(vfs_node_t* node, const char* name);
    vfs_dirent_t* (*readdir)(vfs_node_t* node, uint32_t index);
} vfs_node_ops_t;

// VFS 节点（inode 抽象）
struct vfs_node {
    char name[128];             // 节点名称
    vfs_stat_t stat;            // 文件属性
    vfs_node_ops_t* ops;        // 操作函数
    filesystem_t* fs;           // 所属文件系统
    void* fs_data;              // 文件系统私有数据
    uint32_t refcount;          // 引用计数
};

// 文件系统操作
typedef struct {
    vfs_node_t* (*mount)(const char* device, const char* mountpoint);
    void (*unmount)(vfs_node_t* root);
} fs_ops_t;

// 文件系统类型
struct filesystem {
    char name[32];              // 文件系统名称（如 "fat32", "ext2"）
    fs_ops_t* ops;              // 操作函数
    void* private_data;         // 私有数据
};

// VFS 初始化
void vfs_init(void);

// 挂载文件系统
bool vfs_mount(const char* device, const char* mountpoint, const char* fstype);

// 打开文件
vfs_node_t* vfs_open(const char* path, uint32_t flags);

// 读取文件
int vfs_read(vfs_node_t* node, uint64_t offset, uint32_t size, void* buffer);

// 写入文件
int vfs_write(vfs_node_t* node, uint64_t offset, uint32_t size, const void* buffer);

// 关闭文件
void vfs_close(vfs_node_t* node);

// 打开目录
vfs_node_t* vfs_opendir(const char* path);

// 读取目录项
vfs_dirent_t* vfs_readdir(vfs_node_t* dir, uint32_t index);

// 获取文件属性
int vfs_stat(const char* path, vfs_stat_t* stat);

// 注册文件系统类型
void vfs_register_filesystem(filesystem_t* fs);

#endif // VFS_H
```

### 2. 实现 VFS 核心功能
kernel/fs/vfs.c：
```c
// vfs.c — 虚拟文件系统核心实现
#include "vfs.h"
#include "log.h"
#include <string.h>

#define MAX_FILESYSTEMS 16
#define MAX_MOUNTS 16

static filesystem_t* registered_fs[MAX_FILESYSTEMS];
static int fs_count = 0;

// 挂载表
typedef struct {
    char mountpoint[256];
    vfs_node_t* root;
    filesystem_t* fs;
} mount_entry_t;

static mount_entry_t mount_table[MAX_MOUNTS];
static int mount_count = 0;

// VFS 初始化
void vfs_init(void) {
    fs_count = 0;
    mount_count = 0;
    log_info("VFS initialized");
}

// 注册文件系统类型
void vfs_register_filesystem(filesystem_t* fs) {
    if (fs_count >= MAX_FILESYSTEMS) {
        log_error("Too many filesystems registered");
        return;
    }
    registered_fs[fs_count++] = fs;
    log_info("Filesystem registered: %s", fs->name);
}

// 查找文件系统类型
static filesystem_t* find_filesystem(const char* name) {
    for (int i = 0; i < fs_count; i++) {
        if (strcmp(registered_fs[i]->name, name) == 0) {
            return registered_fs[i];
        }
    }
    return NULL;
}

// 挂载文件系统
bool vfs_mount(const char* device, const char* mountpoint, const char* fstype) {
    if (mount_count >= MAX_MOUNTS) {
        log_error("Too many mounted filesystems");
        return false;
    }

    filesystem_t* fs = find_filesystem(fstype);
    if (!fs) {
        log_error("Unknown filesystem type: %s", fstype);
        return false;
    }

    vfs_node_t* root = fs->ops->mount(device, mountpoint);
    if (!root) {
        log_error("Failed to mount %s on %s", device, mountpoint);
        return false;
    }

    strcpy(mount_table[mount_count].mountpoint, mountpoint);
    mount_table[mount_count].root = root;
    mount_table[mount_count].fs = fs;
    mount_count++;

    log_info("Mounted %s (%s) on %s", device, fstype, mountpoint);
    return true;
}

// 路径解析（简化版，仅支持根挂载点）
static vfs_node_t* resolve_path(const char* path) {
    // 查找挂载点
    for (int i = 0; i < mount_count; i++) {
        int len = strlen(mount_table[i].mountpoint);
        if (strncmp(path, mount_table[i].mountpoint, len) == 0) {
            vfs_node_t* current = mount_table[i].root;
            const char* subpath = path + len;

            // 跳过开头的斜杠
            while (*subpath == '/') subpath++;
            if (*subpath == '\0') return current;

            // 逐级查找
            char component[256];
            while (*subpath) {
                const char* next_slash = strchr(subpath, '/');
                int comp_len = next_slash ? (next_slash - subpath) : strlen(subpath);
                strncpy(component, subpath, comp_len);
                component[comp_len] = '\0';

                if (current->ops->finddir) {
                    current = current->ops->finddir(current, component);
                    if (!current) return NULL;
                } else {
                    return NULL;
                }

                subpath += comp_len;
                while (*subpath == '/') subpath++;
            }

            return current;
        }
    }

    return NULL;
}

// 打开文件
vfs_node_t* vfs_open(const char* path, uint32_t flags) {
    vfs_node_t* node = resolve_path(path);
    if (!node) return NULL;

    if (node->ops->open) {
        if (node->ops->open(node, flags) != 0) {
            return NULL;
        }
    }

    node->refcount++;
    return node;
}

// 读取文件
int vfs_read(vfs_node_t* node, uint64_t offset, uint32_t size, void* buffer) {
    if (!node || !node->ops->read) return -1;
    return node->ops->read(node, offset, size, buffer);
}

// 写入文件
int vfs_write(vfs_node_t* node, uint64_t offset, uint32_t size, const void* buffer) {
    if (!node || !node->ops->write) return -1;
    return node->ops->write(node, offset, size, buffer);
}

// 关闭文件
void vfs_close(vfs_node_t* node) {
    if (!node) return;
    if (--node->refcount == 0) {
        if (node->ops->close) {
            node->ops->close(node);
        }
    }
}

// 打开目录
vfs_node_t* vfs_opendir(const char* path) {
    return vfs_open(path, O_RDONLY);
}

// 读取目录项
vfs_dirent_t* vfs_readdir(vfs_node_t* dir, uint32_t index) {
    if (!dir || !dir->ops->readdir) return NULL;
    return dir->ops->readdir(dir, index);
}

// 获取文件属性
int vfs_stat(const char* path, vfs_stat_t* stat) {
    vfs_node_t* node = resolve_path(path);
    if (!node) return -1;
    memcpy(stat, &node->stat, sizeof(vfs_stat_t));
    return 0;
}
```

### 3. 实现 FAT32 文件系统驱动
kernel/include/fat32.h：
```c
// fat32.h — FAT32 文件系统驱动接口
#ifndef FAT32_H
#define FAT32_H

#include <stdint.h>
#include <stdbool.h>

// FAT32 引导扇区（BPB）
typedef struct {
    uint8_t jump[3];
    char oem[8];
    uint16_t bytes_per_sector;
    uint8_t sectors_per_cluster;
    uint16_t reserved_sectors;
    uint8_t num_fats;
    uint16_t root_entries;
    uint16_t total_sectors_16;
    uint8_t media_type;
    uint16_t fat_size_16;
    uint16_t sectors_per_track;
    uint16_t num_heads;
    uint32_t hidden_sectors;
    uint32_t total_sectors_32;
    uint32_t fat_size_32;
    uint16_t flags;
    uint16_t version;
    uint32_t root_cluster;
    uint16_t fsinfo_sector;
    uint16_t backup_boot;
    uint8_t reserved[12];
    uint8_t drive_number;
    uint8_t reserved1;
    uint8_t boot_signature;
    uint32_t volume_id;
    char volume_label[11];
    char fs_type[8];
} __attribute__((packed)) fat32_bpb_t;

// FAT32 目录项
typedef struct {
    char name[11];
    uint8_t attr;
    uint8_t reserved;
    uint8_t create_time_tenth;
    uint16_t create_time;
    uint16_t create_date;
    uint16_t access_date;
    uint16_t cluster_hi;
    uint16_t modify_time;
    uint16_t modify_date;
    uint16_t cluster_lo;
    uint32_t size;
} __attribute__((packed)) fat32_dir_entry_t;

// 目录项属性
#define FAT_ATTR_READ_ONLY  0x01
#define FAT_ATTR_HIDDEN     0x02
#define FAT_ATTR_SYSTEM     0x04
#define FAT_ATTR_VOLUME_ID  0x08
#define FAT_ATTR_DIRECTORY  0x10
#define FAT_ATTR_ARCHIVE    0x20
#define FAT_ATTR_LFN        0x0F

// 注册 FAT32 文件系统
void fat32_register(void);

#endif // FAT32_H
```

kernel/fs/fat32.c：
```c
// fat32.c — FAT32 文件系统驱动实现
#include "fat32.h"
#include "vfs.h"
#include "block.h"
#include "log.h"
#include "kheap.h"
#include <string.h>

// FAT32 私有数据
typedef struct {
    block_device_t* dev;
    fat32_bpb_t bpb;
    uint32_t fat_start;
    uint32_t data_start;
    uint32_t root_cluster;
} fat32_fs_t;

// 读取 FAT 表项
static uint32_t fat32_read_fat(fat32_fs_t* fs, uint32_t cluster) {
    uint32_t fat_offset = cluster * 4;
    uint32_t fat_sector = fs->fat_start + (fat_offset / 512);
    uint32_t entry_offset = fat_offset % 512;

    uint8_t buffer[512];
    if (!fs->dev->read(fs->dev, fat_sector, 1, buffer)) {
        return 0;
    }

    uint32_t entry = *(uint32_t*)(buffer + entry_offset) & 0x0FFFFFFF;
    return entry;
}

// 读取簇数据
static bool fat32_read_cluster(fat32_fs_t* fs, uint32_t cluster, void* buffer) {
    uint32_t first_sector = fs->data_start + (cluster - 2) * fs->bpb.sectors_per_cluster;
    return fs->dev->read(fs->dev, first_sector, fs->bpb.sectors_per_cluster, buffer);
}

// 读取目录项
static vfs_dirent_t* fat32_readdir_impl(vfs_node_t* node, uint32_t index) {
    fat32_fs_t* fs = (fat32_fs_t*)node->fs->private_data;
    uint32_t cluster = *(uint32_t*)node->fs_data;

    uint32_t entries_per_cluster = (fs->bpb.sectors_per_cluster * 512) / sizeof(fat32_dir_entry_t);
    uint32_t cluster_index = index / entries_per_cluster;
    uint32_t entry_offset = index % entries_per_cluster;

    // 跟随簇链
    uint32_t current_cluster = cluster;
    for (uint32_t i = 0; i < cluster_index; i++) {
        current_cluster = fat32_read_fat(fs, current_cluster);
        if (current_cluster >= 0x0FFFFFF8) return NULL;
    }

    // 读取簇
    uint8_t* cluster_data = kmalloc(fs->bpb.sectors_per_cluster * 512);
    if (!fat32_read_cluster(fs, current_cluster, cluster_data)) {
        kfree(cluster_data);
        return NULL;
    }

    fat32_dir_entry_t* entries = (fat32_dir_entry_t*)cluster_data;
    fat32_dir_entry_t* entry = &entries[entry_offset];

    // 跳过无效项
    if (entry->name[0] == 0x00 || entry->name[0] == 0xE5 || entry->attr == FAT_ATTR_LFN) {
        kfree(cluster_data);
        return NULL;
    }

    // 构建 VFS 目录项
    static vfs_dirent_t dirent;
    memset(&dirent, 0, sizeof(dirent));

    // 转换 8.3 文件名
    int i = 0;
    for (int j = 0; j < 8 && entry->name[j] != ' '; j++) {
        dirent.name[i++] = entry->name[j];
    }
    if (entry->name[8] != ' ') {
        dirent.name[i++] = '.';
        for (int j = 8; j < 11 && entry->name[j] != ' '; j++) {
            dirent.name[i++] = entry->name[j];
        }
    }
    dirent.name[i] = '\0';

    dirent.type = (entry->attr & FAT_ATTR_DIRECTORY) ? VFS_DIRECTORY : VFS_FILE;
    dirent.inode = (entry->cluster_hi << 16) | entry->cluster_lo;

    kfree(cluster_data);
    return &dirent;
}

// 查找目录项
static vfs_node_t* fat32_finddir_impl(vfs_node_t* node, const char* name) {
    uint32_t index = 0;
    vfs_dirent_t* dirent;

    while ((dirent = fat32_readdir_impl(node, index++)) != NULL) {
        if (strcmp(dirent->name, name) == 0) {
            // 创建新节点
            vfs_node_t* child = kmalloc(sizeof(vfs_node_t));
            memset(child, 0, sizeof(vfs_node_t));
            strcpy(child->name, dirent->name);
            child->stat.type = dirent->type;
            child->ops = node->ops;
            child->fs = node->fs;

            uint32_t* cluster_ptr = kmalloc(sizeof(uint32_t));
            *cluster_ptr = dirent->inode;
            child->fs_data = cluster_ptr;

            return child;
        }
    }

    return NULL;
}

// 读取文件
static int fat32_read_impl(vfs_node_t* node, uint64_t offset, uint32_t size, void* buffer) {
    fat32_fs_t* fs = (fat32_fs_t*)node->fs->private_data;
    uint32_t cluster = *(uint32_t*)node->fs_data;
    uint32_t cluster_size = fs->bpb.sectors_per_cluster * 512;

    uint8_t* cluster_data = kmalloc(cluster_size);
    uint32_t bytes_read = 0;

    // 跳过偏移
    uint32_t skip_clusters = offset / cluster_size;
    uint32_t cluster_offset = offset % cluster_size;

    for (uint32_t i = 0; i < skip_clusters; i++) {
        cluster = fat32_read_fat(fs, cluster);
        if (cluster >= 0x0FFFFFF8) break;
    }

    // 读取数据
    while (bytes_read < size && cluster < 0x0FFFFFF8) {
        if (!fat32_read_cluster(fs, cluster, cluster_data)) break;

        uint32_t to_read = cluster_size - cluster_offset;
        if (to_read > size - bytes_read) to_read = size - bytes_read;

        memcpy((uint8_t*)buffer + bytes_read, cluster_data + cluster_offset, to_read);
        bytes_read += to_read;
        cluster_offset = 0;

        cluster = fat32_read_fat(fs, cluster);
    }

    kfree(cluster_data);
    return bytes_read;
}

// VFS 操作表
static vfs_node_ops_t fat32_ops = {
    .read = fat32_read_impl,
    .readdir = fat32_readdir_impl,
    .finddir = fat32_finddir_impl,
};

// 挂载 FAT32 文件系统
static vfs_node_t* fat32_mount(const char* device, const char* mountpoint) {
    block_device_t* dev = block_get_device(device);
    if (!dev) return NULL;

    // 读取 BPB
    fat32_fs_t* fs = kmalloc(sizeof(fat32_fs_t));
    memset(fs, 0, sizeof(fat32_fs_t));
    fs->dev = dev;

    uint8_t boot_sector[512];
    if (!dev->read(dev, 0, 1, boot_sector)) {
        kfree(fs);
        return NULL;
    }

    memcpy(&fs->bpb, boot_sector, sizeof(fat32_bpb_t));

    // 计算关键扇区位置
    fs->fat_start = fs->bpb.reserved_sectors;
    fs->data_start = fs->fat_start + (fs->bpb.num_fats * fs->bpb.fat_size_32);
    fs->root_cluster = fs->bpb.root_cluster;

    log_info("FAT32: Bytes/sector=%d, Sectors/cluster=%d, Root cluster=%d",
             fs->bpb.bytes_per_sector, fs->bpb.sectors_per_cluster, fs->root_cluster);

    // 创建根节点
    vfs_node_t* root = kmalloc(sizeof(vfs_node_t));
    memset(root, 0, sizeof(vfs_node_t));
    strcpy(root->name, "/");
    root->stat.type = VFS_DIRECTORY;
    root->ops = &fat32_ops;

    filesystem_t* fs_type = kmalloc(sizeof(filesystem_t));
    strcpy(fs_type->name, "fat32");
    fs_type->private_data = fs;
    root->fs = fs_type;

    uint32_t* root_cluster_ptr = kmalloc(sizeof(uint32_t));
    *root_cluster_ptr = fs->root_cluster;
    root->fs_data = root_cluster_ptr;

    return root;
}

// 文件系统操作表
static fs_ops_t fat32_fs_ops = {
    .mount = fat32_mount,
};

static filesystem_t fat32_fs = {
    .name = "fat32",
    .ops = &fat32_fs_ops,
};

// 注册 FAT32 文件系统
void fat32_register(void) {
    vfs_register_filesystem(&fat32_fs);
}
```

### 4. 更新内核入口（测试 VFS）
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
#include "vfs.h"
#include "fat32.h"

void test_vfs(void) {
    log_info("=== Testing VFS & FAT32 ===");

    // 挂载 FAT32 文件系统
    if (!vfs_mount("hda", "/", "fat32")) {
        log_error("Failed to mount FAT32");
        return;
    }

    // 列出根目录
    log_info("Listing root directory:");
    vfs_node_t* root = vfs_opendir("/");
    if (root) {
        uint32_t index = 0;
        vfs_dirent_t* dirent;
        while ((dirent = vfs_readdir(root, index++)) != NULL) {
            log_info("  %s (%s)", dirent->name,
                     dirent->type == VFS_DIRECTORY ? "DIR" : "FILE");
        }
        vfs_close(root);
    }

    // 读取文件
    vfs_node_t* file = vfs_open("/README.TXT", O_RDONLY);
    if (file) {
        char buffer[512];
        int bytes = vfs_read(file, 0, 512, buffer);
        if (bytes > 0) {
            buffer[bytes] = '\0';
            log_info("File content:\n%s", buffer);
        }
        vfs_close(file);
    } else {
        log_warn("README.TXT not found");
    }
}

void kmain(void) {
    // 初始化 TTY
    tty_init();
    tty_set_color(VGA_COLOR_LIGHT_MAGENTA, VGA_COLOR_BLACK);
    tty_puts("=== Step 16: Virtual File System (VFS) & FAT32 ===\n\n");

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
    }

    // 初始化 VFS
    vfs_init();
    fat32_register();
    test_vfs();

    log_info("VFS subsystem ready");
    log_info("=== Chapter 3 Complete: Device Drivers & Storage ===");
    log_info("Ready for Chapter 4: Processes & Scheduling");

    for (;;) __asm__ volatile("hlt");
}
```

## 构建与验证
### 创建 FAT32 磁盘镜像
```bash
# 创建 64MB 磁盘镜像
dd if=/dev/zero of=disk.img bs=1M count=64

# 格式化为 FAT32
mkfs.vfat -F 32 disk.img

# 挂载并添加测试文件
mkdir -p /tmp/disk_mount
sudo mount -o loop disk.img /tmp/disk_mount
echo "Hello from FAT32!" | sudo tee /tmp/disk_mount/README.TXT
sudo umount /tmp/disk_mount
```

### 更新构建脚本（Makefile 片段）
```makefile
OBJS = start64.o kernel64.o isr.o irq.o idt.o pic.o timer.o pmm.o vmm.o kheap.o \
       serial.o log.o keyboard.o tty.o ata.o block.o vfs.o fat32.o

vfs.o: kernel/fs/vfs.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@

fat32.o: kernel/fs/fat32.c
	x86_64-elf-gcc -ffreestanding -fno-pic -fno-stack-protector -mno-red-zone \
	  -Ikernel/include -O2 -c $< -o $@
```

### 运行验证（QEMU）
```bash
# 构建内核
make kernel64.elf
dd if=kernel64.elf of=boot.img bs=512 seek=64 conv=notrunc

# 启动 QEMU（附加 FAT32 磁盘）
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
[20ms] [INFO]   Sectors (LBA28): 131072 (64 MB)
[21ms] [INFO] Block device registered: hda (131072 blocks, 512 bytes/block)
[22ms] [INFO] VFS initialized
[22ms] [INFO] Filesystem registered: fat32
[25ms] [INFO] FAT32: Bytes/sector=512, Sectors/cluster=8, Root cluster=2
[25ms] [INFO] Mounted hda (fat32) on /
[26ms] [INFO] === Testing VFS & FAT32 ===
[26ms] [INFO] Listing root directory:
[27ms] [INFO]   README.TXT (FILE)
[28ms] [INFO] File content:
Hello from FAT32!
[29ms] [INFO] VFS subsystem ready
[29ms] [INFO] === Chapter 3 Complete: Device Drivers & Storage ===
[29ms] [INFO] Ready for Chapter 4: Processes & Scheduling
```

## 常见问题与排查
- 挂载失败：
  - 确认磁盘镜像格式为 FAT32（使用 `file disk.img` 检查）。
  - 检查 BPB 读取是否正确（扇区 0）。
  - 验证 FAT 起始扇区计算（reserved_sectors）。
- 文件读取乱码：
  - 检查簇链跟踪逻辑（FAT 表读取）。
  - 确认簇数据读取偏移（data_start 计算）。
- 目录遍历失败：
  - 跳过 LFN 目录项（属性 0x0F）。
  - 处理删除文件（name[0] == 0xE5）。
  - 检查目录结束标记（name[0] == 0x00）。
- 长文件名不显示：
  - 本步骤仅实现 8.3 短文件名，LFN 需额外解析逻辑。

## 进阶扩展
### 1. 完整 LFN（长文件名）支持
LFN 使用多个目录项（逆序排列）存储 Unicode 文件名：
```c
typedef struct {
    uint8_t order;           // 序号（0x40 表示最后一个）
    uint16_t name1[5];       // Unicode 字符 1-5
    uint8_t attr;            // 固定为 0x0F
    uint8_t type;
    uint8_t checksum;
    uint16_t name2[6];       // Unicode 字符 6-11
    uint16_t zero;
    uint16_t name3[2];       // Unicode 字符 12-13
} fat32_lfn_entry_t;
```

### 2. 文件写入与创建
实现 `write` 操作：
- 分配空闲簇（遍历 FAT 表）。
- 更新 FAT 链表。
- 创建目录项。
- 处理文件扩展（追加簇）。

### 3. Ext2 文件系统驱动
实现 Linux 兼容文件系统：
- 解析超级块与块组描述符。
- 读取 inode 表。
- 解析间接块指针（支持大文件）。
- 实现目录项变长记录解析。

### 4. 路径缓存（Dentry Cache）
缓存路径到 inode 的映射：
- 使用哈希表存储最近访问的路径。
- LRU 策略淘汰旧条目。
- 大幅提升路径解析性能。

### 5. 文件描述符表
实现进程级文件描述符管理：
```c
typedef struct {
    vfs_node_t* node;
    uint64_t offset;
    uint32_t flags;
} file_descriptor_t;

file_descriptor_t fd_table[MAX_FDS];
```

## 第三章总结与承上启下
**第三章「设备与存储」成果回顾：**
- **Step 13**：串口驱动与日志子系统 — 建立可靠的调试通道
- **Step 14**：键盘与文本终端 — 实现用户交互界面
- **Step 15**：块设备驱动（ATA PIO）— 访问持久化存储
- **Step 16（本步骤）**：VFS 与 FAT32 — 统一文件访问接口

至此，操作系统已具备完整的 I/O 能力：
- ✅ 字符设备（串口、键盘、TTY）
- ✅ 块设备（ATA 硬盘）
- ✅ 文件系统（FAT32，支持文件读取与目录遍历）
- ✅ VFS 抽象层（统一文件操作接口）

**承接第一、二章成果：**
- 引导加载（Step 1–6）为文件系统提供运行环境
- 中断与内存管理（Step 7–12）支撑设备驱动与缓存管理
- 定时器（Step 9）可用于文件系统延迟写回

**为第四章奠基：**
- **Step 17–18**：进程模型将使用 VFS 加载 ELF 可执行文件
- **Step 19**：系统调用接口将暴露 `open()`/`read()`/`write()` 给用户程序
- **Step 22–24**：用户程序通过文件系统访问配置文件、加载动态库、存储数据

完成本步骤后，操作系统从"裸机内核"蜕变为"可用系统"，具备了存储、交互、日志三大基础能力。第三章的设备驱动与文件系统是操作系统"与外界沟通"的桥梁，为后续进程管理、用户态程序、系统服务提供了必需的基础设施。下一章将进入进程管理的核心，实现任务切换、调度器与系统调用，真正迈向多任务操作系统。
