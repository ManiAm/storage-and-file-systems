# File Systems

In the previous sections, we covered how a disk is divided into partitions using [MBR](04_mbr.md) or [GPT](05_gpt.md). However, a freshly created partition is just a reserved range of sectors — it has no structure and cannot store files yet.

To use a partition for file storage, it must be **formatted**. Formatting initializes the filesystem's internal data structures — metadata, allocation structures, and the root directory — so the operating system can organize, store, and retrieve files.

For a typical Linux setup, the workflow is: partitioning → formatting → mounting (attach to directory hierarchy) → file access.

<img src="../pics/linux-flow.png" alt="segment" width="750">

> Filesystems can also be created directly on whole disks, logical volumes, RAID devices, and other block storage without partitioning. Conversely, partitions can be used without a filesystem (e.g., swap partitions, raw database storage).

## Filesystem Classes

Filesystems can be grouped by their storage architecture, write strategy, storage medium, or specialized functionality. These categories are not mutually exclusive — for example, Btrfs is both a local filesystem and a copy-on-write filesystem, and F2FS is both a local filesystem and a flash-optimized filesystem.

<img src="../pics/filesystem.png" alt="Filesystem classes overview" width="550">

### Traditional Local Filesystems

These are the most common filesystems — designed for everyday file storage on a single disk, partition, or logical volume. When you save or modify a file, these filesystems typically overwrite the existing data blocks directly (called **in-place updates**). Many modern examples, such as NTFS, ext4, and XFS, also use [journaling](#journaling) to protect against corruption caused by crashes or power failures.

| **Filesystem** | **Year** | **Creator**            | **OS**                     | **Max File Size**  | **Max Volume Size**  |
|----------------|----------|------------------------|----------------------------|--------------------|----------------------|
| FAT12          | 1980     | SCP, Microsoft         | MS-DOS, Windows            | 16 MB              | 16 MB                |
| FAT16          | 1984     | IBM, Microsoft         | MS-DOS, Windows            | 4 GB               | 2 GB                 |
| HFS            | 1985     | Apple                  | Classic Mac OS             | 2 GB               | 2 TB                 |
| HPFS           | 1989     | Microsoft/IBM          | OS/2                       | 2 GB               | 2 TB                 |
| ext            | 1992     | Rémy Card              | Linux                      | 2 GB               | 2 GB                 |
| NTFS           | 1993     | Microsoft              | Windows NT and later       | 16 EB              | 16 EB                |
| ext2           | 1993     | Rémy Card              | Linux                      | 2 TB               | 16 TB                |
| XFS            | 1994     | SGI                    | Linux                      | 8 EB               | 8 EB                 |
| FAT32          | 1996     | Microsoft              | Windows, macOS, Linux      | 4 GB               | 2 TB                 |
| HFS+           | 1998     | Apple                  | macOS                      | 8 EB               | 8 EB                 |
| ext3           | 2001     | Stephen Tweedie        | Linux                      | 2 TB               | 16 TB                |
| exFAT          | 2006     | Microsoft              | Windows, macOS, Linux      | 128 PB             | 128 PB               |
| ext4           | 2006     | Theodore Ts'o et al.   | Linux                      | 16 TB              | 1 EB                 |

> **Note:** Maximum file and filesystem sizes depend on block or cluster size, on-disk format, filesystem features, operating system, and implementation. The values above are commonly cited limits; practical limits may be significantly smaller. For example, modern Windows supports NTFS volumes up to approximately 8 PB depending on cluster size, well below the theoretical 16 EB format limit. The Year column indicates when the filesystem was first released or became stable.

> **Note:** Some traditional filesystems also support [copy-on-write](#copy-on-write-cow-local-filesystems) features for specific use cases. For example, XFS supports reflinks (shared extents with copy-on-write semantics), blurring the boundary between traditional and CoW filesystems.

FAT, NTFS, and ext4 are covered in detail in docs [11 (FAT)](11_fat_filesystem.md), [12 (NTFS)](12_ntfs_filesystem.md), and [13 (ext4)](13_ext_filesystem.md). For a comprehensive comparison, see [Wikipedia — Comparison of file systems](https://en.wikipedia.org/wiki/Comparison_of_file_systems).

### Copy-on-Write (CoW) Local Filesystems

Unlike traditional filesystems that overwrite data in place, CoW filesystems write modified blocks to **new locations** on disk and update metadata to point there. Old blocks remain intact until nothing references them anymore.

This approach makes **snapshots and clones** very efficient — since old blocks are preserved naturally, creating a snapshot requires only saving a reference to the current state, not copying all the data. CoW filesystems may also provide:

- **Data and metadata checksums** — detecting silent corruption.
- **Integrated storage pooling** — multiple devices managed as a single storage pool.
- **Built-in RAID** — software RAID within the filesystem.
- **Automatic corruption repair** — self-healing from redundant copies.

The available features vary by implementation — for example, APFS checksums metadata but not user data, and does not support built-in RAID. Some CoW filesystems also allow disabling CoW for specific files or directories (e.g., Btrfs `nodatacow`).

The main trade-offs are **write amplification** (a single logical write may trigger multiple physical writes as tree nodes are updated along the CoW path), **fragmentation**, and additional metadata overhead — particularly for workloads with frequent random writes.

| **Filesystem** | **Year** | **Creator**            | **OS**                     | **Max File Size**  | **Max Volume Size** |
|----------------|----------|------------------------|----------------------------|--------------------|----------------------|
| ZFS            | 2004     | Sun Microsystems       | Solaris, Linux, BSD        | 16 EB              | 16 EB                |
| Btrfs          | 2009     | Chris Mason            | Linux                      | 16 EB              | 16 EB                |
| APFS           | 2017     | Apple                  | macOS, iOS                 | 8 EB               | 8 EB                 |
| bcachefs       | 2023     | Kent Overstreet        | Linux                      | —                  | —                    |

> **Note:** Maximum sizes above are on-disk format limits. Practical limits may differ — for example, Btrfs's ~16 EiB format limit is capped by the Linux VFS at ~8 EiB. ZFS limits depend on the dataset, pool, and implementation. See the size limit note under [Traditional Local Filesystems](#traditional-local-filesystems) for details. bcachefs does not publish formal size limits; users are running it on 100 TB+ filesystems in production.

### Network Filesystems and File Access Protocols

A network filesystem acts as a client for a remote file-access protocol. Files live on a remote server, but applications on the local machine access them transparently through the same system calls (`open`, `read`, `write`) as local files. The [VFS](13_ext_filesystem.md#virtual-file-system-vfs) layer dispatches operations to the network filesystem driver, which translates them into network requests.

The diagram below shows this flow using NFS as an example. On the client side, an application calls `open()` or `read()`, which passes through the VFS layer to the NFS client driver. The driver translates the operation into an RPC (Remote Procedure Call) sent over the network. On the server side, the NFS server receives the RPC, performs the operation on its local filesystem, and returns the result.

<img src="../pics/NFS.jpg" alt="NFS client-server architecture" width="750">

Although the diagram uses NFS, the same client–server model applies to other network filesystem protocols. The table below includes protocols, filesystem implementations, and managed services:

| **Protocol / Implementation** | **Year** | **Creator**            | **Current Version** | **Primary Use Case**                    | **Encryption**            |
|-------------------------------|----------|------------------------|---------------------|-----------------------------------------|---------------------------|
| SMB          | 1983     | IBM (Barry Feigenbaum) | SMB 3.1.1 (2015)    | Windows, mixed-OS, NAS                  | Built-in (SMB 3.0+)      |
| NFS          | 1984     | Sun Microsystems       | NFSv4.2 (2016)      | Linux/Unix, HPC, VM/container storage   | Optional (krb5p, RPC-over-TLS, or VPN) |
| AFS          | 1984     | Carnegie Mellon Univ.  | OpenAFS 1.8         | Universities, labs (CERN, MIT)          | Kerberos auth; encryption separately configurable |
| AFP          | 1988     | Apple                  | AFP 3.4             | macOS (legacy, replaced by SMB)         | Optional                  |
| 9P           | 1992     | Bell Labs (Plan 9)     | 9P2000              | VM/container file sharing (QEMU, WSL)   | None built-in             |
| CIFS         | 1996     | Microsoft              | (legacy SMB1 dialect) | Legacy Windows file sharing; superseded by SMB 2+ | None (deprecated) |
| SSHFS        | 2004     | Miklos Szeredi (FUSE)  | via SFTP/SSH        | Ad-hoc remote access, encrypted mounts (FUSE filesystem, not a protocol) | Always (SSH) |

**Managed network filesystem services:** Cloud providers offer managed file storage that uses standard protocols. For example, **Amazon EFS** provides scalable NFS-compatible file storage (NFSv4.0/4.1) with encryption at rest and in transit.

### Distributed and Cluster Filesystems

Like network filesystems, distributed and cluster filesystems provide shared access to data over a network. However, they are designed for multi-node environments rather than a single server. There are two main architectures:

<img src="../pics/distributed-fs-types.png" alt="Distributed vs shared-disk cluster filesystem architectures" width="700">

**Distributed filesystems** spread data across **multiple storage nodes** in a cluster. The cluster coordinates to present a single unified namespace to clients. Different implementations take different approaches — some use dedicated metadata servers (Lustre, CephFS, HDFS), while others distribute metadata across all nodes (GlusterFS). For a detailed explanation of these approaches, see [Storage — Distributed](01_storage.md#distributed-storage).

| **Filesystem**                        | **Year** | **Description**                                                            |
| ------------------------------------- | -------- | -------------------------------------------------------------------------- |
| DCE/DFS (Distributed File System)     | 1991     | Developed by Transarc as part of OSF's Distributed Computing Environment. |
| Lustre                                | 2003     | A high-performance parallel filesystem for large-scale cluster computing.  |
| GlusterFS                             | 2006     | A scalable distributed filesystem for cloud and containerized environments.|
| CephFS                                | 2006     | A distributed filesystem built on top of the Ceph storage platform.        |
| HDFS (Hadoop Distributed File System) | 2006     | Built for big data processing within the Hadoop ecosystem.                 |

**Shared-disk cluster filesystems** take a different approach: multiple nodes coordinate access to the **same shared block storage** using distributed locking, rather than distributing data across nodes.

| **Filesystem**                        | **Year** | **Description**                                                            |
| ------------------------------------- | -------- | -------------------------------------------------------------------------- |
| GFS / GFS2 (Global File System)       | 1996     | A shared-disk cluster filesystem developed at the University of Minnesota; later acquired by Red Hat. GFS2 uses a distributed lock manager (DLM) to coordinate access. |
| OCFS2 (Oracle Cluster File System 2)  | 2004     | A shared-disk cluster filesystem by Oracle, designed for Oracle RAC and general-purpose cluster storage. |

Distributed filesystems are often designed to scale to very large datasets and provide fault tolerance through mechanisms such as replication, erasure coding, failover, and automatic data rebalancing. Availability during failures depends on the architecture and configuration.

### Pseudo and Memory-Based Filesystems

These filesystems do not store data on a conventional persistent on-disk format. There are two subcategories:

- **Pseudo filesystems** such as procfs (`/proc`) and sysfs (`/sys`) expose kernel information and interfaces as files and directories. They are generated dynamically by the kernel and contain no user data.

- **Memory-based filesystems** such as tmpfs provide temporary file storage backed by virtual memory. tmpfs contents are lost on reboot, but tmpfs may use swap space — which can reside on disk — so it is not strictly "memory-only."

> **Note:** The term "virtual filesystem" can be confused with the Linux **Virtual File System (VFS)**, which is a kernel abstraction layer, not a type of filesystem. See [VFS](13_ext_filesystem.md#virtual-file-system-vfs) for details.

**Examples:** procfs (`/proc`), sysfs (`/sys`), devtmpfs (`/dev`), tmpfs. See [Mounting — Step 2: Virtual Filesystems](15_mounting.md#step-2-virtual-filesystems) for how these are mounted during boot.

### Flash-Optimized Filesystems

These filesystems are designed for NAND flash memory, which has different characteristics than spinning disks — notably erase-before-write requirements, limited write cycles per cell, and the need for wear leveling. There are two subcategories:

- **Raw-flash filesystems** — operate without a Flash Translation Layer (FTL), used in embedded systems where the OS talks to bare NAND chips. JFFS2 manages flash directly, while **UBIFS** operates on top of **UBI** (Unsorted Block Images), which provides erase-block management and wear leveling. Examples: **JFFS2**, **UBIFS**.

- **FTL-aware filesystems** — designed for flash devices that have a built-in FTL (SSDs, eMMC, SD cards). They optimize for the sequential-write patterns that flash controllers prefer. Example: **F2FS** (a log-structured filesystem designed for managed NAND flash devices).

### Overlay Filesystems

Overlay filesystems combine multiple directory trees into a **single merged view**. A typical setup layers a writable upper directory on top of a read-only lower directory. Reads check the upper layer first; if the requested entry is not found there, they fall through to the lower layer. Modifying a lower-layer file triggers a **copy-up** operation — the file is copied into the writable upper layer before being modified. This is the foundation of container image layers.

**Examples:** OverlayFS (used by Docker and container runtimes). See [OverlayFS](https://github.com/ManiAm/primer-virtualization/blob/master/docs/24_docker_image.md#how-it-works-overlayfs) for a detailed walkthrough of Docker's use of OverlayFS.

### Optical Filesystems

Filesystems designed for optical media such as CDs, DVDs, and Blu-ray discs. ISO 9660 is primarily used for read-only media, while UDF supports read-only, write-once, and rewritable discs (CD-RW, DVD-RW, BD-RE).

**Examples:** ISO 9660, UDF.

## Typical Default System Filesystems

Linux does not have a single universal default filesystem — it depends on the distribution, edition, and installation configuration. Other operating systems are more uniform. The table below lists the common defaults:

| Operating System / Distribution          | Typical Default Filesystem    |
|------------------------------------------|-------------------------------|
| Ubuntu / Debian                          | ext4                          |
| Fedora Workstation                       | Btrfs                         |
| RHEL / Rocky Linux / AlmaLinux           | XFS                           |
| openSUSE                                 | Btrfs (root filesystem)       |
| ChromeOS                                 | ext4                          |
| Android                                  | ext4 or F2FS                  |
| Windows (modern)                         | NTFS                          |
| Windows 98 / ME                          | FAT32                         |
| macOS (modern)                           | APFS                          |
| Mac OS X (older)                         | HFS+                          |
| iOS                                      | APFS                          |
| FreeBSD                                  | UFS or ZFS                    |
| Oracle Solaris (modern)                  | ZFS                           |

## Hierarchical Structure

Nearly all modern filesystems organize data in a **hierarchical** (tree-like) structure. This section covers the general concept; for the standard directory layout used by Linux distributions, see [Filesystem Hierarchy Standard (FHS)](14_filesystem_hierarchy.md).

- **Files** are the basic units of storage — they contain text, images, programs, or any other data.
- **Directories** (also called **folders** in GUI environments) are containers that hold files and other directories (subdirectories).

The topmost directory in the hierarchy is called the **root directory**:

- In Unix/Linux, the root directory is denoted as `/`.
- In Windows, each drive has its own root, denoted by a drive letter (e.g., `C:\`).

**Unix/Linux example:**

```
/
├── home/
│   └── user1/
│       ├── Documents/
│       ├── Downloads/
│       └── file.txt
└── var/
    ├── log/
    ├── www/
    └── cache/
```

**Windows example:**

```
C:\
├── Program Files\
├── Users\
│   └── John\
│       ├── Documents\
│       ├── Pictures\
│       └── report.docx
└── Windows\
    ├── System32\
    └── Logs\
```

> **Directory vs. Folder:** These terms are generally interchangeable when discussing filesystems. "Directory" is the traditional term used in technical contexts, while "folder" was introduced with graphical user interfaces (GUIs) as a more visual, user-friendly label. In some GUIs, folders can also represent virtual locations (e.g., Control Panel, Recycle Bin in Windows) that do not correspond to actual directories on disk.

## Paths

The location of a file or directory within the hierarchy is called a **path**. A path describes how to navigate the tree structure to reach a specific file or directory.

Path components are separated by `/` (Unix/Linux) or `\` (Windows). Windows also supports UNC paths for network locations (e.g., `\\server\share\file.txt`).

**Absolute path** — starts from the root directory and provides the full location:

```
Unix:    /home/user/file.txt
Windows: C:\Users\User\file.txt
```

**Relative path** — starts from the current directory and specifies the location relative to it:

```
../Documents/report.txt      (go up one level, then into Documents)
./config.yaml                (current directory)
```

## File Extensions

A **file extension** is a suffix at the end of a filename (e.g., `.txt`, `.jpg`, `.exe`) that indicates the expected file type. It tells the operating system or applications which program to use to open or process the file. Extensions are a naming convention — they do not guarantee the actual contents of the file.

How different operating systems handle extensions:

- **Windows** relies heavily on file extensions to determine file types and associated programs. Without a recognized extension, Windows may not know how to open the file.

- **Unix/Linux** does not strictly rely on extensions. Files can be identified by their content using **magic numbers** (signatures embedded within the file) and userspace tools like the `file` command — this inspection is not performed by the filesystem itself. Extensions are still used by convention but are not required.

- **macOS** uses file extensions but is less dependent on them than Windows. It also uses metadata to identify file types.

## Journaling

A **journaling filesystem** records changes in a separate structure called a **journal** (or log) before committing them to the main filesystem. If a system crash or power failure occurs mid-write, the journal can be used to recover incomplete changes — either completing them or rolling them back. This greatly reduces the risk of filesystem corruption and speeds up recovery.

There are two levels of journaling:

| Journaling Level     | What is Logged                | Reliability | Performance |
|----------------------|-------------------------------|-------------|-------------|
| **Metadata-only**    | Directory structures, file attributes, allocation tables | Good | Better (less write overhead) |
| **Full data + metadata** | All modified data blocks plus metadata | Higher | Lower (more writes) |

**Examples:**

- **NTFS** uses metadata-only journaling.
- **ext3/ext4** support three journaling modes:

| ext3/ext4 Mode      | Metadata Journaled | Data Journaled | Write Ordering |
|----------------------|--------------------|----------------|----------------|
| `data=writeback`     | Yes                | No             | No guarantee that file data is written before metadata commit |
| `data=ordered` (default) | Yes            | No             | Associated data written before metadata commit |
| `data=journal`       | Yes                | Yes            | Data and metadata both pass through the journal |

Journaling is standard in all modern traditional filesystems. Older filesystems like FAT12/16/32 and ext2 do not have journaling, which is why they are more vulnerable to corruption after unexpected shutdowns. Note that journaling primarily protects **filesystem consistency** — it does not guarantee that all application data in flight is preserved after a crash.

> **Note:** [Copy-on-Write filesystems](#copy-on-write-cow-local-filesystems) (ZFS, Btrfs, APFS) primarily maintain crash consistency by writing modified blocks to new locations and committing updated metadata references. Unlike traditional journaling filesystems, they do not require conventional metadata journaling as their primary consistency mechanism. However, some CoW filesystems also use specialized logging mechanisms — for example, ZFS uses the **ZFS Intent Log (ZIL)** to provide durability for synchronous operations before their transaction groups are committed.

[← Previous: Partition Layout](07_partition_layout.md) | [Next: Disk Tools →](09_disk_tools.md)
