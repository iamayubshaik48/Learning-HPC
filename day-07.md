# Day 7 — Production HPC Architecture, Cloud and Capstone

## 1. Production HPC architecture

A production design must consider more than compute performance:
- Workload requirements and sizing.
- Login, management and compute node roles.
- Scheduler and accounting.
- Shared and scratch storage.
- High-speed data network and management network.
- Identity, access control and secrets.
- Monitoring, alerting, logging and support.
- Backup, recovery and data lifecycle.
- Software lifecycle, patching and firmware.
- Capacity, cost, power and cooling.
- Operational ownership and vendor support.

## 2. Reference architecture

```mermaid
flowchart TB
  USERS[Researchers / EDA / AI teams] --> ACCESS[VPN / Bastion / Login]
  ACCESS --> ID[Identity: LDAP / AD / MFA]
  ACCESS --> SCHED[Slurm Controller]
  SCHED --> CPU[CPU Compute Partition]
  SCHED --> GPU[GPU Compute Partition]
  CPU --> FABRIC[High-Speed Fabric]
  GPU --> FABRIC
  FABRIC --> FS[Parallel Storage / Project Storage]
  ACCESS --> HOME[Home / Shared Software]
  MON[Monitoring / Logs / Alerting] --> ACCESS
  MON --> SCHED
  MON --> CPU
  MON --> GPU
  MON --> FS
  OPS[Admin / Automation / Configuration] --> ACCESS
  OPS --> SCHED
  OPS --> CPU
  OPS --> GPU
```

This is a conceptual reference, not a deployment blueprint. Actual designs depend on scale, vendor architecture, security requirements and application benchmarks.

## 3. On-premises vs cloud HPC

| On-premises | Cloud |
|---|---|
| Organization owns hardware | Provider supplies infrastructure |
| Upfront capital and refresh cycle | Consumption-based costs |
| Control over physical environment | Fast provisioning and elastic capacity |
| Capacity constrained by installed fleet | Capacity depends on quota and regional availability |
| Organization operates facilities | Shared responsibility model |

Hybrid HPC may keep sensitive or steady workloads on-premises and burst suitable workloads into cloud. Data movement, licensing, network egress, quota, storage performance and cost must be considered.

## 4. Azure HPC concepts

Azure HPC designs may use:
- HPC-optimized VM families, selected for workload needs.
- GPU VM families for accelerated workloads.
- High-performance networking on supported VM sizes.
- Managed or parallel storage options suited to I/O patterns.
- Azure CycleCloud or other orchestration approaches for cluster deployment.
- Azure Monitor and related services for operational telemetry.

Specific VM SKUs, GPU models, storage services and regional availability change. Verify current Microsoft documentation and benchmark the actual application before selecting a design.

## 5. Security and access

- Central identity using approved LDAP/Active Directory integration.
- MFA for privileged and remote access where supported.
- Least privilege and role-based access.
- SSH key management and controlled bastion access.
- Separate management, storage and compute network zones where appropriate.
- Patch and vulnerability management.
- Secrets stored outside source control.
- Audit logs and access reviews.
- Data classification, encryption and retention policies.

Never commit private keys, passwords, license files, tokens, IP inventories or sensitive customer data to GitHub.

## 6. High availability and disaster recovery

Clarify what must be highly available:
- Login and access services.
- Scheduler/controller services.
- Identity and DNS.
- Storage metadata and data services.
- Monitoring and management.
- Network fabric and power.

Define RTO (Recovery Time Objective) and RPO (Recovery Point Objective). A backup is useful only if restore has been tested. HPC compute nodes are often replaceable, while project data, scheduler configuration and software environments may need stronger protection.

## 7. Infrastructure as Code and automation

- Terraform: declares and provisions infrastructure resources.
- Ansible: configures systems and deploys software through repeatable automation.
- Git: version-controls configuration, scripts and documentation.
- CI/CD: validates and promotes infrastructure or software changes through controlled stages.

In HPC, automation can help with node provisioning, OS configuration, users/groups, packages, monitoring agents, Slurm configuration and validation. Use review, test environments, change control and rollback plans.

## 8. Capstone project — design a small HPC cluster

Create a conceptual design for:
- 1 login/management node.
- 1 Slurm controller (may be colocated in a small lab).
- 2 CPU compute nodes.
- 1 GPU compute node (optional in a simulated design).
- Shared storage.
- Cluster network.
- Monitoring and identity services.

Document:
1. Workload assumptions.
2. Node roles and sizing rationale.
3. Network and storage layout.
4. Slurm partition and resource policy.
5. User access and security model.
6. Monitoring and alerting.
7. Failure scenarios and recovery.
8. Deployment and acceptance checklist.
9. Cost and capacity considerations.
10. Known assumptions and items requiring vendor validation.

## 9. Production deployment checklist

- Requirements and workload profile approved.
- HLD/LLD and bill of materials reviewed.
- Rack, power, cooling and cabling validated.
- Firmware and BIOS baseline recorded.
- OS image and security baseline approved.
- DNS, NTP, identity and SSH validated.
- Storage mounts and permissions tested.
- Network links and fabric health validated.
- CPU, memory, GPU and driver inventory checked.
- Slurm services, partitions and node states validated.
- Application smoke tests and performance baselines recorded.
- Monitoring, alerting, logging and backup configured.
- Runbooks, escalation paths and handover completed.

## 10. Senior-level interview script

"When designing or operating production HPC, I begin with workload requirements: application type, CPU/GPU needs, memory footprint, parallel scaling, storage I/O and license constraints. I map those requirements to compute nodes, network fabric, storage and scheduler policy. I include identity and security, monitoring, capacity planning, failure recovery and operational ownership from the beginning. For cloud or hybrid HPC, I also evaluate data movement, quotas, cost, regional availability and application compatibility. Finally, I validate the design with representative workload tests and document the operational handover."

## 11. Capstone interview questions

1. Design an HPC cluster for a research team. What information do you collect first?
2. How do you choose CPU vs GPU nodes?
3. How do you size shared storage?
4. Why might an application need InfiniBand?
5. How do you design separate login and compute roles?
6. What happens if the Slurm controller is unavailable?
7. How would you protect research data?
8. What are RTO and RPO?
9. When would you choose cloud HPC?
10. How would you prove that a cluster is ready for production?

## 12. Final GitHub portfolio checklist

- [ ] Seven daily notes committed.
- [ ] Architecture diagrams included.
- [ ] Commands and lab outputs are your own.
- [ ] Interview scripts rewritten in your own speaking style.
- [ ] One Slurm job script included.
- [ ] One Linux inventory report included.
- [ ] One simulated or real troubleshooting RCA clearly labelled.
- [ ] Capstone architecture and assumptions documented.
- [ ] No credentials, private keys, license secrets or sensitive infrastructure details.
- [ ] README explains what was learned and what was actually lab-tested.

**Suggested commit:** `Day 7: publish production HPC architecture capstone`
