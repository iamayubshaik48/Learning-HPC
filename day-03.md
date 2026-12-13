# Day 3 — HPC Hardware, Storage and Networking

## 1. Compute-node hardware

An HPC compute node commonly contains:
- One or more CPU sockets.
- Multiple CPU cores and memory channels.
- RAM sized for the workload.
- Optional GPUs and accelerator cards.
- Local boot or scratch disks.
- Network adapters (Ethernet and/or InfiniBand).
- PCIe buses, power supplies, fans and management interfaces.

The correct design depends on the application: CPU-heavy simulation, memory-heavy analytics, GPU training and low-latency MPI workloads have different needs.

## 2. CPU topology and NUMA

A multi-socket server may be divided into **NUMA (Non-Uniform Memory Access) nodes**. A CPU core can access local memory faster than memory attached to another socket. Poor CPU and memory placement can reduce performance.

```bash
lscpu
numactl --hardware       # if installed
numastat                 # if installed
```
Interview point: NUMA-aware placement can improve performance for memory-intensive applications. Do not assume all memory access has equal latency.

## 3. GPU fundamentals

A GPU contains many processing units designed to execute suitable operations in parallel. GPU workloads need compatible hardware, drivers, runtime libraries and application support.

NVIDIA checks:
```bash
lspci | grep -i nvidia
nvidia-smi
```
`nvidia-smi` reports GPU state, memory use, temperature, power and processes when the driver is working.

Key terms:
- CUDA: NVIDIA's parallel computing platform and programming model.
- VRAM: GPU memory.
- GPU utilization: proportion of time the GPU is busy; not by itself proof of good performance.
- PCIe: common host-to-device interconnect.
- NVLink: high-bandwidth interconnect available on supported NVIDIA platforms.

Driver, CUDA toolkit and application compatibility must be checked against vendor support matrices.

## 4. Storage types

| Type | What it means | HPC example |
|---|---|---|
| Local disk | Attached to one server | OS, temporary scratch |
| NAS | File storage over a network | Shared home/project data |
| SAN | Block storage over a storage network | Enterprise shared block volumes |
| NFS | Network File System protocol | Shared directories |
| Parallel filesystem | Multiple clients access data in parallel | Lustre, BeeGFS, GPFS/Spectrum Scale |

A parallel filesystem is designed for concurrent high-throughput access at scale. It still needs correct client configuration, network health, metadata capacity and workload tuning.

## 5. IOPS, throughput and latency

- **IOPS:** input/output operations per second.
- **Throughput:** amount of data transferred per second.
- **Latency:** time for an I/O operation to complete.
- **Metadata operations:** operations such as create, stat, open and directory lookup.

A workload with many small files may be metadata-bound even when bulk data bandwidth looks healthy.

## 6. RAID and data protection

RAID combines disks for performance, capacity or fault tolerance, depending on the RAID level. RAID is not a backup. Backups, snapshots, replication and recovery procedures address different failure scenarios.

Never create or rebuild arrays without confirming the exact device identities, data protection and maintenance procedure.

## 7. Networking: Ethernet and InfiniBand

- Ethernet is widely used for general networking and can also support HPC traffic.
- InfiniBand is a high-performance fabric designed for low latency and high throughput.
- RDMA (Remote Direct Memory Access) allows supported systems to transfer data with reduced CPU involvement.
- Latency matters for communication-heavy distributed workloads.
- Bandwidth matters for moving large data volumes.

Tools may include:
```bash
ip -s link
ethtool <interface>       # if installed
ibstat                    # InfiniBand tools, if installed
ibv_devinfo               # RDMA tools, if installed
```

## 8. Physical deployment lifecycle

1. Confirm rack, power, cooling and weight requirements.
2. Verify server model, CPU, RAM, GPU, disks and NIC bill of materials.
3. Rack mount using approved rails and safety procedures.
4. Connect power and network cables according to the cabling plan.
5. Validate BMC/iDRAC/iLO access and firmware/BIOS settings.
6. Install the approved Linux image.
7. Configure network, identity, time, storage and monitoring.
8. Install validated drivers and HPC software.
9. Run hardware and workload acceptance tests.
10. Document serials, firmware, cabling, IPs and operational handover.

## 9. Interview script

"An HPC node is designed around the workload. I validate CPU topology, NUMA layout, RAM capacity, GPU model and driver, storage devices and network adapters. For storage, I distinguish capacity from performance and look at throughput, IOPS, latency and metadata behavior. For cluster networking, I understand the role of Ethernet or InfiniBand and why RDMA and low latency matter for some MPI workloads. I complete deployment with firmware checks, OS installation, configuration, health validation and documentation."

## 10. Practical lab

On a Linux VM or workstation:
```bash
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
df -hT
ip -s link
lspci
```
If NVIDIA hardware and drivers are available:
```bash
nvidia-smi
```
Create a hardware inventory table. Do not benchmark shared production storage without permission; use a dedicated test filesystem for I/O tests.

## 11. Interview questions

1. What is NUMA and why does it matter?
2. What is the difference between CPU cores and GPU cores?
3. What is the purpose of `nvidia-smi`?
4. What is the difference between NAS and SAN?
5. What is a parallel filesystem?
6. Explain IOPS, throughput and latency.
7. What is InfiniBand?
8. What is RDMA?
9. Is RAID a backup?
10. What checks do you perform before handing over a newly deployed compute node?

**Suggested commit:** `Day 3: document HPC hardware storage and networking`
