---
title: "Nextflow/en"
slug: "nextflow"
lang: "en"

source_wiki_title: "Nextflow/en"
source_hash: "43aac869d6ffda2dc1db7a11aa1079c0"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:38:36.646485+00:00"

tags:
  - software

keywords:
  - "pip"
  - "Java thread creation"
  - "rna‑seq pipeline"
  - "OutOfMemoryError"
  - "unable to create native thread"
  - "GSE110004"
  - "Nextflow"
  - "Java OutOfMemoryError"
  - "nf-core rnaseq pipeline"
  - "configuration file"
  - "Apptainer"
  - "leveldb.mmap=false"
  - "samplesheet.csv"
  - "test-datasets"
  - "SLURM_ACCOUNT"
  - "input FASTQ files"
  - "nf-core"
  - "Apptainer (Singularity)"
  - "physical cores"
  - "nf-core tools"
  - "pipeline test dataset"
  - "NXF_OPTS"
  - "nf-core pipelines"
  - "NXF_SINGULARITY_CACHEDIR"
  - "Slurm job script"
  - "SIGBUS"
  - "Nextflow configuration"
  - "fastq.gz"
  - "ActiveProcessorCount=1"
  - "SRR6357072"

questions:
  - "How do you set up the Nextflow configuration file for Alliance clusters, including required environment variables?"
  - "What modules and commands are needed to install the nf‑core tools on a login node for the different StdEnv versions?"
  - "Which steps are required to download the container images and the nf‑core/rnaseq pipeline, and what utilities does Nextflow integrate with for this process?"
  - "Which command is used to install the nf‑core tools package with pip?"
  - "Why can the installation of the nf‑core tools be slow and take several minutes?"
  - "In Step 3, which tools are loaded to run the rna‑seq pipeline and how do they work together?"
  - "What is the purpose of setting the NXF_SINGULARITY_CACHEDIR environment variable and why should it be placed in /project instead of $HOME?"
  - "How do you download the nf-core rnaseq pipeline and its container images, and what should you do if you encounter a “manifest is not defined” error with Nextflow 26.04 or later?"
  - "Which commands are used to retrieve the required sequence files for the rnaseq example, and where should these input files be stored?"
  - "How should the sample sheet be formatted and which file paths need to be edited for your own username?"
  - "Which environment variables and Slurm options must be set in the job script to correctly launch the nf‑core rnaseq pipeline?"
  - "What memory‑related errors (e.g., “unable to create native thread”) can arise when running Nextflow, and what are the suggested ways to avoid them?"
  - "What type of data are the files referenced by these URLs intended to contain?"
  - "Why does the first entry lack the full “https://raw.githubusercontent.com/…” prefix that the other entries have?"
  - "What is the significance of the “.gz” extension in the listed file names, and how does it affect how the files should be handled?"
  - "What environment variable settings are recommended to resolve the SIGBUS error when running Nextflow?"
  - "How does setting `export NXF_OPTS='-XX:ActiveProcessorCount=1'` affect Nextflow’s execution?"
  - "Which Nextflow GitHub issues are associated with the reported SIGBUS problem?"
  - "What is the underlying reason for the “unable to create native thread” OutOfMemoryError reported by Java?"
  - "Why does xtflow complain that it cannot download the pipeline test dataset when using the default ID?"
  - "What practical measures can be taken to prevent Java from failing to create worker threads when it tries to match the machine’s physical core count?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

