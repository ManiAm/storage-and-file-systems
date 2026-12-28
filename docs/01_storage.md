# Storage Types and Architectures

Storage systems can be classified along three complementary dimensions, each describing a different aspect of how the system works:

| Dimension          | Question it answers                                 | Categories |
|------------------- |-----------------------------------------------------|------------|
| **Access Model**   | *What unit of data does the client read and write?* | Block, File, Object |
| **Connectivity**   | *How does the client reach the storage?*            | Direct-Attached (DAS), Networked (SAN, NAS, API) |
| **Implementation** | *How is the storage organized internally?*          | Centralized, Distributed |


## Storage Access Models

The most fundamental classification — it determines how applications interact with the storage system.

### Block Storage

Block storage presents data as fixed-size logical **blocks** (typically 512 bytes or 4 KiB). There is no concept of files or directories at this level — just numbered blocks on a device, each identified by a unique address.

Each block's address is called a **Logical Block Address (LBA)**. LBA presents storage as a simple, linear sequence of numbered blocks starting at zero, regardless of how the data is physically organized on the device.

> Before LBA, hard disk drives used **CHS (Cylinder-Head-Sector)** addressing, which identified sectors using three coordinates tied to the disk's physical geometry. LBA replaced CHS because it simplifies addressing, avoids historical capacity limitations, and works independently of the underlying storage technology — whether an HDD, SSD, or virtual storage device.

