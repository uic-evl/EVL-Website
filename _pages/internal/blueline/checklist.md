---
layout: page
permalink: /internal/blueline/checklist/
title: "Internal Verification Checklist"
description: "Internal validation checklist for Blueline documentation"
nav: false
---

The user-facing documentation is a **testing-phase guide**. This page tracks what has been verified on the cluster and what has not. Items under "Still to verify" must not be presented to users as confirmed.

## Confirmed and documented

- Three partitions sharing all 16 nodes: `compute` (default, 1 node, 2 days), `multi` (2–12 nodes, 1 day), `full` (13–16 nodes, 12 hours).
- `sbatch` rejects jobs outside a partition's node or time limits.
- `DefMemPerCPU=2600` MB in all partitions; up to 125,000 MB per node can be requested.
- Memory limits are enforced; jobs that exceed them end in `OUT_OF_MEMORY`.
- `srun --pty bash`, `salloc`, and job arrays work for regular users.
- Multi-node MPI with MPICH 5.0.2 works in `multi`, launched with `srun` or `mpirun` inside `sbatch`.
- MPICH is not loaded automatically; users must run `module load mpich/5.0.2`.
- The network is 10 Gbps.
- Spack is set up; admins build system-wide modules with it (OpenBLAS, CMake so far). Users may compile software in their home directory.
- Compute nodes have outbound internet access.
- Job accounting is enabled; regular users can run `sacct`.
- RAPL energy telemetry is enabled; users see job energy via `sacct --format=ConsumedEnergy`.
- Node-local scratch: `/scratch/$SLURM_JOB_ID` on each allocated node, about 233 GiB per node, owner-only, deleted at job end.

## Still to verify

### Scheduling

- Per-user limits, concurrent-job limits, array limits, and the fair-share policy.
- Update all partition tables if partitions or their limits change.

### Software and access

- Decide supported Python environment workflow and exact Python/toolchain modules.
- Publish verified SSH host-key fingerprint and any MFA-specific instructions when available.
- Optional: publish a direct support Slack channel link, if appropriate for internal readers.

### Storage

- NFS `/home` is **not backed up**; do not change this statement without verifying a new backup service.
- Document future quota values, retention rules, and any shared project storage only after deployment.

### Editorial

- Recheck all example scripts against a non-admin UIC test account after cluster changes.
- Keep testing-phase warnings until the project team confirms production readiness.
- When the cluster or docs change, add a dated section at the top of `updates.md` and refresh the "Latest update" line on the landing page.
