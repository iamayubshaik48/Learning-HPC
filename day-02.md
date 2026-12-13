# Day 2 — Linux Administration for HPC

## 1. Why Linux is important in HPC

Linux is widely used in HPC because it is configurable, scriptable, supports high-performance networking and storage, and has a large ecosystem of scientific and engineering software. Administrators use it to prepare nodes, manage users, deploy software, monitor resources and troubleshoot failures.

## 2. Linux architecture

```mermaid
flowchart TB
  A[Users / Applications] --> B[Shell and System Libraries]
  B --> C[System Calls]
  C --> D[Linux Kernel]
  D --> E[CPU / Memory / Storage / Network / Devices]
```
The **kernel** manages CPU scheduling, memory, devices, filesystems and networking. The **shell** accepts commands. User applications request kernel services through system calls.

## 3. Distributions and package managers

- RHEL: enterprise Linux, commonly managed with `dnf` or `yum`.
- Rocky Linux / AlmaLinux: RHEL-compatible community distributions.
- Ubuntu: Debian-based; uses `apt`.
- CentOS Linux is end-of-life; CentOS Stream is a different upstream development distribution. Confirm lifecycle before selecting an OS.

Examples:
```bash
cat /etc/os-release
# RHEL-family
sudo dnf install <package>
sudo dnf update
# Ubuntu/Debian
sudo apt update
sudo apt install <package>
```
Use the organization's approved repositories and change process on managed systems.

## 4. Users, groups and permissions

Linux uses users and groups to control access. Basic permissions are read (`r`), write (`w`) and execute (`x`) for owner, group and others.

```bash
whoami
id
getent passwd username
getent group groupname
ls -l
chmod 750 script.sh
chown user:group script.sh
sudo -l
```
`750` means owner has read/write/execute, group has read/execute, others have no permissions. Avoid broad permissions such as `chmod -R 777`.

HPC example: project data may be owned by a research group, with group permissions allowing collaborators to read and write shared files.

## 5. Processes, services and logs

```bash
ps -ef
top
htop                 # if installed
pgrep -a processname
kill -TERM <pid>
systemctl status sshd
systemctl list-units --type=service
journalctl -u sshd --since "1 hour ago"
```
Use `SIGTERM` first for a graceful stop. `SIGKILL` (`kill -9`) prevents cleanup and should be a last resort.

## 6. Memory, CPU and disk checks

```bash
lscpu
uptime
free -h
vmstat 1 5
df -h
df -i
lsblk
iostat -xz 1 5     # requires sysstat
du -sh /path
```
- `df -h`: filesystem capacity.
- `df -i`: inode usage.
- `du`: directory space usage.
- `iostat`: device I/O statistics.
- `vmstat`: CPU, memory, swap and process activity.

A full filesystem and exhausted inodes are different problems.

## 7. Filesystems, mounts and LVM basics

A disk can be partitioned, formatted with a filesystem and mounted into the Linux directory tree.

```bash
lsblk -f
findmnt
mount
df -hT
```
LVM concepts:
- **PV:** physical volume.
- **VG:** volume group, a pool of storage.
- **LV:** logical volume created from the pool.
- **Filesystem:** structure such as XFS or ext4 created on a block device.

Do not format, resize or mount production storage without an approved procedure and verified backups.

## 8. Networking and remote access

```bash
ip -br addr
ip route
ss -tulpn
getent hosts hostname
ping -c 3 hostname
ssh user@host
```
SSH provides encrypted remote access. HPC clusters may use SSH from a login node to access approved systems. Compute nodes are often restricted to reduce risk and protect workload scheduling.

Check:
- DNS resolution.
- Routing and firewall policy.
- Interface state and IP configuration.
- SSH service and authentication.
- Time synchronization (for example, `chronyd` on RHEL-family systems).

## 9. Shell scripting basics

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Host: $(hostname)"
echo "Date: $(date -Is)"
echo "CPU count: $(nproc)"
free -h
df -h /
```
`set -euo pipefail` helps scripts fail on errors, unset variables and failed pipeline components. Test scripts before operational use.

## 10. Interview script

"Linux is the foundation of many HPC environments. I use Linux administration skills to validate server readiness, manage users and permissions, configure filesystems and networking, deploy packages, and monitor CPU, memory and disk health. For troubleshooting, I start by defining the symptom, checking system and service logs, reviewing resource utilization, and comparing the affected node with a healthy node. I make controlled changes and validate the result."

## 11. Practical lab

On a test VM:
1. Identify OS and kernel version.
2. Create a test user and group if you have permission.
3. Create a directory and set group ownership.
4. Create a small shell script and execute it.
5. Inspect a service with `systemctl`.
6. Review recent system logs with `journalctl`.
7. Record CPU, memory and filesystem information.

Example permissions exercise (test environment only):
```bash
mkdir -p ~/hpc-lab/project
touch ~/hpc-lab/project/readme.txt
chmod 750 ~/hpc-lab/project
ls -ld ~/hpc-lab/project
```

## 12. Interview questions

1. What is the Linux kernel?
2. What is the difference between a process and a service?
3. What is the difference between `df` and `du`?
4. What does `chmod 750` mean?
5. How do you troubleshoot a server with high CPU?
6. How do you investigate a full filesystem?
7. What is LVM?
8. How do you check a service and its logs?

**Suggested commit:** `Day 2: document Linux administration for HPC`
