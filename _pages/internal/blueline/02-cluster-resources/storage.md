---
layout: page
permalink: /internal/blueline/02-cluster-resources/storage/
title: "Storage Overview"
description: "Storage Overview on the Blueline HPC cluster"
nav: false
---

## Available user storage

Each user has an NFS-backed home directory:

```text
/home/<netid>
```

The home filesystem is shared over NFS, so files in your home directory are accessible from the login node and from every compute node.

Check your directory:

```bash
printf '%s\n' "$HOME"
df -h "$HOME"
```

## Node-local scratch

Each compute node also has about **233 GiB** of local scratch disk. When a job starts, Slurm creates `/scratch/$SLURM_JOB_ID` on every allocated node. Only the job owner can access it, it is visible only on that node, and it is **deleted automatically when the job ends**. Use it for temporary and I/O-heavy files, and copy results back to `/home`. See [Node-Local Scratch Storage]({{ "/internal/blueline/05-data-management/scratch-storage/" | relative_url }}).

| Storage | Path | Shared across nodes | Kept after job | Backed up |
|---|---|---|---|---|
| Home | `/home/<netid>` | Yes (NFS) | Yes | No |
| Scratch | `/scratch/$SLURM_JOB_ID` | No (node-local) | No, deleted at job end | No |

## Policies

Storage quotas are **not currently configured**, but are planned. **NFS home storage is not backed up.** Keep independent copies of any important data outside Blueline. No specific capacity entitlement or retention period has been provided.

There is no shared `/projects` storage; do not build scripts that depend on that path.

See [storage guidelines]({{ "/internal/blueline/05-data-management/storage-guidelines/" | relative_url }}).
