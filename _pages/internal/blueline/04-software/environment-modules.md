---
layout: page
permalink: /internal/blueline/04-software/environment-modules/
title: "Software with Lmod"
description: "Software with Lmod on the Blueline HPC cluster"
nav: false
---

Blueline uses **Lmod** to manage software environment modules.

Useful commands:

```bash
module avail
module list
module spider
module load mpich/5.0.2
module list
module unload mpich/5.0.2
```

Modules live under `/soft/modulefiles`. In `module avail` and `module list` output, `(L)` marks a module that is loaded in your current shell. MPICH is **not** loaded automatically: run `module load mpich/5.0.2` in your session, and inside every job script that needs it.

Available modules include MPICH, OpenBLAS, and CMake (the latter two built with Spack); use `module spider <name>` to find exact versions. Other modules may be installed upon request. Check `module avail` for the currently available list.
