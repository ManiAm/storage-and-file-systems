# File Systems

In the previous sections, we covered how a disk is divided into partitions using [MBR](04_mbr.md) or [GPT](05_gpt.md). A freshly created partition is a reserved range of sectors. File storage begins only after that range is given a filesystem structure.

A **filesystem** is the set of structures and rules that organize storage into files and directories. To use a partition for file storage, it must be **formatted**. Formatting writes the filesystem's metadata, allocation structures, and root directory so the operating system can store, find, and retrieve files.

For a typical Linux setup, the workflow is: partitioning → formatting → mounting (attach the filesystem to the directory tree) → file access.

<img src="../pics/linux-flow.png" alt="Linux storage workflow from physical disk through partitioning, formatting, mounting, and file access" width="750">

> Filesystems can also be created directly on whole disks, logical volumes, RAID devices, and other block storage. Some partitions are used as raw block storage, for example swap space or a database volume.

The next three sections cover the everyday concepts you need before comparing filesystem types: how files are organized, how paths locate them, and how file names indicate type.

## Hierarchical Structure

Nearly all modern filesystems organize data in a **hierarchical** (tree-like) structure. For the standard directory layout used by Linux distributions, see [Filesystem Hierarchy Standard (FHS)](14_filesystem_hierarchy.md).

- **Files** are the basic units of storage. They contain text, images, programs, or any other data.
- **Directories** (also called **folders** in graphical interfaces) are containers that hold files and other directories, called subdirectories.

The topmost directory in the hierarchy is the **root directory**:

- In Unix/Linux, the root directory is `/`.
- In Windows, each drive has its own root, identified by a drive letter such as `C:\`.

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

> **Directory vs. folder:** These terms describe the same filesystem object. "Directory" is the traditional technical term. "Folder" was introduced with graphical user interfaces as a more visual label. In some interfaces, a folder can also represent a virtual location, such as Control Panel or Recycle Bin in Windows.

## Paths

A **path** is the location of a file or directory in the hierarchy. It describes how to walk the tree to reach that object.

Path components are separated by `/` on Unix/Linux and by `\` on Windows. Windows also supports UNC paths for network locations, such as `\\server\share\file.txt`.

Two special names appear in paths:

- `.` means the current directory.
- `..` means the parent directory, one level up.

**Absolute path** — starts at the root directory and gives the full location:

```
Unix:    /home/user/file.txt
Windows: C:\Users\User\file.txt
```

**Relative path** — starts at the current directory:

```
Unix:    ../Documents/report.txt     (go up one level, then into Documents)
         ./config.yaml               (a file in the current directory)

Windows: ..\Documents\report.txt
         .\config.yaml
