---
title: "GPAW/en"
slug: "gpaw"
lang: "en"

source_wiki_title: "GPAW/en"
source_hash: "a24b7dbc6b21a1d46671356c504a18e3"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:50:57.117408+00:00"

tags:
  - software
  - computationalchemistry

keywords:
  - "density-functional theory (DFT)"
  - "gpaw-22.8.0"
  - "GPAW"
  - "virtual python environment"
  - "GPAW_SETUP_PATH"
  - "SLURM"
  - "gpaw -P 4 test"
  - "MPI"
  - "OpenMP"
  - "Python wheels"
  - "parallel calculation"
  - "venv_gpaw"
  - "python-3.10.2"

questions:
  - "How can you list the available GPAW versions and their corresponding Python and architecture specifications?"
  - "What are the sequential steps required to create a virtual environment, install GPAW and its data, and configure the necessary environment variables?"
  - "Which commands can you run to test and confirm that GPAW has been installed correctly and is operational?"
  - "What software packages and their versions are included in the GPAW virtual environment, and which optional libraries are enabled or disabled?"
  - "How does the example SLURM job script configure hybrid MPI‑OpenMP parallelization, including the settings for tasks, CPUs per task, and environment variables?"
  - "Where should the PAW‑datasets be placed, and how is the GPAW_SETUP_PATH environment variable defined to point to them?"
  - "What is the purpose of running the command `gpaw -P 4 test`?"
  - "How many processor cores are allocated for the parallel calculation in this command?"
  - "Which Python version and GPAW version are displayed in the command output?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## General
