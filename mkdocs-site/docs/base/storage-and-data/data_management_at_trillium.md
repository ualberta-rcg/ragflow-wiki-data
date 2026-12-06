---
title: "Data management at Trillium"
slug: "data_management_at_trillium"
lang: "base"

source_wiki_title: "Data management at Trillium"
source_hash: "e9ea4d972cfafa2339ee281a759b765b"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:32:37.422879+00:00"

tags:
  []

keywords:
  - "ACLs"
  - "$SLURM_TMPDIR"
  - "large collections of files"
  - "home directory"
  - "ACL recursively"
  - "node-local storage"
  - "setfacl"
  - "file I/O bottleneck"
  - "SSH key authentication"
  - "RAM disk"
  - "Trillium file systems"
  - "Slurm job cleanup"
  - "rsync/scp"
  - "VAST all‑flash NVMe"
  - "Trillium login nodes"
  - "group supervisor"
  - "Globus"
  - "parallel file systems"
  - "oops snapshot"
  - "write permission"
  - "small files inefficiency"
  - "/project/G/GROUP"
  - "MPI‑IO"
  - "datamover nodes"
  - "scp/rsync"
  - "HPSS"
  - "inode quota"
  - "diskusage_report"
  - "chmod g+rwx"
  - "moving data"
  - "quota limits"
  - "setfacl/getfacl"
  - "/scratch temporary storage"
  - "setfacl -R"

questions:
  - "What are the intended purposes, quotas, and backup policies for each Trillium file system (/home, /scratch, /project, /archive, /dev/shm, and $SLURM_TMPDIR)?"
  - "Why does the VAST all‑flash NVMe parallel file system perform poorly with very large numbers of small files, and what impact does this have on I/O strategy?"
  - "Which parallel I/O techniques (e.g., MPI‑IO, dedicated I/O processes) are recommended to avoid directory locking and improve scalability on Trillium?"
  - "Why is heavy file I/O a bottleneck in large‑scale computing, particularly on parallel file systems?"
  - "What advantages does $SLURM_TMPDIR offer over creating files directly in /dev/shm for temporary job data?"
  - "How does Slurm manage the cleanup of $SLURM_TMPDIR at job end, and what should users do to stage data in and out?"
  - "What is the purpose of the $SLURM_TMPDIR environment variable on Trillium compute nodes, and where does it point compared to the general‑purpose systems?"
  - "How are the storage quotas and hard‑limit policies defined for $HOME, $SCRATCH, $PROJECT, and $ARCHIVE on Trillium?"
  - "What backup and recovery mechanisms does Trillium provide, and how can a user restore a file that was accidentally deleted?"
  - "What are the recommended ways to transfer files larger than 10 GB to or from Trillium, and how should the datamover nodes be used?"
  - "How can users manage file ownership and sharing on Trillium using POSIX ACLs, including setting, checking, inheriting, and removing permissions?"
  - "What connection limits apply to login and datamover nodes, and what strategies (e.g., bundling files, using Globus) help avoid time‑outs?"
  - "Why does handling large collections of files help reduce stress on the archive system and stay within your inode quota?"
  - "What is the recommended procedure for moving less than 10 GB of data to and from Trillium using rsync or scp?"
  - "How does the visibility of Trillium login nodes and datamovers from outside SciNet impact data transfer operations?"
  - "Why can't ACLs be used to grant permissions on files or directories you don't own?"
  - "What risks arise from giving other users write permission on the top level of your home directory?"
  - "How should you structure subdirectories in your home directory to allow other users to access or manipulate files safely?"
  - "How can you apply an ACL recursively to existing files and directories?"
  - "What command can be used to grant all members of a group read, write, and execute permissions?"
  - "Who needs to set the proper ACL on the /project/G/GROUP level to allow users from other groups to access the files?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

Understanding the various file systems, and how to use them properly, is critical to optimizing your workflow and being a good citizen of the shared system. This page describes the various Trillium file systems and how to use them properly.

## Performance

