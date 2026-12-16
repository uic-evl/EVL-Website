---
layout: page
permalink: /internal/blueline/05-data-management/scratch-storage/
title: "Node-Local Scratch Storage"
description: "Fast per-job scratch space on Blueline compute nodes"
nav: false
---

Each compute node has local scratch storage for fast I/O during a job. Using it instead of `/home` makes I/O-heavy jobs faster and reduces load on the shared NFS server.

## How it works

- Each compute node has about **233 GiB** of local disk for scratch.
- When a job starts, Slurm creates **`/scratch/$SLURM_JOB_ID`** on every node allocated to that job.
- Only you (the job owner) and administrators can access the directory.
- Scratch is **node-local**: files written on one compute node cannot be seen from the other nodes, or from the login node.
- **The directory and everything in it is deleted automatically when the job ends**, whether it completes, fails, is cancelled, or hits its time limit.

Use scratch for temporary files, intermediate results, application caches, and I/O-intensive work. Keep anything you need afterwards in `/home`.

## Example job script

```bash
#!/bin/bash
#SBATCH --job-name=scratch-demo
#SBATCH --partition=compute
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --time=01:00:00
#SBATCH --output=%x-%j.out

set -euo pipefail

SCRATCH_DIR=/scratch/$SLURM_JOB_ID
export TMPDIR=$SCRATCH_DIR      # many programs put temporary files in $TMPDIR

# 1. Copy inputs to scratch
cp ~/project/input.dat "$SCRATCH_DIR/"

# 2. Work in scratch
cd "$SCRATCH_DIR"
~/project/my_program input.dat > result.txt

# 3. Copy results back to /home before the job ends
cp result.txt ~/project/
```

`TMPDIR` is just one example: many applications use it for temporary files. You can use your own variable, or reference `/scratch/$SLURM_JOB_ID` directly, depending on what your application needs.

## Important

- **Copy results back before the job ends.** If the job reaches its `--time` limit or is cancelled, the copy step at the end of the script never runs and the scratch files are lost. Leave enough time, or copy important results back as they are produced.
- In multi-node jobs, each node has its own separate `/scratch/$SLURM_JOB_ID`. Each process must read and write the scratch directory on its own node.
- Scratch is not backed up and is not for long-term storage.
