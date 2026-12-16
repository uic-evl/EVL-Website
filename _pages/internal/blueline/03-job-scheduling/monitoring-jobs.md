---
layout: page
permalink: /internal/blueline/03-job-scheduling/monitoring-jobs/
title: "Monitoring and Canceling Jobs"
description: "Monitoring and Canceling Jobs on the Blueline HPC cluster"
nav: false
---

```bash
squeue -u "$USER"
sinfo -N -p compute
scontrol show job <job_id>
scancel <job_id>
```

Replace `<job_id>` before running the commands.

Common Slurm states include `PD` (pending), `R` (running), `CG` (completing), `CD` (completed), and `F` (failed). `squeue` generally does not list completed jobs.

## After a job finishes

Job accounting is enabled, so `sacct` shows your finished jobs:

```bash
sacct -j <job_id> --format=JobID,JobName,State,Elapsed,MaxRSS,ReqMem
sacct -u "$USER" --starttime=2026-12-01      # your jobs since a date
```

`MaxRSS` is the peak memory a job used, which helps you set `--mem`. Also check your job's output and error files.

## Energy use

Blueline measures energy with RAPL. To see how much energy a job used:

```bash
sacct -j <job_id> --format=JobID,Elapsed,ConsumedEnergy
```

`ConsumedEnergy` is reported in joules.
