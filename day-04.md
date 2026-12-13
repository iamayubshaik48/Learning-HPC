# Day 4 — Slurm Workload Management

## 1. Why does HPC need a scheduler?

Imagine 100 researchers need 20 compute nodes. Without coordination, users could overload nodes, compete for memory and GPUs, or block each other. A workload manager accepts resource requests, queues jobs, applies policy and starts work when resources are available.

Slurm is an open-source workload manager used by many HPC clusters.

## 2. Slurm architecture

```mermaid
flowchart TB
  U[User] --> C[Login Node]
  C --> CTL[slurmctld: Controller]
  CTL --> N1[slurmd: Compute Node 1]
  CTL --> N2[slurmd: Compute Node 2]
  CTL --> N3[slurmd: Compute Node 3]
  CTL --> DB[slurmdbd: Accounting Service]
```
- `slurmctld`: central controller and scheduler.
- `slurmd`: node daemon that launches and monitors jobs on compute nodes.
- `slurmdbd`: optional accounting database daemon.
- `srun`: launches tasks, often within an allocation.
- `sbatch`: submits a batch script.
- `salloc`: requests an interactive allocation.

## 3. Key concepts

- **Job:** a unit of work submitted to Slurm.
- **Partition:** a configured set of nodes and policies (similar to a queue).
- **Node:** compute resource managed by Slurm.
- **Task:** a process instance launched for a job.
- **CPU request:** CPUs/cores allocated to the job.
- **Memory request:** RAM requested or limited for the job.
- **GPU request:** accelerator resources requested.
- **Wall time:** maximum allowed run duration.
- **Job state:** pending, running, completed, failed, cancelled, etc.

## 4. Common commands

```bash
sinfo                       # partition and node summary
squeue                      # queued and running jobs
squeue -u "$USER"            # your jobs
sbatch job.sh                # submit batch script
srun hostname                # launch a task, if permitted
salloc --time=00:10:00       # request interactive allocation
scancel <jobid>              # cancel a job
scontrol show job <jobid>    # detailed job information
scontrol show node <node>    # node information
sacct -j <jobid>             # accounting, if enabled
sstat -j <jobid>             # running job statistics, if enabled
```
Exact options and accounting availability depend on cluster configuration.

## 5. Example batch job

```bash
#!/bin/bash
#SBATCH --job-name=hello-hpc
#SBATCH --partition=compute
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=2G
#SBATCH --time=00:05:00
#SBATCH --output=hello-%j.out

echo "Job ID: $SLURM_JOB_ID"
echo "Running on: $(hostname)"
echo "CPUs allocated: $SLURM_CPUS_PER_TASK"
date
sleep 10
```
Submit with `sbatch hello.sh`. The partition name must exist on the target cluster. A local laptop without Slurm cannot submit this job unless Slurm has been installed and configured.

## 6. Resource request logic

Request what the application needs:
- Number of nodes.
- Tasks/processes.
- CPUs per task.
- Memory.
- GPUs.
- Wall time.
- Partition or account, if required.

Over-requesting resources can reduce cluster utilization and increase wait time. Under-requesting can cause poor performance or job termination. Measure representative runs and right-size requests.

## 7. Job states and pending reasons

Common states include:
- `PD`: pending.
- `R`: running.
- `CG`: completing.
- `CD`: completed.
- `F`: failed.
- `CA`: cancelled.
- `TO`: timeout.
- `OOM`: out-of-memory condition, depending on reporting.

A pending job is not necessarily broken. Inspect the reason:
```bash
squeue -j <jobid> -o "%.18i %.9T %.30R"
scontrol show job <jobid>
```

## 8. Scheduler policies

- **Priority:** determines which eligible job is considered first.
- **Fair-share:** balances access based on historical resource use or configured shares.
- **Backfill:** runs a lower-priority job when it will not delay a higher-priority reservation.
- **Preemption:** allows selected jobs to be interrupted according to policy.
- **QOS:** quality-of-service policy that can set limits and priorities.
- **Reservations:** resources held for a specific time or purpose.

## 9. Troubleshooting a failed job

1. Identify job ID and state.
2. Read standard output and error.
3. Inspect `sacct` and `scontrol show job`.
4. Check requested vs available CPU, memory, GPU and time.
5. Check application exit code and environment.
6. Check node health and filesystem/network errors.
7. Reproduce with a small safe test.
8. Document root cause and corrective action.

## 10. Interview script

"Slurm is a workload manager that schedules jobs across an HPC cluster. A user submits a job script with resource requirements such as nodes, tasks, CPUs, memory, GPUs and wall time. The Slurm controller evaluates the request against available resources and scheduling policy, then dispatches the work to compute nodes running slurmd. I use sinfo and squeue to inspect cluster and job status, scontrol for detailed state, sacct for accounting, and scancel to cancel jobs. For failures, I correlate scheduler state, job logs, resource limits and node health."

## 11. Practical lab

If you have access to an authorized Slurm training cluster:
1. Run `sinfo`.
2. Run `squeue -u "$USER"`.
3. Submit the sample batch job.
4. Inspect its output and final state.
5. Inspect accounting with `sacct`.

Without a Slurm cluster, read the script line by line and explain what each `#SBATCH` directive requests. Do not claim you submitted a real Slurm job if you only reviewed the script.

## 12. Interview questions

1. What is Slurm?
2. Explain slurmctld and slurmd.
3. What is a partition?
4. Difference between sbatch, srun and salloc?
5. What does PD mean?
6. Why might a job remain pending?
7. What is fair-share scheduling?
8. What is backfill?
9. How do you investigate an OOM job?
10. How can over-requesting CPU and memory affect cluster utilization?

**Suggested commit:** `Day 4: document Slurm workload management`
