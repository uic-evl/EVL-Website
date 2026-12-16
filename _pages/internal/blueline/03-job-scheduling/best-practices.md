---
layout: page
permalink: /internal/blueline/03-job-scheduling/best-practices/
title: "Shared-Cluster Best Practices"
description: "Shared-Cluster Best Practices on the Blueline HPC cluster"
nav: false
---

- Run CPU-intensive work on compute nodes via Slurm rather than on the login/management host.
- Request only the CPUs, nodes, memory, and time you need; benchmark scaling before using many threads or nodes.
- Use the smallest partition that fits: `compute` for one node, `multi` for 2–12, and `full` only when you really need 13 or more nodes, since a `full` job occupies most of the cluster.
- Set `--mem` or `--mem-per-cpu` close to what your program actually uses; the default is 2,600 MB per CPU.
- Remember each node has **24 physical cores / 48 logical CPUs**; hyperthreads are not equivalent to physical cores.
- Keep results in `/home`; use `/scratch/$SLURM_JOB_ID` for temporary and I/O-heavy files, and copy results back before the job ends.
- Avoid excessive simultaneous small-file operations on shared NFS storage.
- Check job output and cancel jobs that are no longer needed.
- Keep passwords, access tokens, and other secrets out of scripts and Slack messages.
- Because Blueline is in testing, report unexpected errors in Spear cluster Slack.
- Back up your research data independently: NFS `/home` currently has **no backups**.
- Communication-heavy multi-node jobs depend on the **10 Gbps** network; benchmark how your job scales across nodes before requesting many.

**Policy status:** Lightweight-only login usage is a recommended practice, not yet a formally approved enforcement policy. Partition node and time limits are in place (see [Slurm Partitions]({{ "/internal/blueline/02-cluster-resources/partitions/" | relative_url }})); per-user concurrency restrictions and fair-share rules are **TBD**.