A filesystem (such as ext4, NTFS, or APFS) can be layered on top to organize blocks into files and directories, though some applications (such as databases) can also access raw block devices directly. See [File Systems — Traditional (Local)](08_file_systems.md#traditional-local-filesystems) for a comparison of these filesystems.

| Access unit        | Typical interfaces and protocols | Examples |
|--------------------|----------------------------------|----------|
| Addressable blocks | SATA, SAS, NVMe, iSCSI, FC, NVMe-oF | Local SSD, AWS EBS, Ceph RBD |

> File and object storage systems typically run on top of block-addressable devices (HDDs, SSDs), though abstractions can be layered in different ways — for example, Ceph builds both block and file storage on top of its distributed object store, RADOS. See [Why Categories Overlap](#why-categories-overlap) for more on how these layers relate.

### File Storage

File storage presents data as **files and directories** organized in a hierarchical tree. Applications interact with it through standard filesystem operations — `open`, `read`, `write`, `close` — using a POSIX or similar API. The storage system handles the mapping from filenames to blocks internally.

| Access unit | Typical interfaces | Examples |
|---|---|---|
| Files and directories | POSIX API, NFS, SMB/CIFS | ext4, Amazon EFS, CephFS |

File storage can be local (a filesystem on a directly attached disk) or remote (accessed over the network via protocols like NFS or SMB). For a comparison of network file protocols, see [File Systems — Network](08_file_systems.md#network-filesystems-and-file-access-protocols).

### Object Storage

Object storage organizes data as **objects**. Each object consists of three parts:

1. **Data** — the actual content (e.g., a photo or log file).
2. **Metadata** — descriptive attributes (e.g., creation date, content type, custom tags).
3. **Object key** — an identifier that is unique within its containing bucket or namespace.

<img src="../pics/storage-obj.png" alt="Object Storage diagram" width="600">

Objects live in a **flat namespace** — unlike a traditional filesystem with nested folders, all objects in a bucket or container sit at the same level, each identified by its key. Hierarchical paths can be simulated using key prefixes (e.g., `photos/2024/vacation.jpg`), and some modern services also support native hierarchical namespaces (e.g., Amazon S3 directory buckets, Azure Data Lake Storage).

Clients most commonly interact with object storage through **RESTful API calls** (PUT, GET, DELETE) over HTTP/HTTPS. Some implementations also provide native client libraries (e.g., Ceph's `librados`) for direct programmatic access.

| Access unit | Typical interfaces | Examples |
|---|---|---|
| Objects (data + metadata + key) | REST API (HTTP PUT/GET/DELETE, S3 API) | Amazon S3, Azure Blob Storage, MinIO |

Object storage is optimized for **whole-object writes and reads** rather than frequent in-place updates, although some implementations support append operations and partial updates. Rich, customizable metadata enables lifecycle management and policy-based automation — making object storage a cornerstone of modern cloud infrastructure.

Object storage systems are almost always distributed — they scale horizontally and use replication or erasure coding for durability. See [Distributed Storage](#distributed-storage) for details on these mechanisms.

The following table lists some widely used object storage platforms and services:

| **Service / Platform**     | **Description**                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Ceph (RADOS Gateway)       | Ceph's object storage interface, providing S3 and Swift compatible APIs.                 |
| Amazon S3                  | Scalable object storage by AWS with high durability and availability.                    |
| Azure Blob Storage         | Microsoft's cloud-based object storage with block, append, and page blob types.          |
| Google Cloud Storage       | Object storage with multi-region, nearline, and coldline tiers for cost efficiency.      |
| OpenStack Swift            | Open-source distributed object storage for large-scale deployments.                      |
| MinIO                      | Open-source, S3-compatible object storage for private cloud and on-premises environments.|
| IBM Cloud Object Storage   | IBM's managed object storage service, built on Cleversafe's dispersed storage technology.|

**Typical use cases:** media storage, backups and archives, data lakes, static website hosting, and large-scale log aggregation.


## Storage Connectivity

How the client reaches the storage — directly attached or over a network.

### Direct-Attached Storage (DAS)

Direct-Attached Storage refers to any storage device that connects directly to a single host computer, without any intervening network. Think of the hard drive or SSD inside your laptop — that is DAS.

<img src="../pics/storage-das.png" alt="Direct-Attached Storage diagram" width="500">

Common interfaces include:

- **IDE/ATA** (1986) — an older parallel interface, largely replaced by SATA.
- **SATA** (Serial ATA, 2003) — the most common interface for consumer HDDs and SSDs.
- **SAS** (Serial Attached SCSI, 2004) — an enterprise-grade interface designed for server and storage workloads, supporting features such as dual-port connectivity.
- **NVMe** (Non-Volatile Memory Express, 2011) — a high-speed interface that uses the PCIe bus, either through a direct slot (M.2, add-in card) or a cable (U.2, OCuLink).

DAS provides **block-level** access. It generally avoids network-related latency, though actual performance depends on the device and interface. However, it has limited scalability — only the directly connected system can access the data.

**Typical use cases:** boot drives, local application storage, and single-server workloads.

### Storage Area Network (SAN)

A Storage Area Network is a specialized storage network designed to give multiple servers **block-level** access to shared storage. SANs may use dedicated or shared networking infrastructure. It separates storage from individual hosts, allowing centralized management and flexible provisioning.

<img src="../pics/storage-san.png" alt="Storage Area Network diagram" width="500">

Common SAN technologies include:

- **Fibre Channel (FC, 1994)** — a high-speed, low-latency protocol purpose-built for storage traffic.
- **iSCSI** (Internet SCSI, 2003) — carries SCSI commands over standard TCP/IP networks, making it more affordable than FC.
- **FCoE** (Fibre Channel over Ethernet, 2009) — combines Fibre Channel with Ethernet to reduce cabling complexity.
- **NVMe-oF** (NVMe over Fabrics, 2016) — extends the NVMe protocol across a network fabric (RDMA, Fibre Channel, or TCP), delivering near-local NVMe performance over a SAN.

Remote storage volumes appear to each server as if they were local disks, so any standard filesystem can be layered on top. However, concurrent writable access to the **same volume** from multiple hosts requires a cluster filesystem (such as GFS2 or OCFS2) or another appropriate coordination mechanism to prevent data corruption.

**Typical use cases:** databases, virtual machines, clustered applications, and workloads that demand high throughput, low latency, and redundancy.

> **Note — The role of RDMA in SANs:**
> Some SAN protocols can run over **RDMA** (Remote Direct Memory Access) transports such as **InfiniBand**, **RoCE** (RDMA over Converged Ethernet), or **iWARP**. RDMA largely bypasses the conventional CPU-driven networking and memory-copy path during data transfer, allowing one server to read from or write to another server's memory with minimal software overhead. CPUs and software are still involved in connection setup and management, and the target storage controller must still process storage commands and perform I/O — but the network data path itself avoids the usual copy and context-switch costs. This results in low latency and high throughput, which is critical for latency-sensitive workloads like databases, real-time analytics, and AI/ML training. InfiniBand is common in HPC and data center environments, while RoCE brings RDMA capabilities to Ethernet infrastructure.
>
> NVMe-oF supports multiple transports: **NVMe/RDMA** (over RoCE, InfiniBand, or iWARP), **NVMe/TCP** (over standard TCP/IP), and **NVMe/FC** (over Fibre Channel). Not all NVMe-oF deployments use RDMA.

> **Note — AWS EBS:**
> AWS EBS (Elastic Block Store) is sometimes listed alongside traditional SANs because it provides network-attached block storage. However, EBS is a managed cloud service — not a traditional SAN with Fibre Channel or iSCSI hardware. It uses AWS's internal network fabric to present block volumes to EC2 instances.

### Network-Attached Storage (NAS)

Network-Attached Storage operates at the **file level**. Instead of exposing raw disk blocks, a NAS device has its own operating system and filesystem. Clients interact with it through familiar file operations — open, read, write, and delete — over the network.

<img src="../pics/storage-nas.png" alt="Network-Attached Storage diagram" width="500">

NAS uses a client–server architecture: the NAS server hosts the filesystem and grants access through standard network protocols, predominantly **NFS** and **SMB/CIFS**. For a detailed comparison of network filesystem protocols, see [File Systems — Network](08_file_systems.md#network-filesystems-and-file-access-protocols).

Because the NAS device manages file permissions, directory structures, and data sharing on behalf of clients, it is often simpler to deploy for shared-file workloads. Performance depends on the protocol, hardware, network, and workload — modern NAS systems can deliver very high throughput, especially with NFS over RDMA or high-speed Ethernet.

**Typical use cases:** shared file access, enterprise file shares, home directories, backups, and media streaming.


## Storage Implementation Architectures

How the storage is organized internally — on a single system or spread across many.

### Centralized Storage

Centralized storage concentrates storage management within a **single system or tightly coupled set of controllers**. Most traditional NAS appliances (Synology, QNAP) and local filesystems (ext4 on a single disk) are centralized. Enterprise centralized storage arrays can include redundant controllers, power supplies, disks, and network paths to improve availability.

Centralized storage is simpler to deploy and manage, but scalability remains bounded by the architecture of that system.

### Distributed Storage

In a distributed architecture, data is spread across **multiple cooperating nodes**. The cluster presents a unified view to clients while handling replication, fault tolerance, and load balancing internally.

Distributed storage is **not limited to filesystems**. It can provide block, file, or object access:

| Access model | Distributed examples |
|---|---|
| Block | Ceph RBD, AWS EBS |
| File | CephFS, GlusterFS, Lustre, HDFS |
| Object | Ceph RADOS Gateway, MinIO, Amazon S3 |

<img src="../pics/distributed-fs.png" alt="distributed storage architecture" width="700">

**Distributed Filesystem Architectures**

Distributed filesystems must solve two problems: tracking **where** each file lives across the cluster, and storing the **actual data** across many disks. Common architectures include:

| Architecture | Description | Examples |
|---|---|---|
| **Dedicated metadata servers** | Metadata and data operations are handled by separate components. Metadata can be served by one or multiple active servers. | HDFS (NameNode + DataNodes), Lustre (MDS + OSS), CephFS (MDS + OSD) |
| **Decentralized file placement** | Hash-based placement and distributed metadata eliminate the need for a dedicated metadata server. | GlusterFS (DHT + Bricks) |
| **Shared-disk** | Multiple hosts access shared block storage and coordinate filesystem access using distributed locking. The underlying storage itself is not necessarily distributed. | GFS2, OCFS2 |

For a comparison of distributed filesystems, see [File Systems — Distributed](08_file_systems.md#distributed-and-cluster-filesystems).

**Durability and Fault Tolerance**

Distributed systems are built to handle **petabyte-scale data** and tolerate node failures without service interruption. Key mechanisms include:

- **Replication** — copying data to multiple nodes so that if one node fails, other copies remain available.
- **Erasure coding** — splitting data into fragments with parity information, so the original data can be reconstructed even if some fragments are lost. More storage-efficient than full replication.
- **Automatic data rebalancing** — redistributing data when nodes are added or removed to maintain even distribution and redundancy.

The trade-off is complexity: distributed systems require cluster coordination and specialized software, making them harder to deploy and manage than centralized solutions.

> **Note — Not all distributed filesystems provide full POSIX semantics.** CephFS, GlusterFS, and Lustre aim for POSIX-compatible filesystem access. HDFS instead prioritizes high-throughput sequential access and does not support arbitrary in-place writes or hard links, although it supports append operations, truncation, and POSIX-style permissions with optional ACLs.

**Typical use cases:** HPC (High-Performance Computing), AI/ML training, large-scale analytics, and cloud-native workloads where distributed computation and massive datasets are the norm.


## Why Categories Overlap

A single storage system can be described along all three dimensions. **Ceph** is the clearest example:

| Ceph Component | Access Model | Connectivity | Implementation |
|---|---|---|---|
| **Ceph RBD** | Block | Networked | Distributed |
| **CephFS** | File | Networked | Distributed |
| **RADOS Gateway** | Object | Networked (S3/Swift API) | Distributed |

All three components share the same underlying RADOS cluster — a pool of OSDs (Object Storage Daemons) running on cooperating nodes with locally attached disks (DAS). This shows how DAS, distributed storage, block, file, and object storage can coexist at different layers of a single system.

Similarly, a NAS appliance might use DAS internally (local disks) while providing file-level access over the network. And a cloud provider like AWS builds block storage (EBS), file storage (EFS), and object storage (S3) on top of distributed infrastructure.

Understanding storage along these three dimensions — rather than as a flat list of types — provides a more accurate foundation for evaluating and designing storage systems.


[Next: HDD Structure →](02_hdd_structure.md)
