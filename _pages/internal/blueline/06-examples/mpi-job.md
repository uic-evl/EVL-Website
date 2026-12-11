---
layout: page
permalink: /internal/blueline/06-examples/mpi-job/
title: "Example: Multi-Node MPI Job"
description: "Example: Multi-Node MPI Job on the Blueline HPC cluster"
nav: false
---

Multi-node jobs use the `multi` partition (2–12 nodes, up to 1 day); `compute` accepts only single-node jobs. MPICH 5.0.2 is available through Lmod and must be loaded explicitly.

## 1. Write and compile a program

Save as `hello.c`:

```c
#include <mpi.h>
#include <stdio.h>

int main(int argc, char **argv) {
    int rank, size, len;
    char host[MPI_MAX_PROCESSOR_NAME];

    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    MPI_Get_processor_name(host, &len);
    printf("Rank %d of %d on %s\n", rank, size, host);
    MPI_Finalize();
    return 0;
}
```

Compile it on the login node (compiling is light work):

```bash
module load mpich/5.0.2
mpicc -o hello hello.c
```

## 2. Write the job script

Save as `mpi.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=mpi-hello
#SBATCH --partition=multi
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=4
#SBATCH --time=00:10:00
#SBATCH --output=mpi-%j.out

set -euo pipefail
module load mpich/5.0.2

srun ./hello
# mpirun ./hello   # also works inside an sbatch job
```

## 3. Submit and check the output

```bash
sbatch mpi.sh
cat mpi-<job_id>.out
```

You should see one line per rank (8 here), split across two different compute nodes. The order of the lines varies between runs.

Both `srun` and `mpirun` launch the ranks across the nodes Slurm allocated. Do not pass a host file or node list yourself. For 13–16 nodes, use `--partition=full` (up to 12 hours).
