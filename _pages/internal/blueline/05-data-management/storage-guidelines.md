---
layout: page
permalink: /internal/blueline/05-data-management/storage-guidelines/
title: "Storage Guidelines"
description: "Storage Guidelines on the Blueline HPC cluster"
nav: false
---

Blueline has two places to keep files:

- **`/home/<netid>`**: shared NFS storage, for your code, inputs, and results.
- **`/scratch/$SLURM_JOB_ID`**: fast node-local scratch, created for each job and deleted when the job ends. See [Node-Local Scratch Storage]({{ "/internal/blueline/05-data-management/scratch-storage/" | relative_url }}).

## Recommendations

- Organize projects into separate directories under your home directory.
- Check space periodically with `du -sh ~/project` and `df -h "$HOME"`.
- Run I/O-heavy work (many small files, large temporary files, caches) in `/scratch/$SLURM_JOB_ID` instead of `/home`, and copy results back before the job ends.
- **No backups are provided for the NFS home directories.** Keep independent copies of important data outside Blueline, and do not treat `/home` as the sole copy of research data.
- Remove obsolete large temporary data when it is no longer needed.

No home-directory quota is configured at present, but quotas are planned. Specific future quota values and cleanup/retention schedules are **TBD**. The current backup policy is **no NFS home backups**.
