---
layout: page
permalink: /internal/blueline/updates/
title: "Updates"
description: "What changed on Blueline, and when"
nav: false
---

Quick summary of changes, newest first. Each item links to the full details.

## December 15, 2026

- **Scratch storage:** node-local `/scratch/$SLURM_JOB_ID` on every allocated node, about 233 GiB per node, private to your job, deleted when the job ends. → [Scratch storage]({{ "/internal/blueline/05-data-management/scratch-storage/" | relative_url }})

## December 12, 2026

- **New modules:** OpenBLAS and CMake, built with Spack. You can also compile your own software in your home directory. → [Available software]({{ "/internal/blueline/04-software/installed-software/" | relative_url }})
- **Internet:** compute nodes can now reach the internet.
- **Job accounting:** `sacct` now works for your jobs. → [Monitoring jobs]({{ "/internal/blueline/03-job-scheduling/monitoring-jobs/" | relative_url }})
- **Energy:** per-job energy use via RAPL (`sacct --format=JobID,ConsumedEnergy`). → [Energy use]({{ "/internal/blueline/03-job-scheduling/monitoring-jobs/" | relative_url }}#energy-use)

## December 10, 2026

- **3 partitions:** `compute` (1 node, 2 days, default), `multi` (2–12 nodes, 1 day), `full` (13–16 nodes, 12 h). → [Partitions]({{ "/internal/blueline/02-cluster-resources/partitions/" | relative_url }})
- **Memory:** 2,600 MB per CPU by default, enforced; up to 125,000 MB per node with `--mem`. → [Memory]({{ "/internal/blueline/03-job-scheduling/submitting-jobs/" | relative_url }}#memory)
- **Limits enforced:** `sbatch` rejects jobs outside a partition's node or time limits. → [Common issues]({{ "/internal/blueline/07-troubleshooting/common-issues/" | relative_url }})
- **Confirmed working:** interactive jobs (`srun --pty`, `salloc`) and job arrays. → [Interactive jobs]({{ "/internal/blueline/03-job-scheduling/interactive-jobs/" | relative_url }})
- **MPI:** multi-node MPI works (`srun` or `mpirun`); load `mpich/5.0.2` first. New example. → [MPI example]({{ "/internal/blueline/06-examples/mpi-job/" | relative_url }})
- **Network:** upgraded from 1 Gbps to 10 Gbps.

## November 5, 2026

- Blueline documentation published (testing phase). → [Blueline]({{ "/internal/blueline/" | relative_url }})
