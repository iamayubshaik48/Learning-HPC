# Day 5 — MPI, OpenMP, GPU and HPC Software

## 1. How applications use HPC

Hardware alone does not create performance. Applications must be designed or configured to use parallel resources effectively. A workload may be serial, shared-memory parallel, distributed-memory parallel, GPU-accelerated, or a combination.

## 2. MPI

**Message Passing Interface (MPI)** is a standard used by processes to communicate, often across multiple compute nodes. Each MPI process has its own address space and exchanges messages with other processes.

Typical use: a simulation is divided into domains, each process calculates part of the model, and processes exchange boundary data.

Conceptual diagram:
```mermaid
flowchart LR
  P1[MPI Rank 0] <--> P2[MPI Rank 1]
  P2 <--> P3[MPI Rank 2]
  P3 <--> P4[MPI Rank 3]
  P1 <--> P4
```
MPI concepts: rank, communicator, message, collective operation, latency and communication overhead.

## 3. OpenMP

OpenMP is an API for shared-memory parallel programming, commonly used to create threads within a node. Threads share process memory, unlike separate MPI processes.

Many applications combine MPI between nodes and OpenMP threads within each node.

## 4. MPI vs OpenMP

| Feature | MPI | OpenMP |
|---|---|---|
| Parallel model | Message passing | Shared memory / threads |
| Common scope | Across nodes and within nodes | Usually within one node |
| Memory | Separate process address spaces | Shared process address space |
| Main overhead | Communication and synchronization | Thread synchronization and memory contention |

## 5. GPU computing and CUDA

A GPU accelerates suitable highly parallel operations. CUDA is NVIDIA's programming platform and ecosystem for GPU computing. A program needs compatible hardware, drivers, runtime and libraries.

A job may request GPUs through the scheduler, for example with a site-specific Slurm option such as `--gpus=1`. The exact GRES/TRES configuration and syntax must be confirmed with the cluster administrator.

## 6. Compilers and libraries

- GCC: GNU compiler collection.
- Intel oneAPI: Intel development tools and libraries.
- NVIDIA HPC SDK (NVHPC): NVIDIA compilers and HPC tools.
- BLAS: basic linear algebra operations.
- LAPACK: numerical linear algebra routines.
- FFT libraries: fast Fourier transform implementations.
- CUDA libraries: GPU-accelerated math and communication libraries.

Compiler flags and library versions can change numerical behavior and performance. Record module versions and build options for reproducibility.

## 7. Environment modules / Lmod

HPC systems often provide multiple versions of compilers and libraries. Environment Modules or Lmod allow users to load a software stack for a particular job.

Common commands:
```bash
module avail
module list
module show gcc
module load gcc
module unload gcc
module purge
```
Availability and module names are site-specific.

## 8. Application deployment lifecycle

1. Confirm application requirements and supported OS.
2. Confirm compiler, MPI, CUDA and library compatibility.
3. Build or install in a controlled environment.
4. Validate dependencies and environment modules.
5. Run a small correctness test.
6. Run a representative performance test.
7. Document versions, build flags and known limitations.
8. Publish through an approved software deployment process.

## 9. FlexLM / license management basics

Some commercial engineering and EDA applications use floating network licenses. A license server manages a pool of entitlements. Users check out a license feature while using an application and return it when finished.

Important concepts:
- License feature and entitlement.
- License checkout and check-in.
- License server availability.
- Vendor daemon.
- License capacity and contention.
- Queueing or retry behavior in the application.

A cluster can have idle CPUs while jobs wait for scarce software licenses. Therefore, compute utilization and license utilization must be analyzed together. Do not expose license keys or server secrets in GitHub.

## 10. Interview script

"HPC applications use different parallel models. MPI enables processes to communicate across nodes, while OpenMP uses threads that share memory within a node. GPU-enabled applications offload suitable calculations to accelerators using technologies such as CUDA. The software stack also includes compilers, MPI implementations and optimized libraries. On shared clusters, environment modules help users select compatible versions. For commercial EDA tools, floating license capacity can become a bottleneck even when compute resources are available."

## 11. Practical lab

On a Linux machine:
```bash
gcc --version
which mpicc || true
which mpirun || true
which nvcc || true
module avail 2>/dev/null | head
```
These commands check whether tools are installed; absence does not mean the system is broken. If MPI is installed, use an approved training example to compile and run a small program. Do not install drivers or change cluster-wide software without authorization.

## 12. Interview questions

1. What is MPI?
2. What is an MPI rank?
3. What is OpenMP?
4. Explain MPI vs OpenMP.
5. What is CUDA?
6. Why do compiler and library versions matter?
7. What are environment modules?
8. What is a floating license?
9. How can license contention affect throughput?
10. What is a reproducible software environment?

**Suggested commit:** `Day 5: document MPI OpenMP GPU and HPC software`
