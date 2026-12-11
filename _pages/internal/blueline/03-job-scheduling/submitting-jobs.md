---
layout: page
permalink: /internal/blueline/03-job-scheduling/submitting-jobs/
title: "Submitting Batch Jobs"
description: "Submitting Batch Jobs on the Blueline HPC cluster"
nav: false
---

Create a shell script with `#SBATCH` directives, then run `sbatch job.sh`.

```bash
#!/bin/bash
#SBATCH --job-name=example
#SBATCH --partition=compute
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=00:10:00
#SBATCH --output=%x-%j.out

set -euo pipefail
hostname
date
```

Submit:

```bash
sbatch job.sh
```

## Important options

| Directive | Meaning |
|---|---|
| `--job-name` | Human-readable job name |
| `--partition` | `compute` (default, 1 node), `multi` (2–12 nodes), or `full` (13–16 nodes) |
| `--nodes` | Number of compute nodes; must fit the partition's range |
| `--ntasks` | Number of parallel tasks |
| `--cpus-per-task` | Logical CPUs allocated to each task |
| `--time=D-HH:MM:SS` | Time limit for the job; must not exceed the partition's maximum (2 days, 1 day, or 12 hours) |
| `--mem` | Memory per node, for example `--mem=16G` |
| `--mem-per-cpu` | Memory per allocated CPU, for example `--mem-per-cpu=4G` |
| `--output` | Job stdout path; `%j` is the job ID, `%x` the job name |

See [Slurm Partitions]({{ "/internal/blueline/02-cluster-resources/partitions/" | relative_url }}) for which partition to use.

Slurm reports 48 logical CPUs per compute node, across 24 physical cores. CPU hyperthreading may affect performance; start with modest requests and benchmark.

## Memory

If you do not request memory, each job gets **2,600 MB per allocated CPU**. For example, `--cpus-per-task=4` gives 10,400 MB.

Memory limits are **enforced**: a job that uses more than its allocation is killed and ends in the `OUT_OF_MEMORY` state. If your program needs more, request it:

```bash
#SBATCH --mem=32G            # 32 GB per node, regardless of CPU count
```

or

```bash
#SBATCH --mem-per-cpu=4G     # 4 GB for each allocated CPU
```

Use one or the other, not both. A node has 125,000 MB available to jobs (`--mem=125000M`), so requests above that cannot run. Asking for more memory than you need leaves fewer resources for other users and can make your job wait longer.

To see how much memory a finished job used, try `sacct -j <job_id> --format=JobID,State,MaxRSS,ReqMem`, if accounting is available to your user.

See [job examples]({{ "/internal/blueline/06-examples/" | relative_url }}).
