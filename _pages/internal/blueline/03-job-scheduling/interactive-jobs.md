---
layout: page
permalink: /internal/blueline/03-job-scheduling/interactive-jobs/
title: "Interactive Jobs"
description: "Interactive Jobs on the Blueline HPC cluster"
nav: false
---

For interactive computation, obtain compute resources using Slurm instead of launching heavy workloads on the login host.

Example:

```bash
srun --partition=compute --nodes=1 --ntasks=1 --cpus-per-task=1 --time=00:30:00 --pty bash
```

Inside the allocated shell:

```bash
hostname
exit
```

Alternatively, `salloc` reserves resources first, and you then run commands on them with `srun`:

```bash
salloc --partition=compute --nodes=1 --ntasks=1 --cpus-per-task=4 --time=01:00:00
srun hostname
exit    # releases the allocation
```

Interactive jobs follow the same rules as batch jobs: the partition's node and time limits apply (up to 2 days in `compute`), and you get 2,600 MB of memory per allocated CPU unless you add `--mem`. An idle interactive session still holds its resources, so exit when you are done.

If interactive allocation fails, capture the error and ask for guidance in Spear cluster Slack.
