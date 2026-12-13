# Day 6 — HPC Monitoring, Troubleshooting and Optimization

## 1. Operations mindset

The goal is not simply to keep nodes online. The goal is to deliver reliable job completion, predictable performance, fair access and efficient use of compute, storage, network and licenses.

Track both infrastructure health and workload outcomes.

## 2. What to monitor

| Layer | Useful signals |
|---|---|
| Node / CPU | load, utilization, run queue, temperature, throttling |
| Memory | used/available, swap, page faults, OOM events |
| GPU | utilization, VRAM, temperature, power, ECC errors |
| Storage | capacity, inode use, latency, throughput, IOPS, metadata |
| Network | errors, drops, bandwidth, latency, link state |
| Scheduler | queued/running jobs, wait time, failures, node states |
| Application | runtime, throughput, checkpoints, exit code |
| License | available features, checkout failures, wait time |

A single metric rarely proves root cause. Correlate timestamps across layers.

## 3. Monitoring tools

- `top`, `htop`, `vmstat`, `iostat`, `sar`: Linux resource visibility.
- `nvidia-smi`: NVIDIA GPU status.
- Slurm commands and accounting: job and node status.
- Prometheus: metrics collection and time-series storage.
- Grafana: dashboards and visualization.
- Alertmanager: routes alerts from Prometheus.
- Node Exporter: exports host metrics.
- DCGM Exporter: exposes NVIDIA GPU metrics where deployed.
- Cluster management suites may add hardware telemetry and job accounting.

## 4. Troubleshooting framework

Use a repeatable method:
1. **Define impact:** which users, jobs, nodes or applications are affected?
2. **Establish timeline:** when did it start, and what changed?
3. **Scope:** one job, one node, one partition, storage, network or whole cluster?
4. **Collect evidence:** logs, metrics, scheduler state, error messages.
5. **Form hypotheses:** CPU, memory, GPU, I/O, network, license, software.
6. **Test safely:** compare healthy vs affected systems; use a small reproduction.
7. **Mitigate:** restore service with approved low-risk action.
8. **Find root cause:** distinguish trigger from underlying weakness.
9. **Prevent recurrence:** monitoring, capacity, configuration, automation or documentation.
10. **Verify:** confirm jobs complete and metrics return to expected behavior.

## 5. Common incident scenarios

### Scenario A: Job is pending
Check:
```bash
squeue -j <jobid> -o "%.18i %.9T %.30R"
scontrol show job <jobid>
sinfo -Nel
```
Possible causes: insufficient resources, partition limits, account/QOS limits, reservation, priority or unavailable nodes. Do not assume the scheduler is broken.

### Scenario B: Job is slow
Check application runtime history, CPU usage, memory pressure, GPU activity, I/O wait, storage latency, network performance and license wait. Compare the same workload against a known-good run.

### Scenario C: Node is down or drained
Inspect Slurm node reason and system logs. Check power/BMC health, kernel errors, filesystem mounts, network links and daemon status. Follow the site's node recovery procedure before returning it to service.

### Scenario D: Out of memory
Inspect job memory request and peak usage, application logs, cgroup/job accounting data and node memory pressure. Right-size the request or fix an application leak. Increasing memory blindly may only hide the underlying issue.

### Scenario E: Storage is slow
Separate capacity from performance. Check filesystem health, client and server metrics, metadata load, network errors, file-size patterns and concurrent job activity. Avoid running disruptive benchmarks on shared storage.

## 6. HPC performance concepts

- **Strong scaling:** fixed problem size, increase resources.
- **Weak scaling:** increase problem size with resources.
- **Speedup:** serial runtime divided by parallel runtime.
- **Efficiency:** speedup divided by number of processing elements.
- **Throughput:** completed jobs per time period.
- **Queue wait time:** time between submission and execution.
- **Utilization:** fraction of available resource capacity in use.

High CPU utilization is not automatically good. A job may be busy but making little useful progress due to I/O wait, synchronization, memory bandwidth limits or inefficient code.

## 7. Scheduler optimization

Potential improvements:
- Better resource requests based on observed usage.
- Separate partitions for different workload classes.
- Appropriate wall-time limits.
- Fair-share and QOS tuning.
- Backfill-friendly job sizing.
- Identify fragmented resources and idle capacity.
- Improve user guidance and job templates.

Change scheduling policy only with workload data, stakeholder input and controlled testing.

## 8. Root-cause analysis template

```text
Incident:
Impact:
Start/end time:
Affected users/jobs/nodes:
Symptoms:
Timeline:
Evidence collected:
Root cause:
Contributing factors:
Mitigation:
Permanent corrective action:
Validation:
Owner and due date:
```

## 9. Interview script

"For HPC operations, I monitor the full workload path: compute nodes, CPU and memory, GPUs, storage, network, scheduler and application behavior. When a job is slow or pending, I first establish scope and collect evidence rather than changing settings immediately. I correlate Slurm state and accounting with OS metrics, GPU telemetry, storage performance and application logs. After mitigation, I document root cause, corrective action and validation. Optimization should improve job throughput and time to solution without compromising fairness or reliability."

## 10. Practical lab

On a test Linux system, collect:
```bash
uptime
top -b -n 1 | head -20
free -h
vmstat 1 5
df -h
df -i
ip -s link
```
Write a short incident report for one observed condition (or a clearly labelled simulated scenario). State what evidence you would need before concluding root cause.

## 11. Interview questions

1. What is the difference between monitoring and observability?
2. How do you troubleshoot a slow HPC job?
3. What would you check when a Slurm job is pending?
4. How do you investigate an OOM event?
5. What is strong scaling vs weak scaling?
6. Why is high CPU utilization not always a sign of good performance?
7. How can storage metadata become a bottleneck?
8. How can license contention reduce throughput?
9. What is an RCA?
10. How would you improve cluster utilization safely?

**Suggested commit:** `Day 6: document HPC monitoring troubleshooting and optimization`
