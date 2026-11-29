---
title: "Handling large collections of files/en"
slug: "handling_large_collections_of_files"
lang: "en"

source_wiki_title: "Handling large collections of files/en"
source_hash: "ef67fd55db5ebb03439012d998849600"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:35:26.795627+00:00"

tags:
  []

keywords:
  - "archive utility"
  - "RAM disk (tmpfs)"
  - "tar"
  - "local disk"
  - "Dar"
  - "filesystem quotas"
  - "pigz parallel compression"
  - "git repack"
  - "high-performance binary file format"
  - "relational database"
  - "SQLite"
  - "HDF5"
  - "tar partial extraction"
  - "archiving (tar)"

questions:
  - "What problems do large collections of small files cause on shared cluster filesystems, and why are they especially relevant for AI and Machine Learning workloads?"
  - "Which command‑line techniques can be used to locate directories that contain the most files or consume the most disk space within a project?"
  - "What are the main storage‑management solutions presented (local disk via $SLURM_TMPDIR, RAM‑disk /tmp, archiving with tar/dar, and HDF5), and what are their key advantages and limitations?"
  - "What are the benefits and potential performance drawbacks of using SQLite to store large collections of binary blobs such as millions of image files?"
  - "How does the `pigz` command enable parallel compression when creating a tar archive, and what does the example `tar -vc --use-compress-program=\"pigz -p 4\" -f dir.tar.gz dir_to_tar` do?"
  - "Which Git command can be used to compact the hidden `.git` directory’s many small files into larger database files, and how does this improve Git’s operation speed?"
  - "What is the archive utility described as a modernization of, and where can more information be found?"
  - "Which high‑performance binary file format is mentioned for storing diverse data types such as matrices and images?"
  - "Which programming language library is given as an example for manipulating HDF5 files, and where can it be accessed?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

