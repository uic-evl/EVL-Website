---
layout: page
permalink: /internal/blueline/04-software/installed-software/
title: "Available Software"
description: "Available Software on the Blueline HPC cluster"
nav: false
---

## Available modules

| Package | Module name | Notes |
|---|---|---|
| MPICH | `mpich/5.0.2` | MPI implementation |
| OpenBLAS | see `module avail openblas` | Optimized BLAS/LAPACK linear-algebra library; built with Spack |
| CMake | see `module avail cmake` | Build system; built with Spack |

Find exact names and versions, then load a module:

```bash
module avail
module spider openblas
module load mpich/5.0.2
```

Do not assume that Python, Conda, GCC toolchains, R, or other scientific applications are available as modules unless they appear in `module avail`.

## Installing software

System-wide modules are built by the admins with **Spack**; only admins can install software system-wide. To request a new system-wide package, ask in Spear cluster Slack.

You can also compile your own software in your home directory. Compute nodes have outbound internet access, so downloads also work inside jobs.
