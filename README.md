# Day 1 — HPC Fundamentals

## 1. What is HPC?

**Simple definition:** High Performance Computing (HPC) means using many powerful computing resources together to solve a problem faster, or to solve a problem too large for one computer.

A normal laptop may process a workload in hours or days. An HPC cluster divides suitable work across multiple compute nodes, CPUs and GPUs. The nodes communicate over a network and may access shared high-performance storage.

**Analogy:** One person sorting a million documents is slow. A team splits the documents into batches, works at the same time, and combines the results. That is the basic idea of parallel computing. Coordination and communication also take time, so adding more computers does not always make a job proportionally faster.

## 2. Why organizations use HPC

- Weather and climate modelling.
- Drug discovery, genomics and medical research.
- Computational fluid dynamics and engineering simulations.
- Electronic Design Automation (EDA): chip design, verification and simulation.
- AI/ML training and large-scale inference.
- Physics, astronomy and seismic analysis.

HPC is selected when workloads need substantial compute, memory bandwidth, fast data access, or parallel execution.

## 3. HPC vs a normal server vs cloud

| Environment | Main idea | Typical use |
|---|---|---|
| General-purpose server | One system serves an application or users | Web, database, business apps |
| HPC cluster | Multiple coordinated systems execute compute-heavy workloads | Simulation, EDA, research |
| Cloud HPC | HPC resources are provisioned from a cloud provider | Elastic/burst capacity, temporary projects |

Cloud and HPC are not opposites. An HPC cluster can run on-premises, in the cloud, or in a hybrid design.

## 4. What is an HPC cluster?

A **cluster** is a group of connected computers managed as a coordinated computing environment.

Common components:
- **Head/login node:** user access, job submission and management tools. It is generally not intended for heavy production computation.
- **Management node/services:** provisioning, monitoring, configuration, identity and administration. Exact design varies.
- **Compute nodes:** run users' actual workloads.
- **Storage:** holds home directories, project data, application files and job output.
- **High-speed network:** connects nodes and storage.
- **Scheduler:** queues jobs and allocates available resources.

### Architecture diagram
```mermaid
flowchart TB
  U[Researchers / Engineers] --> L[Login Node]
  L --> S[Scheduler: Slurm]
  S --> C1[Compute Node 1]
  S --> C2[Compute Node 2]
  S --> C3[GPU Compute Node]
  C1 <--> N[Cluster Network]
  C2 <--> N
  C3 <--> N
  N <--> FS[Shared Storage: NFS / Lustre / BeeGFS]
  M[Management & Monitoring] --> L
  M --> C1
  M --> C2
  M --> C3
```

## 5. CPU, core, thread, RAM and GPU

- **CPU:** the processor package that executes instructions.
- **Core:** an independent processing unit within a CPU.
- **Hardware thread:** a logical execution context exposed by technologies such as SMT/Hyper-Threading. It is not always equal to a physical core in performance.
- **RAM:** fast, temporary working memory used by running programs.
- **GPU:** a processor designed for high-throughput parallel operations. It is useful for suitable workloads, not automatically faster for every task.
- **VRAM:** memory on or associated with a GPU, used for data the GPU processes.

Example: A node with 2 CPU sockets, 32 physical cores per socket and 2 hardware threads per core may expose 128 logical CPUs. The exact topology should be checked, not assumed.

Useful commands:
```bash
lscpu
free -h
nproc
lspci | grep -i -E 'vga|3d|nvidia'
```

## 6. Serial vs parallel processing

- **Serial:** one sequence of work executes step by step.
- **Parallel:** a problem is split into parts that execute at the same time.
- **Distributed computing:** work executes across multiple networked systems; communication is required.
- **MPI:** commonly used for communication between processes, often across nodes.
- **OpenMP:** commonly used for shared-memory parallelism within a node.
- **GPU computing:** moves suitable parallel work to a GPU.

Parallel speedup is limited by serial work, communication, synchronization, data movement and resource contention. Amdahl's Law explains why the non-parallel part limits total speedup.

## 7. Important HPC vocabulary

| Term | Meaning |
|---|---|
| Node | One server in the cluster |
| Cluster | Connected group of managed nodes |
| Workload | The work submitted to the cluster |
| Job | A scheduler-managed request to run work |
| Queue/partition | A pool or policy grouping of resources |
| Throughput | Number of jobs/work units completed per time |
| Latency | Time taken for an operation or response |
| Bandwidth | Amount of data transferred per unit time |
| Utilization | How much of a resource is being used |
| Scalability | How performance changes as resources increase |
| Checkpoint | Saved application state used to resume work |

## 8. Interview script — say it naturally

"High Performance Computing is a way of combining multiple computing resources to solve large and complex problems efficiently. Instead of relying on one server, an HPC environment uses a cluster made up of login or head nodes, compute nodes, shared storage, high-speed networking and a workload scheduler such as Slurm. Users submit jobs, and the scheduler allocates CPU, memory or GPU resources on compute nodes. HPC is used in scientific research, weather forecasting, EDA, engineering simulations and AI/ML. The key objective is to improve compute capability, throughput and time to solution."

## 9. Practical lab

On a Linux machine or VM, collect a basic system inventory:
```bash
hostname
uname -a
lscpu
free -h
lsblk
df -h
ip -br address
```
Write down:
1. Number of logical CPUs.
2. CPU model and socket/core layout.
3. Total and available RAM.
4. Filesystems and free space.
5. Network interfaces and IP addresses.

Do not claim this single machine is an HPC cluster. It is a way to learn node-level inventory.

## 10. Interview questions

1. What is HPC?
2. Why do we need an HPC cluster instead of one large server?
3. What is the difference between a login node and a compute node?
4. What is the role of a scheduler?
5. What is the difference between a CPU core and a hardware thread?
6. Why is a GPU useful for some HPC workloads?
7. What is parallel computing?
8. Does adding more nodes always make a job faster? Why not?

## 11. GitHub evidence to publish

- Your own cluster architecture diagram (edit the Mermaid diagram).
- Output of `lscpu`, `free -h`, `lsblk` and `df -h` with sensitive details removed.
- A short explanation of one real HPC use case.
- Your answers to the eight interview questions.

**Suggested commit:** `Day 1: document HPC fundamentals and cluster architecture`
