---
layout: page
permalink: /internal/blueline/02-cluster-resources/partitions/
title: "Slurm Partitions"
description: "Slurm Partitions on the Blueline HPC cluster"
nav: false
---

Blueline has three Slurm partitions. Pick one by **how many nodes your job needs**. All three partitions use the same 16 compute nodes, `blueline-compute-[01-16]`; they differ only in job size and maximum run time.

| Partition | Nodes per job | Maximum run time | Use it for |
|---|---|---|---|
| `compute` (default) | 1 | 2 days (`2-00:00:00`) | Single-node jobs: serial, multithreaded, job arrays, interactive sessions |
| `multi` | 2 to 12 | 1 day (`1-00:00:00`) | Multi-node jobs, such as MPI |
| `full` | 13 to 16 | 12 hours (`12:00:00`) | Jobs that need most or all of the cluster |

`compute` is the default, so `sbatch job.sh` without `--partition` runs in `compute`.

## Which partition should I use?

- **1 node** → `compute`
- **2 to 12 nodes** → `multi`
- **13 to 16 nodes** → `full`

Your `--nodes` must fall inside the partition's range, and your `--time` must not exceed the partition's maximum. If a job falls outside those limits, **`sbatch` rejects it** at submission. For example, `--nodes=2` in `compute`, or `--time=3-00:00:00` in any partition, is refused. Fix `--nodes` or `--time`, or choose the matching partition, and submit again.

Because the partitions share the same nodes, a `full` job needs nearly the whole cluster to be free at once and can wait a long time to start. Use `full` only when your work really needs that many nodes.

## Example headers

Single node, `compute`:

```bash
#SBATCH --partition=compute
#SBATCH --nodes=1
#SBATCH --time=1-00:00:00
```

Multi-node, `multi`:

```bash
#SBATCH --partition=multi
#SBATCH --nodes=4
#SBATCH --time=12:00:00
```

Most of the cluster, `full`:

```bash
#SBATCH --partition=full
#SBATCH --nodes=16
#SBATCH --time=06:00:00
```

## Memory

Each job gets **2,600 MB of memory per allocated CPU** by default, in every partition. A 1-CPU job gets 2,600 MB; a job using all 48 logical CPUs on a node gets 124,800 MB.

Memory limits are **enforced**. If your job uses more memory than it was allocated, Slurm kills it and the job ends in the `OUT_OF_MEMORY` state. To get more, request it explicitly with `--mem` or `--mem-per-cpu`, up to **125,000 MB per node** (`--mem=125000M`). See [Submitting Batch Jobs]({{ "/internal/blueline/03-job-scheduling/submitting-jobs/" | relative_url }}#memory).

## Inspect the partitions

```bash
sinfo -o '%P %a %l %D %C'
scontrol show partition compute
scontrol show partition multi
scontrol show partition full
```

In `sinfo` output, the default partition is marked with `*`, and the `%l` column shows each partition's time limit. `scontrol show partition` also shows the node limits (`MinNodes`, `MaxNodes`) and the default memory (`DefMemPerCPU`).

Fair-share rules and per-user limits on concurrent jobs are **TBD**.
