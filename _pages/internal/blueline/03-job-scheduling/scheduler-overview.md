---
layout: page
permalink: /internal/blueline/03-job-scheduling/scheduler-overview/
title: "Slurm Overview"
description: "Slurm Overview on the Blueline HPC cluster"
nav: false
---

Slurm is the scheduler for Blueline's CPU-only compute nodes. Users request resources, submit jobs, and check their status from the login node.

| Command | Purpose |
|---|---|
| `sbatch job.sh` | Submit a batch script |
| `squeue -u "$USER"` | View queued and running jobs |
| `sinfo` | View partition/node status |
| `scontrol show job <id>` | Inspect a job |
| `scancel <id>` | Cancel a job |
| `srun` | Launch job tasks / request interactive resources |
| `salloc` | Obtain an interactive allocation |

Current setup:

- Three partitions: `compute` (default, 1 node, 2 days), `multi` (2–12 nodes, 1 day), and `full` (13–16 nodes, 12 hours). See [Slurm Partitions]({{ "/internal/blueline/02-cluster-resources/partitions/" | relative_url }}).
- Default memory of 2,600 MB per allocated CPU, enforced.
- A job that doesn't fit its partition's node or time limits is rejected by `sbatch`.
- No need to pass a project account (`--account`).

Fair-share rules and per-user job limits are **TBD**.