In certain domains, notably [AI and Machine Learning](../software/ai-ml/ai_and_machine_learning.md), it is common to have to manage very large collections of files, meaning hundreds of thousands or more. The individual files may be fairly small, e.g. less than a few hundred kilobytes. In these cases, a problem arises due to [filesystem quotas](storage_and_file_management.md#filesystem-quotas-and-policies) on our clusters that limit the number of filesystem objects. Very large numbers of files, particularly small ones, create significant problems for the performance of these shared filesystems as well as the automated backup of the home and project spaces.

So how can a user or group of users store these necessary datasets on the cluster? In this page we will present a variety of different solutions, each with its own pros and cons, so you may judge for yourself which is appropriate for you.

## Finding folders with lots of files

As always in optimization, it is better to start looking for where some cleanup is worth doing. You may consider the following code which will recursively count all files in folders in the current directory:

```bash
for FOLDER in $(find . -maxdepth 1 -type d | tail -n +2); do
  echo -ne "$FOLDER:\t"
  find $FOLDER -type f | wc -l
done
```

## Finding folders using the most disk space

The following code will output the 10 directories using the most disk space from your current directory.

```bash
du -sh * | sort -hr | head -10
```

## Solutions

### Local disk

Local disks attached to compute nodes are at least SATA SSD or better, and, in general, will have a performance that is considerably better than the project or scratch filesystems. Note that a local disk is shared by all running jobs on that node without being allocated by the scheduler. The actual amount of local disk space varies from one cluster to another (and might also vary within a given cluster). For example,

*   [Béluga](../clusters/béluga.md) offers roughly 370GB of local disk for the CPU nodes, the GPU nodes have a 1.6TB NVMe disk (to help with the AI image datasets with their millions of small files).
*   [Trillium](../clusters/trillium.md) has no local disk on its compute nodes, but provides in-memory storage through `$SLURM_TMPDIR`; see [Data management at Trillium](data_management_at_trillium.md).
*   For other clusters you can assume the available disk size to be at least 190GB

You can access this local disk inside of a job using the environment variable `$SLURM_TMPDIR`. One approach therefore would be to keep your dataset archived as a single `tar` file in the project space and then copy it to the local disk at the beginning of your job, extract it and use the dataset during the job. If any changes were made, at the job's end you could again archive the contents to a `tar` file and copy it back to the project space.

Here is an example of a submission script that allocates an entire node:

```bash
#!/bin/bash
#SBATCH --time=1-00:00        
#SBATCH --nodes=1             
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=0               


cd $SLURM_TMPDIR
mkdir work
cd work
tar -xf ~/projects/def-foo/johndoe/my_data.tar
# Now do my computations here on the local disk using the contents of the extracted archive...

# The computations are done, so clean up the data set...
cd $SLURM_TMPDIR
tar -cf ~/projects/def-foo/johndoe/results.tar work
```

### RAM disk

The `/tmp` file system can be used as a RAM disk on the compute nodes. It is implemented using [tmpfs](https://en.wikipedia.org/wiki/Tmpfs). Here is more information:
*   `/tmp` is `tmpfs` on all clusters
*   `/tmp` is cleared at job end
*   like all of a job's other memory use, falls under the cgroup limit corresponding to the sbatch request

!!! note
    We set the `tmpfs` size via mount options at 100%, which could potentially confuse some scripts, since it means `/tmp`'s size is shown as the node's MemTotal. For example, `df` reports `/tmp` size as the physical RAM size, which does not correspond to the `sbatch` request.

### Archiving

#### dar

Disk archive utility, conceived of as a significant modernization of the venerable [tar](a_tutorial_on__tar.md) tool. For more information, see [Dar](dar.md).

#### HDF5

This is a high-performance binary file format that can be used to store a variety of different kinds of data, including extended objects such as matrices but also image data. There exist tools for manipulating HDF5 files in several common programming languages including Python (e.g. [h5py](https://www.h5py.org/)). For more information, see [HDF5](../software/hdf5.md).

#### SQLite

The [SQLite software](https://www.sqlite.org) allows for the use of a relational database which resides entirely in a single file stored on disk, without the need for a database server. The data located in the file can be accessed using standard [SQL](https://en.wikipedia.org/wiki/SQL) (Structured Query Language) commands such as `SELECT` and there are APIs for several common programming languages. Using these APIs you can then interact with your SQLite database inside of a program written in C/C++, Python, R, Java and Perl. Modern relational databases contain datatypes for handling the storage of *binary blobs*, such as the contents of an image file, so storing a collection of 5 or 10 million small PNG or JPEG images inside of a single SQLite file may be much more practical than storing them as individual files. There is the overhead of creating the SQLite database and this approach assumes that you are familiar with SQL and designing a simple relational database with a small number of tables. Note as well that the performance of SQLite can start to degrade for very large database files, several gigabytes or more, in which case you may need to contemplate the use of a more traditional [database server](../cloud/database_servers.md) using [MySQL](https://www.mysql.com) or [PostgreSQL](https://www.postgresql.org).

The SQLite executable is called `sqlite3`. It is available via the `nixpkgs` [module](../programming/utiliser_des_modules.md), which is loaded by default on our systems.

#### Parallel compression

When creating an archive from a significant number of files, it may be useful to use `pigz` instead of the traditional `gzip` to compress the archive.

```bash
tar -vc --use-compress-program="pigz -p 4" -f dir.tar.gz dir_to_tar
```

Here the archive will be compressed using 4 cores.

#### Partial extraction from an archive

Sometimes, it is not necessary to extract all the content of an archive but only part of it. For example, if the current simulation or job only needs files from a specific folder, this particular folder can be extracted from the archive and saved on the local disk using:

```bash
tar -zxf /path/to/archive.tar.gz dir/subdir --directory $SLURM_TMPDIR
```

### Cleaning up hidden files

#### git

When working with Git, over time the number of files in the hidden `.git` repository subdirectory can grow significantly. Using `git repack` will pack many of the files together into a few large database files and greatly speed up Git's operations.