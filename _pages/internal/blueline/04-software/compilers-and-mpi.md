---
layout: page
permalink: /internal/blueline/04-software/compilers-and-mpi/
title: "MPI and Compilers"
description: "MPI and Compilers on the Blueline HPC cluster"
nav: false
---

MPICH version **5.0.2** is available through Lmod:

```bash
module load mpich/5.0.2
module list
command -v mpicc
command -v mpirun
```

MPICH is **not** loaded automatically: load it before compiling, and again inside every job script that runs an MPI program. Compile with the `mpicc` wrapper.

Multi-node MPI jobs run in the `multi` partition (2–12 nodes) or `full` (13–16 nodes). Inside an `sbatch` script, launch the program with either `srun ./program` or `mpirun ./program`; both use the nodes Slurm allocated. See the [multi-node MPI example]({{ "/internal/blueline/06-examples/mpi-job/" | relative_url }}).

Other compiler module versions and supported toolchains are **TBD**.
