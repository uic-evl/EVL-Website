---
layout: page
permalink: /internal/blueline/07-troubleshooting/common-issues/
title: "Common Issues"
description: "Common Issues on the Blueline HPC cluster"
nav: false
---

Blueline is in a **testing phase**. Job failures, unavailable nodes, and temporary access or performance issues may occur; report reproducible problems in Spear cluster Slack.

## SSH connection times out

Confirm you are connected through the UIC network (including VPN when remote), and that `blueline.evl.uic.edu` was typed correctly.

## Authentication fails

Check the NetID and use your UIC password. Do not share passwords in Slack. If you receive an unfamiliar host-key change warning, stop and verify with the cluster team.

## Job remains pending

```bash
squeue -u "$USER"
scontrol show job <job_id>
sinfo -N -p compute
```

Pending jobs may be waiting for resources; inspect `Reason=` in Slurm output. Do not assume all configured nodes are currently online. Jobs in `multi` and especially `full` need many nodes free at the same time, so they can wait longer.

## Job rejected because of partition limits

Each partition has a node range and a maximum run time: `compute` 1 node and 2 days, `multi` 2–12 nodes and 1 day, `full` 13–16 nodes and 12 hours. `sbatch` rejects a job outside those limits with an error at submission. Check that `--nodes` and `--time` fit the partition you chose, or switch to the matching partition, and submit again. See [Slurm Partitions]({{ "/internal/blueline/02-cluster-resources/partitions/" | relative_url }}).

## Job killed for using too much memory

Memory limits are enforced. The default is 2,600 MB per allocated CPU. If your job ends in the `OUT_OF_MEMORY` state, request more with `--mem` or `--mem-per-cpu` and resubmit. If accounting is available to you, check how much it actually used:

```bash
sacct -j <job_id> --format=JobID,State,MaxRSS,ReqMem
```

## Job fails

Check the `.out` file and any error file from your script. Confirm the executable and input paths exist, and that required modules are loaded inside the job script.

## Module not found

```bash
module avail
module spider mpich
```

`mpich/5.0.2` is currently the only application module. It is not loaded automatically, so run `module load mpich/5.0.2` in your shell and inside every job script that uses it.

## Storage is full or slow

```bash
df -h "$HOME"
du -sh ~/project
```

No NFS home backups are provided. Storage quotas have not yet been configured. Report persistent NFS issues in Spear cluster Slack.

See [Getting Help]({{ "/internal/blueline/08-support/getting-help/" | relative_url }}).
