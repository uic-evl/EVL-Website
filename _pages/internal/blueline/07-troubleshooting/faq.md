---
layout: page
permalink: /internal/blueline/07-troubleshooting/faq/
title: "Frequently Asked Questions"
description: "Frequently Asked Questions on the Blueline HPC cluster"
nav: false
---

**Do I need to be on UIC's network?**  Yes. Connect via UIC Wi-Fi, UIC VPN, or another authorized UIC-connected system.

**Which username do I use?**  Your UIC NetID.

**Do I need `--account` for `sbatch`?**  No, not in the current Blueline setup.

**Which partition should I select?**  It depends on node count: `compute` for 1 node (the default, so specifying it is optional), `multi` for 2–12 nodes, `full` for 13–16 nodes. See [Slurm Partitions]({{ "/internal/blueline/02-cluster-resources/partitions/" | relative_url }}).

**What are the time limits?**  2 days in `compute`, 1 day in `multi`, and 12 hours in `full`. Set `--time` within the limit of the partition you use.

**How much memory do I get?**  2,600 MB per allocated CPU by default. Request more with `--mem` or `--mem-per-cpu`, up to 125,000 MB per node. Jobs that exceed their memory allocation are killed (`OUT_OF_MEMORY`).

**Can I run a CPU-heavy command on the login node?**  Use a Slurm job instead. Formal login-node enforcement rules are still TBD.

**How many CPUs can I request?**  Each compute node advertises 48 *logical* CPUs (24 physical cores). Per-user limits are TBD.

**Can I use GPUs?**  No. Blueline is CPU-only.

**Where do my files go?**  Under `/home/<netid>` on NFS.

**Is scratch storage available?**  Yes. Each job gets node-local `/scratch/$SLURM_JOB_ID` on every allocated node (about 233 GiB of disk per node). It is deleted when the job ends, so copy results back to `/home`. See [Node-Local Scratch Storage]({{ "/internal/blueline/05-data-management/scratch-storage/" | relative_url }}).

**What application modules are available?**  MPICH 5.0.2, OpenBLAS, and CMake. Use `module avail` for the current list and exact versions.

**Can I install my own software?**  Yes, compile it in your home directory. System-wide modules are installed by admins; request them in Spear cluster Slack.

**Can jobs reach the internet?**  Yes. Compute nodes have outbound internet access, so jobs can download data or packages.

**Can I see how much energy my job used?**  Yes: `sacct -j <job_id> --format=JobID,Elapsed,ConsumedEnergy`. See [Monitoring Jobs]({{ "/internal/blueline/03-job-scheduling/monitoring-jobs/" | relative_url }}#energy-use).

**Is my home directory backed up?**  No. NFS home directories are **not backed up**; maintain your own copies elsewhere.

**Is Blueline fully production-ready?**  No. It is currently in testing, and issues are expected.

**How fast is the cluster network?**  It's a 10 Gbps network.

**How do I request access?**  Contact Prof. Michael E. Papka or Prof. Zhiling Lan.

**Where do I get help?**  Spear cluster Slack.