```

## File Extensions

A **file extension** is a suffix at the end of a filename, such as `.txt`, `.jpg`, or `.exe`. It indicates the expected file type and helps the operating system or an application choose a program to open the file. An extension is a naming convention; the bytes inside the file determine its actual contents.

How operating systems use extensions:

- **Windows** uses file extensions to determine file types and associated programs. If a file has no recognized extension, Windows may be unable to choose an application for it.

- **Unix/Linux** treats the filename as a label. Tools such as the `file` command identify many files by **magic numbers**, signatures stored inside the file. Extensions are still used by convention.

- **macOS** uses file extensions and also uses metadata, such as type information, to identify files.

## Filesystem Classes

Filesystems can be grouped by storage architecture, write strategy, storage medium, or specialized function. These groups overlap. Btrfs, for example, is both a local filesystem and a copy-on-write filesystem. F2FS is both a local filesystem and a flash-optimized filesystem.

The diagram below organizes these four dimensions side by side. A filesystem may belong to multiple categories across dimensions. For example, F2FS is local by storage architecture, log-structured by write strategy, and flash-optimized by storage medium.

<img src="../pics/fs-classes.png" alt="Filesystem classes overview" width="550">

### Local Filesystems

A **local filesystem** is managed by the operating system on the machine that accesses it. The underlying block storage may be physically attached, such as an internal disk, a USB drive, or an SSD, or it may be remotely provided through a block storage protocol such as iSCSI or NVMe-oF. The important distinction is where the filesystem code runs, not where the physical storage resides. This is the most common setup. When you format a drive and save files, you are using a local filesystem.

Local filesystems differ mainly in how they handle writes. The next two sections cover the two main strategies: **in-place updates** and **copy-on-write**.

#### Traditional Filesystems

Traditional filesystems are designed for everyday file storage on a single disk, partition, or logical volume. When you save or modify a file, they typically overwrite the existing data blocks. This is called an **in-place update**. Many modern examples, such as NTFS, ext4, and XFS, also use [journaling](#journaling) to recover a consistent filesystem after a crash or power failure.

| **Filesystem** | **Year** | **Creator**            | **OS**                     | **Max File Size**  | **Max Volume Size**  |
|----------------|----------|------------------------|----------------------------|--------------------|----------------------|
| FAT12          | 1980     | Tim Paterson (SCP)     | MS-DOS, Windows            | 16 MB              | 16 MB                |
| FAT16          | 1984     | IBM, Microsoft         | MS-DOS, Windows            | 4 GB               | 2 GB                 |
| HFS            | 1985     | Apple                  | Classic Mac OS             | 2 GB               | 2 TB                 |
| HPFS           | 1989     | Microsoft, IBM         | OS/2                       | 2 GB               | 64 GB                |
| ext            | 1992     | Rémy Card              | Linux                      | 2 GB               | 2 GB                 |
| NTFS           | 1993     | Microsoft              | Windows NT and later       | 16 EB              | 16 EB                |
| ext2           | 1993     | Rémy Card              | Linux                      | 2 TB               | 16 TB                |
| XFS            | 1994     | SGI                    | Linux                      | 8 EB               | 8 EB                 |
| FAT32          | 1996     | Microsoft              | Windows, macOS, Linux      | 4 GB               | 2 TB                 |
| HFS+           | 1998     | Apple                  | macOS                      | 8 EB               | 8 EB                 |
| ext3           | 2001     | Stephen Tweedie        | Linux                      | 2 TB               | 16 TB                |
| exFAT          | 2006     | Microsoft              | Windows, macOS, Linux      | 16 EB              | 128 PB               |
| ext4           | 2006     | Theodore Ts'o et al.   | Linux                      | 16 TB              | 1 EB                 |

> **Note:** Maximum file and volume sizes depend on block or cluster size, on-disk format, filesystem features, operating system, and implementation. The values above are commonly cited limits. Practical limits are often smaller. File size is also limited by the volume that holds the file.
>
> Examples:
> - FAT16 can record a file size up to 4 GB. Typical FAT16 volumes are limited to 2 GB, so the volume size is the practical file-size limit. Some systems support 4 GB volumes with 64 KB clusters.
> - Older Windows versions format FAT32 volumes up to 32 GB. Windows 11 removed this restriction in its command-line formatter, supporting FAT32 volumes up to 2 TB. All versions can read and write larger FAT32 volumes created by other tools.
> - Modern Windows supports NTFS volumes up to 8 PB with a 2 MB cluster size. The theoretical NTFS format limit is 16 EB.
> - HPFS implementations commonly support volumes up to 64 GB. The on-disk format can describe volumes up to 2 TB.
> - The exFAT format stores file size in 64 bits, so the theoretical file-size field is 16 EB. The volume limit of about 128 PB is the practical ceiling for any one file.
>
> The Year column is the year the filesystem was first released or became stable. This guide uses the common labels GB, TB, PB, and EB for these limits, matching the rest of the documentation.

> **Note:** Some traditional filesystems also support copy-on-write for specific operations. XFS, for example, supports **reflinks**: two files can share the same data extents until one of them is modified. That feature overlaps with the copy-on-write filesystems described next.

FAT, NTFS, and ext4 are covered in detail in [FAT](11_fat_filesystem.md), [NTFS](12_ntfs_filesystem.md), and [ext4](13_ext_filesystem.md). For a broader comparison, see [Wikipedia — Comparison of file systems](https://en.wikipedia.org/wiki/Comparison_of_file_systems).

#### Copy-on-Write (CoW) Filesystems

A **copy-on-write (CoW)** filesystem writes modified blocks to **new locations** on disk and then updates metadata to point to those locations. The previous blocks stay intact until nothing references them.

Because old blocks remain available, **snapshots and clones** are inexpensive. A snapshot records a reference to the current state and leaves the existing data in place. Many CoW filesystems also provide some of the following features:

- **Checksums** on data, metadata, or both, so silent corruption can be detected.
- **Storage pooling**, so multiple devices are managed as one pool.
- **Built-in RAID**, software redundancy inside the filesystem.
- **Self-healing**, repairing damaged data from a redundant copy.

Feature support varies by implementation. APFS checksums metadata. ZFS and Btrfs checksum both data and metadata, and they can repair damage from a redundant copy. Some CoW filesystems can disable copy-on-write for selected files or directories, for example with the Btrfs `nodatacow` option.

The main costs are **write amplification** (one logical write can cause several physical writes as metadata trees are updated), **fragmentation**, and extra metadata. These costs are most visible in workloads with frequent random writes.

| **Filesystem** | **Year** | **Creator**            | **OS**                     | **Max File Size**  | **Max Volume Size** |
|----------------|----------|------------------------|----------------------------|--------------------|----------------------|
| ZFS            | 2004     | Sun Microsystems       | Solaris, Linux, BSD        | 16 EB              | 16 EB                |
| Btrfs          | 2009     | Chris Mason            | Linux                      | 16 EB              | 16 EB                |
| bcachefs       | 2015     | Kent Overstreet        | Linux                      | 8 EB               | 16 EB                |
| APFS           | 2017     | Apple                  | macOS, iOS                 | 8 EB               | 8 EB                 |

> **Note:** The sizes above are commonly cited format limits. Practical limits can be lower. On Linux, the Virtual File System (VFS) — the kernel layer shared by all filesystem drivers — currently caps file size at 8 EB, so a Btrfs file on Linux is limited to that ceiling even when the on-disk format allows 16 EB. bcachefs reports the same 8 EB file-size limit to the VFS; its encoded filesystem-size ceiling is just under 16 EB. ZFS limits depend on the dataset, the pool, and the implementation. bcachefs was announced in 2015 and was merged into the mainline Linux kernel in 2024 (Linux 6.7). It has since moved to out-of-tree maintenance. See the size-limit note under [Traditional Filesystems](#traditional-filesystems) for how these figures should be read.

### Network Filesystems and File Access Protocols

A **network filesystem** lets a local machine use files that live on a remote server. Applications still call the same operations used for local files, such as `open`, `read`, and `write`. On Linux, the **Virtual File System (VFS)** is the kernel layer that presents one common file interface to applications and forwards each request to the driver for the filesystem that owns the file. For a network filesystem, that driver turns the request into network messages. See [VFS](13_ext_filesystem.md#virtual-file-system-vfs) for the full explanation.

The diagram below shows this flow with NFS. On the client, an application calls `open()` or `read()`. The request passes through the VFS to the NFS client driver, which sends a **Remote Procedure Call (RPC)** — a request for the server to run an operation and return the result. The NFS server performs the operation on its local filesystem and returns the result.

<img src="../pics/NFS.jpg" alt="NFS client-server architecture" width="750">

The same client–server model applies to other network file protocols. The table lists the main protocols and one widely used FUSE client:

| **Protocol / Implementation** | **Year** | **Creator**            | **Current Version** | **Primary Use Case**                    | **Encryption**            |
|-------------------------------|----------|------------------------|---------------------|-----------------------------------------|---------------------------|
| SMB          | 1983     | IBM (Barry Feigenbaum) | SMB 3.1.1 (2015)    | Windows, mixed-OS, NAS                  | Built-in (SMB 3.0+)      |
| NFS          | 1984     | Sun Microsystems       | NFSv4.2 (2016)      | Linux/Unix, HPC, VM/container storage   | Optional (Kerberos `krb5p`, RPC-over-TLS, or VPN) |
| AFS          | 1984     | Carnegie Mellon Univ.  | OpenAFS 1.8         | Universities, labs (CERN, MIT)          | Kerberos authentication; encryption configured separately |
| AFP          | 1988     | Apple                  | AFP 3.4             | Legacy macOS file sharing; replaced by SMB | Optional                  |
| 9P           | 1992     | Bell Labs (Plan 9)     | 9P2000              | VM/container file sharing (QEMU, WSL)   | None built-in             |
| CIFS         | 1996     | Microsoft              | Legacy SMB 1.0 dialect | Older Windows file sharing; succeeded by SMB 2 and later | None (deprecated) |
| SSHFS        | 2004     | Miklos Szeredi (FUSE)  | Uses SFTP over SSH  | Ad-hoc remote access and encrypted mounts | Always (SSH) |

> **Note:** SMB is the protocol family. CIFS is a specific legacy dialect of SMB 1.0, identified by Microsoft as the NT LM 0.12 dialect string. SSHFS is a FUSE client that mounts a remote directory over SSH.

**Managed network filesystem services:** Cloud providers offer managed file storage that speaks standard protocols. **Amazon EFS**, for example, provides scalable NFS-compatible file storage (NFSv4.0 and NFSv4.1) with encryption at rest and in transit.

### Distributed Filesystems

A **distributed filesystem** stores data across **multiple storage nodes** in a cluster. Clients see one directory tree, even though the files live on many machines.

<img src="../pics/distributed-fs.png" alt="Distributed filesystem architecture" width="700">

#### How a Distributed Filesystem Is Organized

Every distributed filesystem must solve two problems:

1. **Metadata** — track which files exist and where each file's data is stored.
2. **Data placement** — spread the file contents across many disks.

There are two common ways to organize those responsibilities:

| Architecture | Description | Examples |
|---|---|---|
| **Dedicated metadata servers** | Dedicated metadata servers manage the filesystem namespace and coordinate metadata operations. Separate storage services handle file data. A client first asks a metadata server where a file lives, then reads or writes the data on the storage nodes. | HDFS (NameNode + DataNodes), Lustre (metadata servers + object storage servers), CephFS (metadata servers + object storage daemons) |
| **Decentralized placement** | Clients compute where a file is stored, so a dedicated metadata server is unnecessary. | GlusterFS |

GlusterFS uses a **distributed hash table (DHT)**. A hash of the file name determines which **brick** receives the file. A brick is an exported directory on a storage node. A single node can host multiple bricks. In replicated or dispersed configurations, the hash may map to a group of bricks.

#### Common Distributed Filesystems

| **Filesystem**                        | **Year** | **Description**                                                            |
| ------------------------------------- | -------- | -------------------------------------------------------------------------- |
| DCE/DFS (Distributed File System)     | 1991     | Developed by Transarc as part of OSF's Distributed Computing Environment.  |
| Lustre                                | 2003     | A high-performance parallel filesystem for large-scale cluster computing.  |
| GlusterFS                             | 2006     | A scalable distributed filesystem for cloud and containerized environments.|
| CephFS                                | 2006     | A distributed filesystem built on the Ceph storage platform.               |
| HDFS (Hadoop Distributed File System) | 2006     | Built for large-scale sequential processing in the Hadoop ecosystem.       |

These filesystems differ in how closely they follow ordinary Unix file behavior. **POSIX (Portable Operating System Interface)** is the standard Unix file interface, including operations such as `open`, `read`, `write`, and hard links. CephFS, GlusterFS, and Lustre aim for POSIX-compatible access. HDFS is optimized for high-throughput sequential access: files are written once, later versions support appending, and hard links are omitted.

#### Durability and Fault Tolerance

Distributed filesystems are designed to scale across multiple storage nodes. With appropriate redundancy and high-availability configurations, they can tolerate certain node or device failures while maintaining service availability. Key mechanisms include:

- **Replication** — copying data to multiple nodes so that if one node fails, other copies remain available.
- **Erasure coding** — splitting data into fragments with parity information, so the original data can be reconstructed even if some fragments are lost. More storage-efficient than full replication.
- **Automatic data rebalancing** — redistributing data when nodes are added or removed to maintain even distribution and redundancy.

The trade-off is complexity: distributed systems require cluster coordination and specialized software, making them harder to deploy and manage than centralized solutions.

### Shared-Disk Cluster Filesystems

A **shared-disk cluster filesystem** gives multiple nodes access to the **same shared block storage**, typically a [SAN](01_storage.md#storage-area-network-san). Every node can read and write the same underlying disk. A **distributed lock manager (DLM)** coordinates access so that only one node modifies a given piece of data at a time.

<img src="../pics/distributed-fs-types.png" alt="Distributed vs shared-disk cluster filesystem architectures" width="700">

The diagram compares the two cluster designs. In a distributed filesystem, each node stores part of the data. In a shared-disk cluster filesystem, every node reaches the same block device, and locking keeps concurrent updates consistent.

| **Filesystem**                        | **Year** | **Description**                                                            |
| ------------------------------------- | -------- | -------------------------------------------------------------------------- |
| GFS / GFS2 (Global File System)       | 1996     | Developed at the University of Minnesota; later acquired by Red Hat. GFS2 uses a DLM to coordinate access. |
| OCFS2 (Oracle Cluster File System 2)  | 2004     | Developed by Oracle for Oracle RAC and general-purpose cluster storage.    |

### Pseudo and Memory-Based Filesystems

These filesystems present files and directories from kernel-generated or memory-backed structures. There are two subcategories:

- **Pseudo filesystems** expose kernel information and interfaces as files and directories. procfs (`/proc`) exposes process and system information. sysfs (`/sys`) exposes kernel objects, device attributes, and configuration interfaces. The kernel generates their contents on the fly when a program reads them. devtmpfs (`/dev`) provides kernel-managed device nodes that applications use to interact with device drivers.

- **Memory-based filesystems**, such as tmpfs, provide temporary file storage backed by virtual memory. tmpfs contents disappear on reboot. tmpfs can also use swap space, which may reside on disk, so the backing store is virtual memory: RAM plus swap. On many systems, `/run` and `/tmp` are tmpfs mounts.

> **Note:** Linux documentation also calls these **virtual filesystems**. That phrase is easy to confuse with the Linux **Virtual File System (VFS)**, the kernel abstraction layer described earlier. The VFS is an interface used by every filesystem driver. A pseudo filesystem is one kind of filesystem that the VFS can mount. See [VFS](13_ext_filesystem.md#virtual-file-system-vfs) and [Pseudo-filesystems](13_ext_filesystem.md#pseudo-filesystems). See [Mounting — Step 2: Virtual Filesystems](15_mounting.md#step-2-virtual-filesystems) for how these are mounted during boot.

### Overlay Filesystems

An **overlay filesystem** combines multiple directory trees into **one merged view**. A typical setup places a writable upper directory on top of a read-only lower directory. A read checks the upper layer first and continues to the lower layer if the entry is absent. Opening a lower-layer file for writing triggers a **copy-up**: the file is copied into the writable upper layer before the write is applied. Deleting a lower-layer file creates a **whiteout** entry in the upper layer that hides the file from the merged view without modifying the lower layer. An **opaque directory** in the upper layer hides the entire contents of the corresponding lower-layer directory. Container image layers use this model.

**Example:** OverlayFS, used by Docker and other container runtimes. See [OverlayFS](https://github.com/ManiAm/primer-virtualization/blob/master/docs/24_docker_image.md#how-it-works-overlayfs) for a walkthrough of Docker's use of OverlayFS.

### Media-Specialized Filesystems

Some filesystems are designed around the properties of a particular storage medium. The diagram groups these as media-specialized filesystems.

#### Flash-Optimized Filesystems

NAND flash differs from spinning disks in three important ways: a block must be erased before it can be rewritten, each cell supports a limited number of write cycles, and writes should be spread across the device (**wear leveling**) so that no cell wears out early.

- **Raw-flash filesystems** talk to bare NAND and include their own flash management, or sit on a thin management layer. They are used in embedded systems. **JFFS2** manages flash directly. **UBIFS** runs on **UBI** (Unsorted Block Images), which provides erase-block management and wear leveling.

- **FTL-aware filesystems** target devices that already contain a **Flash Translation Layer (FTL)** — firmware in SSDs, eMMC, and SD cards that maps logical blocks to flash pages and handles erase and wear leveling. These filesystems favor the sequential-write patterns that flash controllers handle efficiently. **F2FS** is a log-structured filesystem designed for this class of managed NAND device.

#### Optical Filesystems

Optical filesystems are designed for CDs, DVDs, and Blu-ray discs. **ISO 9660** is the common format for read-only media. **UDF** supports read-only, write-once, and rewritable discs such as CD-RW, DVD-RW, and BD-RE.

## Journaling

A **journaling filesystem** records pending changes in a separate structure called a **journal**, or log, before applying them to the main filesystem. If a crash or power failure interrupts a write, the filesystem uses the journal during recovery. In a typical redo-based journal, committed transactions are replayed and incomplete transactions are discarded. This allows the filesystem to recover a consistent state quickly, without requiring a full scan of every structure.

There are two levels of journaling:

| Journaling Level     | What is Logged                | Reliability | Performance |
|----------------------|-------------------------------|-------------|-------------|
| **Metadata-only**    | Directory structures, file attributes, allocation tables | Good | Faster, because fewer extra writes are required |
| **Full data + metadata** | All modified data blocks plus metadata | Higher | Slower, because data is written twice |

**Examples:**

- **NTFS** and **XFS** use metadata-only journaling.
- **ext3** and **ext4** support three journaling modes:

| ext3/ext4 Mode      | Metadata Journaled | Data Journaled | Write Ordering |
|----------------------|--------------------|----------------|----------------|
| `data=writeback`     | Yes                | No             | File data may reach disk after the metadata commit |
| `data=ordered` (default) | Yes            | No             | Associated data is written before the metadata commit |
| `data=journal`       | Yes                | Yes            | Data and metadata both pass through the journal |

Journaling is standard in modern traditional filesystems. FAT12, FAT16, FAT32, and ext2 rely on a full filesystem check after an unexpected shutdown. Journaling protects **filesystem consistency**. Application data that was still in memory, or that had not yet been written, can still be lost.

> **Note:** [Copy-on-write filesystems](#copy-on-write-cow-filesystems) such as ZFS, Btrfs, and APFS keep crash consistency by writing modified blocks to new locations and then committing the updated metadata. That commit is the consistency point. Some of these filesystems also keep a specialized log for durability. ZFS uses the **ZFS Intent Log (ZIL)** to record synchronous writes until the corresponding transaction group is committed.

## Typical Default System Filesystems

Linux distributions choose a default filesystem according to the distribution, edition, and installer settings. Other operating systems are more uniform. Common defaults:

| Operating System / Distribution          | Typical Default Filesystem    |
|------------------------------------------|-------------------------------|
| Ubuntu / Debian                          | ext4                          |
| Fedora Workstation                       | Btrfs                         |
| RHEL / Rocky Linux / AlmaLinux           | XFS                           |
| openSUSE                                 | Btrfs (root filesystem)       |
| ChromeOS                                 | ext4                          |
| Android                                  | F2FS or ext4                  |
| Windows (modern)                         | NTFS                          |
| Windows 98 / ME                          | FAT32                         |
| macOS (modern)                           | APFS                          |
| Mac OS X (older)                         | HFS+                          |
| iOS                                      | APFS                          |
| FreeBSD                                  | UFS or ZFS                    |
| Oracle Solaris (modern)                  | ZFS                           |

[← Previous: Partition Layout](07_partition_layout.md) | [Next: Disk Tools →](09_disk_tools.md)
