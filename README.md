# HPC Engineer in 7 Days — Beginner Learning Challenge

A GitHub-ready, practical learning path for understanding High Performance Computing (HPC).
Each day includes simple notes, an interview explanation script, commands, a lab, questions,
and a suggested GitHub commit.

> Important: Seven days builds a structured foundation. It does not replace production cluster
> experience. Run labs only on systems you own or are authorized to use. Some commands require
> root privileges; do not run destructive storage, network, or scheduler commands on production.

## Learning outcomes
- Explain HPC, cluster architecture, parallel computing, CPU/GPU, storage and networking.
- Administer Linux systems used in HPC.
- Understand Slurm jobs, partitions, resources and job states.
- Explain MPI, OpenMP, CUDA, modules and scientific software environments.
- Investigate performance, monitoring, licensing and workload bottlenecks.
- Describe production HPC architecture, security, cloud and operational readiness.

## 7-day plan

| Day | Theme | GitHub folder |
|---|---|---|
| 1 | HPC fundamentals and architecture | `day-01/` |
| 2 | Linux administration for HPC | `day-02/` |
| 3 | Hardware, storage and networking | `day-03/` |
| 4 | Slurm workload management | `day-04/` |
| 5 | MPI, OpenMP, GPU and software stack | `day-05/` |
| 6 | Monitoring, troubleshooting and optimization | `day-06/` |
| 7 | Production architecture, cloud and capstone | `day-07/` |

## Suggested daily routine (2–4 hours)
1. Read the notes (30–45 min).
2. Explain the topic aloud without reading (15 min).
3. Run the safe lab or inspect a local VM (45–90 min).
4. Write what you observed and what failed (20 min).
5. Answer the interview questions (20 min).
6. Commit and push your work (10 min).

## Repository structure
```text
hpc-7-day-learning-challenge/
├── README.md
├── day-01/README.md
├── day-02/README.md
├── day-03/README.md
├── day-04/README.md
├── day-05/README.md
├── day-06/README.md
└── day-07/README.md
```

## GitHub publishing commands
```bash
git init
git add .
git commit -m "Day 1: document HPC fundamentals"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/hpc-7-day-learning-challenge.git
git push -u origin main
```
For each later day:
```bash
git add .
git commit -m "Day 2: document Linux administration for HPC"
git push
```

## Accuracy and interview honesty
Use three labels in your notes:
- **Understood:** you can explain the concept.
- **Lab-tested:** you personally ran the command or exercise.
- **Production-experienced:** you performed it on a real production environment.

Never describe a simulated lab as production experience.