With the exception of /archive, the Trillium file systems use [VAST](https://www.vastdata.com/), an all-flash NVMe parallel file system. It provides high throughput for large datasets read or written in parallel from many nodes, and it is designed to handle metadata-heavy workloads as well. Even so, very large numbers of small files are inefficient to manage: they consume inodes, stress the file and archive systems, and are slower to transfer than a few large files. This is something you should keep in mind when planning your input/output strategy for runs on Trillium.

For instance, if you run multi-process jobs, having each process write to its own file is not a scalable I/O solution. The directory is locked by the first process that accesses it, so the other processes must wait. The code becomes considerably less parallel, and the file system may time out while waiting, causing your program to fail mysteriously. Consider using MPI-IO (part of the MPI-2 standard), which allows files to be opened simultaneously by different processes, or using a dedicated process for I/O to which all other processes send their data, and which subsequently writes this data to a single file.

## Purpose of each file system

Trillium accesses several different file systems. Note that not all of these file systems are available to all users.

### /home ($HOME)

/home is intended for individual user files, and for common software or small datasets shared within a group, provided the quota is respected. Otherwise you may consider /scratch or /project. /home is read-only on the compute nodes.

### /scratch ($SCRATCH)

/scratch is intended for temporary or transient files, checkpoint dumps, the results of your computations and simulations, or any material that can be easily recreated or reacquired. You may use scratch as well for any intermediate step in your workflow, provided it does not create too much I/O (input/output) or too many small files on this storage pool. Once you have your final results, those that you want to keep for the long term, you may migrate them to /project or /archive. /scratch has no backups. There is currently no automatic purging policy on Trillium, but scratch is not a long-term storage location.

### /project ($PROJECT)

/project is available to every group, with 1 TB by default; groups with a RAC storage allocation receive a larger amount. It is intended for common group software, large static datasets, or any material very costly to be reacquired or re-generated by the group, associated with jobs currently running on Trillium. Material on /project is expected to remain relatively immutable over time. **You should think of $PROJECT as if it were $STATIC.** Temporary or transient files should be kept on scratch, not project. Users abusing the project file system and using it as scratch will be flagged and contacted.

### /archive ($ARCHIVE)

/archive is available to groups whose PIs hold a RAC storage allocation, and is the **nearline** storage pool. It is used to offload semi-active material temporarily from any of the above file systems. In practice, users offload and recall material as part of their regular workflow, or when they reach their quotas on scratch or project. That material can remain on HPSS for a few months to a few years. /archive is not mounted on the login, compute, or datamover nodes.

### /dev/shm (RAM)

On the Trillium nodes a RAM disk is available. It is much faster than real disk: up to 566 GB of the node's memory (about 75% of usable RAM), less whatever your application uses, may be used as a temporary **local** file system. This is particularly useful in the early stages of migrating desktop-computing codes to an HPC platform, especially those that use a lot of file I/O (input/output). Using a lot of I/O is a bottleneck in large scale computing, especially on parallel file systems, since the files are synchronized across the whole network.

Files you create directly in `/dev/shm` are not removed when your job ends; delete them yourself. Prefer `$SLURM_TMPDIR`, whose contents Slurm deletes at job end. See [Using node-local storage](using_node-local_storage.md) for how to stage data in and out.

### $SLURM_TMPDIR (RAM)

For consistency with the general-purpose Alliance clusters (Nibi, Fir, Rorqual, and Narval), the environment variable $SLURM_TMPDIR will be set on Trillium compute jobs. Note that this variable will point to the RAM disk, not to local hard drives. The $SLURM_TMPDIR directory is empty when your job starts, and its contents are deleted when the job finishes.

Trillium compute nodes have no local disks, so `$SLURM_TMPDIR` lives in memory (RAM disk), in contrast to the general-purpose systems (Fir, Nibi, Rorqual, and Narval), where this variable points to a directory on a node-local SSD.

## Quotas

You should understand what each file system is for and how to use it properly. The table below summarizes them.

| location | quota | expiration time | on login nodes | on compute nodes |
| --- | --- | --- | --- | --- |
| $HOME | 100 GB and 1,000,000 files per user | | yes | read-only |
| $SCRATCH | 25 TB and 10,000,000 files per user | none at present | yes | yes |
| $PROJECT | 1 TB and 2,000,000 files per default group; RAC groups receive a larger allocation with proportionally more files | | yes | read-only |
| $ARCHIVE | by RAC storage allocation | | no | no |

The VAST quotas in the table are soft quotas. A hard limit of 1.1 times the soft quota applies after a 12-hour grace period; for the default allocations, the hard limits are 110 GB on $HOME, 27.5 TB on $SCRATCH, and 1.1 TB on $PROJECT.

* Compute nodes do not have local storage.
* Archive space is on HPSS, is dual-copy, and is not accessible on the login, compute, or datamover nodes.
* A snapshot is not a replica of all data or of every version that ever existed.

### How much disk space do I have left?

The `diskusage_report` command, available on the Trillium login nodes and datamovers, reports how much space and how many files you are using on the home, scratch, project, and nearline file systems. Use `--home`, `--scratch`, `--project`, or `--nearline` to restrict the report, and `--all_users` to show every member of your group's project allocation. See [Storage and file management](storage_and_file_management.md) for an example of its output.

### Scratch purging

There is currently no automatic purging policy for /scratch on Trillium. Scratch is still not a long-term storage location and has no backups: move anything you need to keep to /project or /archive. A purging policy may be introduced in the future; this page will be updated if that happens.

## Backup policy

Trillium does not currently provide version-based backups. The VAST file systems keep native snapshots, which can be used to recover recently deleted or modified files with `oops`; see [Recovering deleted files](#recovering-deleted-files) below. Snapshots are not a replica of all data and are retained only for a limited time. Keep important files in `/project` or `/archive`, and copy anything you cannot recreate off the system.

### Recovering deleted files

The VAST file system keeps snapshots of your files. If you delete a file by accident, run `oops` in the directory where it lived, or pass a directory name, to see whether a recent snapshot contains a copy. Copy the file back from the snapshot path with `cp`; snapshots are read-only. Files can only be recovered while the snapshot is retained.

## Handling large collections of files

Formats that encapsulate and compact very large numbers of small files can be more performant and convenient than handling those small files directly in the file system. They also reduce stress on the archive system, since tape is not designed for many small files, and help you stay within your inode quota. See [Handling large collections of files](handling_large_collections_of_files.md) for details.

## Moving data

Data for analysis and final results must be moved to and from Trillium. There are several ways to do this.

### Using rsync/scp

**Move amounts less than 10 GB through the login nodes.**

* Trillium login nodes and datamovers are visible from outside SciNet.
* Use `scp` or `rsync` to `trillium.scinet.utoronto.ca` or `trillium.alliancecan.ca` (no difference).
* Transfers larger than about 10 GB will time out.

**Move amounts greater than 10 GB through the datamover nodes.**

* From a login node, ssh to `tri-dm{1,2,3,4}`. From there you can transfer to or from the cluster.
* Alternatively, you may also login/scp/rsync directly to the datamovers from the outside:
  tri-dm1.scinet.utoronto.ca
  tri-dm2.scinet.utoronto.ca
  tri-dm3.scinet.utoronto.ca
  tri-dm4.scinet.utoronto.ca
* If you do this often, consider using [Globus](../getting-started/globus.md), a web-based tool for data transfer.

You can make at most 4 connections in a 2-minute window to the login or datamover nodes, so bundle your transfers: pass several files to `scp` or `rsync`, copy whole directories, or create a tar archive, transfer it, and extract it at the other end.

To transfer smaller files between Trillium and other Digital Research Alliance of Canada clusters, use the SSH agent forwarding flag `-A` when logging in to the other cluster. For example, to copy files to Trillium from Nibi use:

```bash
ssh -A USERNAME@nibi.alliancecan.ca
```

then perform the copy:

```bash
[USERNAME@l1.nibi ~]$ scp file USERNAME@trillium.alliancecan.ca:/scratch/USERNAME/
```

### Using Globus

See the [Globus](../getting-started/globus.md) page for comprehensive documentation.

The Trillium "endpoint" for Globus is `alliancecan#trillium`; the HPSS endpoint is `alliancecan#hpss`.

### Moving data to HPSS/Archive/Nearline

HPSS is for long-term storage of data.

* HPSS is a tape-based storage solution, and is SciNet's nearline, a.k.a. archive, facility.
* Storage space on HPSS is allocated through the annual [Resource Allocation Competition](../running-jobs/resource_allocation_competition.md) administered by the Digital Research Alliance of Canada.

## File ownership management and access control lists

* By default at SciNet, users in the same group have read permission on each other's files, but not write permission.
* You can use an access control list (**ACL**) to let your supervisor (or another user within your group) manage files for you (i.e., create, move, rename, delete), while still retaining your access and permission as the original owner of the files/directories. You may also let users in other groups or whole other groups access (read, execute) your files using this same mechanism.

### Using setfacl/getfacl

VAST supports POSIX ACLs, which you can manage with the standard `setfacl` and `getfacl` commands. For example, to give a supervisor read, write, and execute permission on a directory:

```bash
setfacl -m u:SUPERVISOR:rwx /project/G/GROUP/DIR
```

To check the ACL on a file or directory:

```bash
getfacl /project/G/GROUP/DIR
```

To remove that permission:

```bash
setfacl -x u:SUPERVISOR /project/G/GROUP/DIR
```

To make new files and directories inside `DIR` inherit the same permission, add a default ACL:

```bash
setfacl -d -m u:SUPERVISOR:rwx /project/G/GROUP/DIR
```

Default ACLs apply only to directories and control the permissions of files and directories created later inside them.

NOTES:

* To apply an ACL recursively to existing files and directories, use `setfacl -R`.
* To give all members of your group read, write, and execute permission, you can also use the plain Unix `chmod g+rwx` command.
* In the case of /project, your group's supervisor will need to set the proper ACL on the `/project/G/GROUP` level in order to let users from other groups access your files.
* ACLs do not let you give away permissions to files or directories that do not belong to you.
* We highly recommend that you never give write permission to other users on the top level of your home directory (`/home/G/GROUP/[owner]`), since that would seriously compromise your privacy, in addition to disabling SSH key authentication, among other things. If necessary, make specific subdirectories under your home directory so that other users can manipulate or access files from those.

See `man setfacl` and `man getfacl` for more information.