[Nextflow](https://www.nextflow.io) is software for running reproducible scientific workflows. The term *Nextflow* is used to describe both the domain-specific-language (DSL) the pipelines are written in, and the software used to interpret those workflows.

## Usage
On our systems, Nextflow is provided as a module you can load with `module load nextflow`.

While you can build your own workflow, you can also rely on the published [nf-core](https://nf-co.re/) pipelines. We will describe here a simple configuration that will let you run nf-core pipelines on our systems and help you to configure Nextflow properly for your own pipelines.

Our example uses the `nf-core/rnaseq` pipeline and has five steps:

*   Step 1: Set up the configuration file.
*   Step 2: Install nf-core.
*   Step 3: Download the container image and pipeline.
*   Step 4: Prepare the inputs.
*   Step 5: Create a job script.

### Step 1: Set up the configuration file

Obtain a configuration file for Alliance clusters from [nf-core](https://github.com/nf-core/configs/blob/master/conf/alliance_canada.config) and place it in `~/.nextflow/config` like so:

```bash
curl -o ~/.nextflow/config https://raw.githubusercontent.com/nf-core/configs/refs/heads/master/conf/alliance_canada.config
```

Set the `$SLURM_ACCOUNT` environment variable to an account name you can use. It should look like "`def-pname`". You may choose to set this in your `~/.bashrc` file, for your convenience.

```bash
export SLURM_ACCOUNT=def-pname
```

This configuration contains profiles for Fir, Narval, Nibi, Rorqual, and Trillium. The appropriate cluster configuration is automatically selected based on the `$CC_CLUSTER` environment variable. It ensures that there are no more than 100 jobs in the Slurm queue and that no more than 60 jobs are submitted per minute. It contains cluster-specific information that Nextflow needs, for example, that Rorqual machines have 192 cores and 750 GB of RAM with a maximum time limit of one week (168 hours).

!!! warning "Trillium Use"
    We discourage you from running nf-core pipelines or any other generic Nextflow pipeline on [Trillium](../clusters/trillium.md). We recommend running a pipeline on Trillium only if it was designed specifically for Trillium.

The configuration is linked to the system you are running on, but it is also related to the pipeline itself. In this rnaseq example `cpu = 1` is the default value, but steps in the pipeline can have more than that. This can get quite complicated and labels in the `nf-core-rnaseq_3.21.0/3_21_0/conf/base.config` file are used by the pipeline to identify steps with non-default configurations. We do not cover this more advanced topic here, but note that tweaking these labels could make a big difference in the queuing and execution time of your pipeline.

### Step 2. Install nf-core

To use nf-core pipelines on an Alliance cluster, the pipelines must be downloaded on a login node because some clusters do not allow internet access from the compute nodes.
Run the following on a **login node** to install `nf-core`.

=== "StdEnv/2023"
    ```bash
    module purge
    module load python/3.11
    module load rust         # New nf-core installations will error out if rust hasn't been loaded
    module load postgresql   # Python modules which list psycopg2 as a dependency may crash without postgresql here.
    python -m venv nf-core-env
    source nf-core-env/bin/activate
    python -m pip install nf_core==2.13
    ```

=== "StdEnv/2026"
    ```bash
    module load StdEnv/2026
    module load python/3.15.2
    module load rust
    module load postgresql
    python -m venv nf-core-env
    source nf-core-env/bin/activate
    python -m pip install nf_core==4.2.2
    ```

We use `pip` to install a [Python](python.md) package to help with the setup. The nf-core tools can be slow to install; this step may take several minutes.

### Step 3. Download the container images and the pipeline
Set the name of the pipeline to be tested, and load Nextflow and the container utility [Apptainer](containers/apptainer.md).
Nextflow integrates well with Apptainer.
As noted above, we are using the `rna-seq` pipeline as an example.

```bash
export NFCORE_PL=rnaseq
export PL_VERSION=3.21.0
module load nextflow
module load apptainer
```

Create a directory to use as a cache:

```bash
mkdir /project/<def-group>/NXF_SINGULARITY_CACHEDIR
export NXF_SINGULARITY_CACHEDIR=/project/<def-group>/NXF_SINGULARITY_CACHEDIR
```

Nextflow will store container images in the directory pointed to by `$NXF_SINGULARITY_CACHEDIR`.
"Singularity" was a predecessor to "Apptainer" so the name of the variable still reflects that.
Workflow images tend to be big, so do not store them in your `$HOME` space because it has a small quota.
Instead, store them in `/project` space.

You should share this folder with other members of your group who are planning to use Nextflow with Apptainer, in order to reduce duplication and save space.
Also, you may add the `export` command to your `~/.bashrc` as a convenience.

Run the following command to download the `rnaseq` pipeline and container images.

```bash
cd ~/scratch
mkdir -p nf-test && cd nf-test
nf-core download --container-cache-utilisation amend --container-system singularity --compress none -l docker.io -r ${PL_VERSION}  -p 6  ${NFCORE_PL}
```

If you encounter an error such as `manifest is not defined` when using Nextflow 26.04 or later, try enabling the legacy syntax parser before running the download command:

```bash
export NXF_SYNTAX_PARSER=v1
```

Type "Y" when you see `Include the nf-core's default institutional configuration files into the download? (Y/n)`

!!! important "Important: Workflow Components"
    This workflow downloads two components of `rnaseq`:

    1.  Container image files go into `$NXF_SINGULARITY_CACHEDIR`
    2.  Pipeline files go into `~/scratch/nf-test/nf-core-${NFCORE_PL}_${PL_VERSION}` folder with the version number `X_X_X`. In this example the pipeline is stored at `~/scratch/nf-test/nf-core-rnaseq_3.21.0/3_21_0`. Please note that you have to include this `nf-core-rnaseq_3.21.0/3_21_0` folder name when calling `nextflow run` in your job script (see Step 5 below).

When the pipeline is launched, Nextflow will look at the `nextflow.config` file in the working directory and also at `~/.nextflow/config` (if it exists) in your home to control how to run the workflow.
The nf-core pipelines all have a default configuration, a test configuration, and container configurations (singularity, podman, etc).

### Step 4. Prepare the input files

Nextflow uses sequence files and a sample sheet as inputs.
To download the sequence files needed for our 'rnaseq' example, run the following:

```bash
cd ~/scratch/nf-test
mkdir -p input && cd input
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357070_1.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357070_2.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357071_1.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357071_2.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357072_1.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357072_2.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357073_1.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357074_1.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357075_1.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357076_1.fastq.gz
wget https://raw.githubusercontent.com/nf-core/test-datasets/rnaseq/testdata/GSE110004/SRR6357076_2.fastq.gz
```

To prepare a sample sheet, copy and paste the following into `~/scratch/nf-test/samplesheet.csv` and then **change the username to your own:**

!!! warning "Update Username"
    Change the username in the following sample sheet content to your own username.

```text
sample,fastq_1,fastq_2,strandedness
WT_REP1,/home/<username>/scratch/nf-test/input/SRR6357070_1.fastq.gz,/home/<username>/scratch/nf-test/input/SRR6357070_2.fastq.gz,reverse
WT_REP1,/home/<username>/scratch/nf-test/input/SRR6357071_1.fastq.gz,/home/<username>/scratch/nf-test/input/SRR6357071_2.fastq.gz,reverse
WT_REP2,/home/<username>/scratch/nf-test/input/SRR6357072_1.fastq.gz,/home/<username>/scratch/nf-test/input/SRR6357072_2.fastq.gz,reverse
RAP1_UNINDUCED_REP1,/home/<username>/scratch/nf-test/input/SRR6357073_1.fastq.gz,,reverse
RAP1_UNINDUCED_REP2,/home/<username>/scratch/nf-test/input/SRR6357074_1.fastq.gz,,reverse
RAP1_UNINDUCED_REP2,/home/<username>/scratch/nf-test/input/SRR6357075_1.fastq.gz,,reverse
RAP1_IAA_30M_REP1,/home/<username>/scratch/nf-test/input/SRR6357076_1.fastq.gz,/home/<username>/scratch/nf-test/input/SRR6357076_2.fastq.gz,reverse
```

You can of course use your own data if you prefer.
Read more [here](https://nf-co.re/rnaseq/3.2/docs/usage) about the `rnaseq` example and sample sheets.

### Step 5. Create a job script

Here is the example job script for use on Fir.
Adapt the script to use the correct:
*   pipeline (`NFCORE_PL`) and version (`PL_VERSION`, `FD_VERSION`)
*   Apptainer cache path (`NXF_SINGULARITY_CACHEDIR`)
*   Slurm account (`SLURM_ACCOUNT`)
*   paths for `--input` and `--output`

```bash
#!/bin/bash
#SBATCH --time=08:00:00
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G

module load python/3.11
source nf-core-env/bin/activate
module load apptainer
module load nextflow
export NFCORE_PL=rnaseq
export PL_VERSION=3.21.0
export FD_VERSION=3_21_0
export NXF_SINGULARITY_CACHEDIR=/project/<def-group>/NXF_SINGULARITY_CACHEDIR
export SLURM_ACCOUNT=def-pname

nextflow run nf-core-${NFCORE_PL}_${PL_VERSION}/${FD_VERSION}/ \
 -profile test,singularity \
 --input ~/scratch/nf-test/input/samplesheet.csv --outdir ~/scratch/nf-test/output
```

Save the job script in `~/scratch/nf-test/nextflow_test.sh`, then submit it with `sbatch nextflow_test.sh` to launch the test run.

So now you have started Nextflow on the compute node. This process sends jobs to Slurm when they are ready to be processed.

You can see the progression of the pipeline from the log file `nextflow_test.<job_ID>.out`. You can also have a look at the jobs in the Slurm queue with `sq` or `squeue -u $USER`.

To learn more about configurations and profiles in Nextflow, see:
*   ["Configuration"](https://www.nextflow.io/docs/latest/config.html)
*   ["Pipeline configuration"](https://nf-co.re/docs/usage/getting_started/configuration#basic-configuration-profiles)

## Known issues

Note that Nextflow is mainly written in Java which tends to use a lot of virtual memory. On some clusters, this may be a problem when running from a login node.

Be careful if you have an AWS configuration in your `~/.aws` directory, as Nextflow might complain that it can't download the pipeline test dataset with your default id.

### "unable to create native thread"

The following error has been observed:
```text
java.lang.OutOfMemoryError: unable to create native thread: possibly out of memory or process/resource limits reached
[error][gc,task] GC Failed to create worker thread
```
We believe this is due to Java trying to create threads to match the number of physical cores on a machine.
Setting `export NXF_OPTS='-XX:ActiveProcessorCount=1'` when executing `nextflow` is reported to solve the problem.

### SIGBUS
Some users have reported getting a `SIGBUS` error from the Nextflow main process.
We suspect this is connected with these Nextflow issues:
*   [https://github.com/nextflow-io/nextflow/issues/842](https://github.com/nextflow-io/nextflow/issues/842)
*   [https://github.com/nextflow-io/nextflow/issues/2774](https://github.com/nextflow-io/nextflow/issues/2774)
Setting the environment variable `NXF_OPTS="-Dleveldb.mmap=false"` when executing `nextflow` is reported to solve the problem.