[GPAW](https://wiki.fysik.dtu.dk/gpaw/) is a density-functional theory (DFT) [Python](python.md) code based on the projector-augmented wave (PAW) method and the atomic simulation environment (ASE).

## Creating a GPAW Virtual Environment
We provide precompiled [Python wheels](../programming/available_python_wheels.md) for GPAW that can be installed into a [virtual Python environment](python.md#creating-and-using-a-virtual-environment).

1.  Check which versions of GPAW are available:
    ```bash
    avail_wheels gpaw
    ```
    | name | version | python | arch |
    | :--- | :------ | :----- | :--- |
    | gpaw | 22.8.0  | cp39   | avx2 |
    | gpaw | 22.8.0  | cp38   | avx2 |
    | gpaw | 22.8.0  | cp310  | avx2 |

2.  Load a Python module (e.g. python/3.10):
    ```bash
    module load python/3.10
    ```

3.  Create a new virtualenv:
    ```bash
    virtualenv --no-download venv_gpaw
    ```
    ```text
    created virtual environment CPython3.10.2.final.0-64 in 514ms
    [...]
    ```

4.  Activate the virtualenv (venv):
    ```bash
    source venv_gpaw/bin/activate
    ```

5.  Install GPAW into venv:
    ```bash
    pip install --no-index gpaw
    ```
    ```text
    [...]
    Successfully installed ... gpaw-22.8.0+computecanada ...
    ```

6.  Download the data and install it into the SCRATCH filesystem:
    ```bash
    gpaw install-data $SCRATCH
    ```
    ```text
    Available setups and pseudopotentials
      [*] https://wiki.fysik.dtu.dk/gpaw-files/gpaw-setups-0.9.20000.tar.gz
    [...]
    Setups installed into /scratch/name/gpaw-setups-0.9.20000.
    Register this setup path in /home/name/.gpaw/rc.py? [y/n] n
    As you wish.
    [...]
    Installation complete.
    ```

7.  Now set `GPAW_SETUP_PATH` to point to the data directory:
    ```bash
    export GPAW_SETUP_PATH=$SCRATCH/gpaw-setups-0.9.20000
    ```

8.  We can run the tests, which are very fast:
    ```bash
    gpaw test
    ```
    ```text
     ------------------------------------------------------------------------------------------------------------
    | python-3.10.2     /home/name/venv_gpaw/bin/python                                                         |
    | gpaw-22.8.0       /home/name/venv_gpaw/lib/python3.10/site-packages/gpaw/                                 |
    | ase-3.22.1        /home/name/venv_gpaw/lib/python3.10/site-packages/ase/                                  |
    | numpy-1.23.0      /home/name/venv_gpaw/lib/python3.10/site-packages/numpy/                                |
    | scipy-1.9.3       /home/name/venv_gpaw/lib/python3.10/site-packages/scipy/                                |
    | libxc-5.2.3       yes                                                                                     |
    | _gpaw             /home/name/venv_gpaw/lib/python3.10/site-packages/_gpaw.cpython-310-x86_64-linux-gnu.so |
    | MPI enabled       yes                                                                                     |
    | OpenMP enabled    yes                                                                                     |
    | scalapack         yes                                                                                     |
    | Elpa              no                                                                                      |
    | FFTW              yes                                                                                     |
    | libvdwxc          no                                                                                      |
    | PAW-datasets (1)  /scratch/name/gpaw-setups-0.9.20000                                                     |
     -----------------------------------------------------------------------------------------------------------
    Doing a test calculation (cores: 1): ... Done
    Test parallel calculation with "gpaw -P 4 test".
    ```
    ```bash
    gpaw -P 4 test
    ```
    ```text
     ------------------------------------------------------------------------------------------------------------
    | python-3.10.2     /home/name/venv_gpaw/bin/python                                                         |
    | gpaw-22.8.0       /home/name/venv_gpaw/lib/python3.10/site-packages/gpaw/                                 |
    | ase-3.22.1        /home/name/venv_gpaw/lib/python3.10/site-packages/ase/                                  |
    | numpy-1.23.0      /home/name/venv_gpaw/lib/python3.10/site-packages/numpy/                                |
    | scipy-1.9.3       /home/name/venv_gpaw/lib/python3.10/site-packages/scipy/                                |
    | libxc-5.2.3       yes                                                                                     |
    | _gpaw             /home/name/venv_gpaw/lib/python3.10/site-packages/_gpaw.cpython-310-x86_64-linux-gnu.so |
    | MPI enabled       yes                                                                                     |
    | OpenMP enabled    yes                                                                                     |
    | scalapack         yes                                                                                     |
    | Elpa              no                                                                                      |
    | FFTW              yes                                                                                     |
    | libvdwxc          no                                                                                      |
    | PAW-datasets (1)  /scratch/name/gpaw-setups-0.9.20000                                                     |
     -----------------------------------------------------------------------------------------------------------
    Doing a test calculation (cores: 4): ... Done
    ```
    Results of the last test can be found in the file `test.txt` that will be created in the current directory.

## Example Job Script
A job script may look something like this for hybrid (OpenMP and MPI) parallelization. This assumes that the virtualenv is in your `$HOME` directory and the PAW-datasets in `$SCRATCH` as shown above.
```bash title="job_gpaw.sh"
#!/bin/bash
#SBATCH --ntasks=8
#SBATCH --cpus-per-task=4
#SBATCH --mem-per-cpu=4000M
#SBATCH --time=0-01:00
module load gcc/9.3.0 openmpi/4.0.3
source ~/venv_gpaw/bin/activate

export OMP_NUM_THREADS="${SLURM_CPUS_PER_TASK:-1}"
export GPAW_SETUP_PATH=/scratch/$USER/gpaw-setups-0.9.20000

srun --cpus-per-task=$OMP_NUM_THREADS gpaw python my_gpaw_script.py
```
This would use a single node with 8 MPI ranks (ntasks) and 4 OpenMP threads per MPI rank (cpus-per-task), for a total of 32 CPUs. You probably want to adjust those numbers so that the product matches the number of cores on a whole node; see [National systems](../clusters/national_systems.md) or your cluster's quickstart page.

Setting `OMP_NUM_THREADS` as shown above makes sure it is always set to the same value as cpus-per-task or 1 in case cpus-per-task is not set. Loading the modules `gcc/9.3.0` and `openmpi/4.0.3` ensures that the exact MPI library is used for the job, as was used for building the wheels.