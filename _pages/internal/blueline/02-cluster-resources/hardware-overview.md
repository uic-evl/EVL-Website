---
layout: page
permalink: /internal/blueline/02-cluster-resources/hardware-overview/
title: "Hardware Overview"
description: "Hardware Overview on the Blueline HPC cluster"
nav: false
---

## Compute capacity

Blueline provides **16 Dell PowerEdge R630 compute nodes**, named `blueline-compute-01` through `blueline-compute-16`. A separate head node has the same hardware profile but is reserved for management and is **not** counted as a compute node.

| Hardware | Per compute node | Across 16 compute nodes |
|---|---|---|
| CPU | 2 × Intel Xeon E5-2670 v3 at 2.30 GHz | 32 processors |
| Physical cores | 24 (12 per socket) | 384 |
| Hardware threads | 48 (2 per core) | 768 |
| Installed RAM | 128 GB DDR4 ECC (8 × 16 GB, DDR4-2133 reported) | 2,048 GB total installed |
| Memory slots | 24, with 8 populated | — |

The hardware inventory reports a **maximum memory capacity of 3,072 GB per node**. This is a platform-reported maximum, **not installed or available memory**.

## What Slurm reports

Slurm's node definition:

```text
NodeName=blueline-compute-[01-16] CPUs=48 Sockets=2 CoresPerSocket=12 ThreadsPerCore=2 RealMemory=125000
```

`CPUs=48` means Slurm sees **48 logical CPUs** per node; because hyperthreading is enabled, these are not 48 independent physical cores. `RealMemory=125000` means 125,000 MB per node is available to jobs, slightly less than the 128 GB installed. By default a job gets 2,600 MB per allocated CPU; see [Slurm Partitions]({{ "/internal/blueline/02-cluster-resources/partitions/" | relative_url }}#memory).

For the current state of each node (idle, allocated, down), use `sinfo -N` or `scontrol show node`.

## Network

The cluster uses a **10 Gbps network**. Communication-heavy multi-node jobs are sensitive to network bandwidth, so benchmark how your job scales before requesting many nodes.

Compute nodes have **outbound internet access**, so jobs can download data or packages.

## Local disk

Each compute node has about **233 GiB** of local disk, used as per-job scratch at `/scratch/$SLURM_JOB_ID`. See [Node-Local Scratch Storage]({{ "/internal/blueline/05-data-management/scratch-storage/" | relative_url }}).

## Inspect available nodes

```bash
sinfo -N
scontrol show nodes
```

Avoid assuming all nodes are currently idle or available.
