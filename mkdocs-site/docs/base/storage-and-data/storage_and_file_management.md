---
title: "Storage and file management"
slug: "storage_and_file_management"
lang: "base"

source_wiki_title: "Storage and file management"
source_hash: "9d030b660c1f09d4c5ae63823a6fc8a9"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:34:16.817133+00:00"

tags:
  []

keywords:
  - "home directory"
  - "parallel write access"
  - "professor's account"
  - "expiration time"
  - "Nearline Space"
  - "diskusage_report"
  - "$HOME"
  - "tape-based backup system"
  - "sharing data"
  - "100 TB per group"
  - "archive and compress"
  - "quota changes"
  - "VastData storage"
  - "handling large collections of files"
  - "Scratch Space"
  - "Purging policy"
  - "nearline storage"
  - "quota"
  - "job scheduler"
  - "Resource Allocation Competition"
  - "$SCRATCH"
  - "scratch storage"
  - "RAS policies"
  - "Quota"
  - "$SLURM_TMPDIR"
  - "Rapid Access Service"
  - "backup snapshot"
  - "scratch space"
  - "filesystem quotas"
  - "project space"
  - "AI program"
  - "nightly backups"
  - "Scratch purging policy"
  - "Backup"
  - "best practices for file cleanup"
  - "shared filesystem"

questions:
  - "What are the recommended uses for the HOME, PROJECT, and SCRATCH filesystems on the clusters?"
  - "How should users manage large collections of small files to avoid negatively affecting shared storage resources?"
  - "Which tool is recommended for transferring significant amounts of data between workstations or clusters, and why?"
  - "What advantages does the project space offer over home or scratch directories for a research group?"
  - "Why is it recommended that data in the project space remain relatively static?"
  - "How can frequent modifications, such as moving or renaming directories, impact the tape‑based backup system?"
  - "What are the recommended use cases for the SCRATCH filesystem, and what precautions must be taken regarding data backup and purging?"
  - "How should the $SLURM_TMPDIR directory be used during a job, and what are its performance benefits and space limitations?"
  - "Which commands and best‑practice steps should users follow to estimate their project‑space consumption and safely delete or archive files?"
  - "$SLURM_TMPDIR 是由哪個組件創建的臨時目錄，它的主要用途是什麼？"
  - "為什麼在程式需要在檔案內搜尋時，先將檔案完整讀入記憶體會更快？"
  - "當檔案數量受到配額限制時，應如何透過歸檔、壓縮或搬移至近線儲存來有效管理大量檔案？"
  - "What problems can arise from parallel write access to files on shared filesystems, and which specialized tool is suggested to avoid them?"
  - "How do the default quotas, backup status, and purging policies vary for Home, Scratch, Project, and Nearline spaces on the Fir and Nibi clusters?"
  - "What steps must a user take to obtain a storage quota increase that exceeds the limits allowed by the Rapid Access Service?"
  - "What are the default quota sizes and file count limits for Home, Scratch, Project, and Nearline spaces on the Narval and Rorqual clusters?"
  - "How do backup policies and data purging rules differ among the filesystems on Trillium and Killarney, particularly for Scratch and Nearline/Archive storage?"
  - "What steps must users follow to request larger storage quotas beyond the default allocations on these systems (e.g., RAS requests, Resource Allocation Competition, RRG/RPP allocations)?"
  - "How can a group request an increase of its storage space to the 100 TB limit under the Rapid Access Service?"
  - "What new RAS policies regarding project and nearline space quotas took effect on April 1 2024?"
  - "What process must be followed if a quota change exceeds the limits permitted by RAS?"
  - "What storage capacities are assigned to the AI program and to faculty members applying AI to other domains?"
  - "How does the system define a backup, and what does the Scratch purging policy say about data expiration?"
  - "Which storage platform serves all filesystems, and what are the implications for data retention and access?"
  - "What are the quota limits for $HOME, $SCRATCH, and $PROJECT for each user group (CIFAR AI Chairs, AI Institute Faculty Affiliates, faculty within an AI program, and faculty applying AI to other domains) in the Vulcan filesystem?"
  - "How long are files kept in the $SCRATCH space before they are purged, and what are the backup retention periods for the home and project filesystems?"
  - "What steps must a user follow to recover a previous version of a file, and what specific information should they provide to technical support?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: false
  qa_generated: false
---

## Overview

We provide a wide range of storage options to cover the needs of our very diverse users. These storage solutions range from high-speed temporary local storage to different kinds of long-term storage, so you can choose the storage medium that best corresponds to your needs and usage patterns. In most cases the [filesystems](https://en.wikipedia.org/wiki/File_system) on our systems are a *shared* resource and for this reason should be used responsibly because unwise behaviour can negatively affect dozens or hundreds of other users. These filesystems are also designed to store a limited number of very large files, which are typically binary since very large (hundreds of MB or more) text files lose most of their interest in being readable by humans. You should therefore avoid storing tens of thousands of small files, where small means less than a few megabytes, particularly in the same directory. A better approach is to use commands like [tar](archiving_and_compressing_files.md) or `zip` to convert a directory containing many small files into a single very large archive file. 

It is also your responsibility to manage the age of your stored data: most of the filesystems are not intended to provide an indefinite archiving service so when a given file or directory is no longer needed, you need to move it to a more appropriate filesystem which may well mean your personal workstation or some other storage system under your control. Moving significant amounts of data between your workstation and one of our systems or between two of our systems should generally be done using [Globus](../getting-started/transferring_data.md). 

Note that our storage systems are not for personal use and should only be used to store research data.

When your account is created on a cluster, your home directory will not be entirely empty. It will contain references to your scratch and [project](project_layout.md) spaces through the mechanism of a [symbolic link](https://en.wikipedia.org/wiki/Symbolic_link), a kind of shortcut that allows easy access to these other filesystems from your home directory. Note that these symbolic links may appear up to a few hours after you first connect to the cluster. While your home and scratch spaces are unique to you as an individual user, the project space is shared by a research group. This group may consist of those individuals with an account sponsored by a particular faculty member or members of a [Resource Allocation Competition](../running-jobs/resource_allocation_competition.md) allocation. A given individual may thus have access to several different project spaces, associated with one or more faculty members, with symbolic links to these different project spaces in the directory projects of your home. Every account has one or many projects. In the folder `projects` within their home directory, each user has a link to each of the projects they have access to. For users with a single active sponsored role, it is the default project of your sponsor while users with more than one active sponsored role will have a default project that corresponds to the default project of the faculty member with the most sponsored accounts.

All users can check the available disk space and the current disk utilization for the *project*, *home* and *scratch* filesystems with the command line utility ***diskusage_report***, available on our clusters. To use this utility, log into the cluster using SSH, at the command prompt type *diskusage_report*, and press the Enter key. Below is a typical output of this utility:

```bash
# diskusage_report
                   Description                Space           # of files
                 Home (username)         280 kB/47 GB              25/500k
              Scratch (username)         4096 B/18 TB              1/1000k
       Project (def-username-ab)       4096 B/9536 GB              2/500k
          Project (def-username)       4096 B/9536 GB              2/500k
```

More detailed output is available using the [Diskusage Explorer](diskusage_explorer.md) tool.

## Storage types

Unlike your personal computer, our systems will typically have several storage spaces or filesystems and you should ensure that you are using the right space for the right task. In this section we will discuss the principal filesystems available on most of our systems and the intended use of each one along with some of its characteristics. 

* **HOME:** While your home directory may seem like the logical place to store all your files and do all your work, in general this isn't the case; your home normally has a relatively small quota and doesn't have especially good performance for writing and reading large amounts of data. The most logical use of your home directory is typically source code, small parameter files and job submission scripts. 
* **PROJECT:** The project space has a significantly larger quota and is well adapted to [sharing data](sharing_data.md) among members of a research group since it, unlike the home or scratch, is linked to a professor's account rather than an individual user. The data stored in the project space should be fairly static, that is to say the data are not likely to be changed many times in a month. Otherwise, frequently changing data, including just moving and renaming directories, in project can become a heavy burden on the tape-based backup system. 
* **SCRATCH**: For intensive read/write operations on large files (> 100 MB per file), scratch is the best choice. However, remember that important files must be copied off scratch since they are not backed up there, and older files are subject to [purging](scratch_purging_policy.md). The scratch storage should therefore be used for temporary files: checkpoint files, output from jobs and other data that can easily be recreated. **Do not regard SCRATCH as your normal storage! It is for transient files that you can afford to lose.**
* **NEARLINE**: Nearline is a tape-based filesystem intended for inactive data. Datasets which you do not expect to access for months are good candidates to be stored in `/nearline`. For more information, see [Using nearline storage](using_nearline_storage.md).
* **SLURM_TMPDIR**: While a job is running, the environment variable `$SLURM_TMPDIR` holds a unique path to a temporary folder on a fast, local filesystem on each compute node allocated to the job. When the job ends, the directory and its contents are deleted, so `$SLURM_TMPDIR` should be used for temporary files that are only needed for the duration of the job. Its advantage, compared to the other networked filesystem types above, is increased performance due to the filesystem being local to the compute node. It is especially well-suited for large collections of small files (for example, smaller than a few megabytes per file). Note that this filesystem is shared between all jobs running on the node, and that the available space depends on the compute node type. A more detailed discussion of using `$SLURM_TMPDIR` is available at this page.

## Project space consumption per user

While the command **diskusage_report** gives the space and file count usage per user on *home* and *scratch*, it shows the total quota of the group on project. It includes all the files from each member of the group. Since the files that belong to a user could however be anywhere in the project space, it is difficult to obtain correct figures per user and per given project in case a user has access to more than one project. However, users can obtain an estimate of their space and file count use on the entire project space by running the command

`lfs quota -u $USER /project`

In addition to that, users can obtain an estimate for the number of files in a given directory (and its subdirectories) using the command `lfs find`, e.g.

```console
lfs find <path to the directory> -type f | wc -l
```

## Best practices

* Regularly clean up your data in the scratch and project spaces, because those filesystems are used for huge data collections.
    * Document your files with [README files](readme_files.md).
    * For any set of files that could be deleted:
        1. Create a temporary directory `toDelete`
        2. Move the files to be deleted to this directory
        3. **Verify** the contents of `toDelete`
        4. Delete `toDelete` recursively.
    * If possible, avoid using `*` and `/` characters in your `rm` commands.
        * Navigate to the parent directory that contains the item(s) to be deleted. Double-check you are in the correct directory.
        * If the directory has a [Makefile](../programming/make.md), it may use `*` and `/` in `rm` commands, but these commands have to be well tested.
    * In shell scripts, if environment variables are used in `rm` commands, each variable has to be tested before use: empty or undefined variables can cause catastrophic errors, and any input value has to be checked against malicious or erroneous use of the script.
* Only use text format for files that are smaller than a few megabytes.
* As far as possible, use scratch and local storage for temporary files. For local storage you can use the temporary directory created by the [job scheduler](../running-jobs/running_jobs.md) for this, named `$SLURM_TMPDIR`.
* If your program must search within a file, it is fastest to do it by first reading it completely before searching.
* If you no longer use certain files but they must be retained, [archive and compress](archiving_and_compressing_files.md) them, and if possible move them to an alternative location like [nearline](using_nearline_storage.md).
* For more on managing many files, see [Handling large collections of files](handling_large_collections_of_files.md), especially if you are limited by a quota on the number of files. 
* Having any sort of parallel write access to a file stored on a shared filesystem like home, scratch and project is likely to create problems unless you are using a specialized tool such as [MPI-IO](https://en.wikipedia.org/wiki/Message_Passing_Interface#I/O). 
* If your needs are not well served by the available storage options please contact [technical support](../support/technical_support.md).

## Filesystem quotas and policies

In order to ensure that there ist adequate space for all users, there are a variety of quotas and policy restrictions concerning backups and automatic purging of certain filesystems. 
By default on our clusters, each user has access to the home and scratch spaces, and each group has access to 1 TB of project space. Small increases in project and scratch spaces are available through our [Rapid Access Service](../policies/rapid_access_service.md). Larger increases in project spaces are available through the annual [Resource Allocation Competition](../running-jobs/resource_allocation_competition.md). You can see your current quota usage for various filesystems on our clusters using the command [`diskusage_report`](storage_and_file_management.md#overview).

=== "Fir"

    | Filesystem Characteristics | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- |
    | **Filesystem** | **Default Quota** | **Lustre-based** | **Backed up** | **Purged** | **Available by Default** | **Mounted on Compute Nodes** |
    | Home Space | 50 GB and 500K files per user[^1] | Yes | Yes | No | Yes | Yes |
    | Scratch Space | 20 TB and 1M files per user | Yes | No | Files older than 60 days are purged.[^2] | Yes | Yes |
    | Project Space | 1 TB and 500K files per group[^3] | Yes | Yes | No | Yes | Yes |
    | Nearline Space | 2 TB and 5000 files per group[^4] | Yes | Yes | No | Yes | No |

    [^1]: This quota is fixed and cannot be changed.
    [^2]: See [Scratch purging policy](scratch_purging_policy.md) for more information.
    [^3]: Project space can be increased to 40 TB per group by a RAS request, subject to the limitations that the minimum project space per quota cannot be less than 1 TB and the sum over all four general-purpose clusters cannot exceed 43 TB. The group's sponsoring PI should write to [technical support](../support/technical_support.md) to make the request.
    [^4]: Nearline space can be increased to 100 TB per group by a RAS request, summed over all four general-purpose clusters. The group's sponsoring PI should write to [technical support](../support/technical_support.md) to make the request.

    Since April 1, 2024, new Rapid Access Service (RAS) policies allow larger quotas for the project and nearline spaces. For more details, see the "Storage" section at [Rapid Access Service](../policies/rapid_access_service.md). Quota changes larger than those permitted by RAS will require an application to the annual [Resource Allocation Competition](../running-jobs/resource_allocation_competition.md). 

=== "Nibi"

    | Filesystem Characteristics | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- |
    | **Filesystem** | **Default Quota** | **Lustre-based** | **Backed up** | **Purged** | **Available by Default** | **Mounted on Compute Nodes** |
    | Home Space | 50 GB and 500K files per user[^5] | No | Yes | No | Yes | Yes |
    | Scratch Space | 20 TB hard / 1TB soft and 1M files per user[^6] | No | No | No | Yes | Yes |
    | Project Space | 1 TB and 500K files per group[^7] | No | Yes | No | Yes | Yes |
    | Nearline Space | 10 TB and 5000 files per group[^8] | Yes | Yes | No | Yes | No |

    [^5]: This quota is fixed and cannot be changed.
    [^6]: A 1 TB soft quota on scratch applies to each user. A "soft quota" means you may temporarily exceed the 1 TB limit for up to 60 days; after this period, no additional files may be written to scratch. Files may be written again once the user has removed or deleted enough files to bring their total scratch use under 1 TB. See [Scratch purging policy](scratch_purging_policy.md) for more information.
    [^7]: Project space can be increased to 40 TB per group by a RAS request, subject to the limitations that the minimum project space per quota cannot be less than 1 TB and the sum over all four general-purpose clusters cannot exceed 43 TB. The group's sponsoring PI should write to [technical support](../support/technical_support.md) to make the request.
    [^8]: Nearline space can be increased to 100 TB per group by a RAS request, summed over all four general-purpose clusters. The group's sponsoring PI should write to [technical support](../support/technical_support.md) to make the request.

    Since April 1, 2024, new Rapid Access Service (RAS) policies allow larger quotas for project and nearline spaces. For more details, see the "Storage" section at [Rapid Access Service](../policies/rapid_access_service.md). Quota changes larger than those permitted by RAS will require an application to the annual [Resource Allocation Competition](../running-jobs/resource_allocation_competition.md).  

=== "Narval and Rorqual"

    | Filesystem Characteristics | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- |
    | **Filesystem** | **Default Quota** | **Lustre-based** | **Backed up** | **Purged** | **Available by Default** | **Mounted on Compute Nodes** |
    | Home Space | 50 GB and 500K files per user[^9] | Yes | Yes | No | Yes | Yes |
    | Scratch Space | 20 TB and 1M files per user | Yes | No | Files older than 60 days are purged.[^10] | Yes | Yes |
    | Project Space | 1 TB and 500K files per group[^11] | Yes | Yes | No | Yes | Yes |
    | Nearline Space | 1 TB and 5000 files per group[^12] | Yes | Yes | No | Yes | No |

    [^9]: This quota is fixed and cannot be changed.
    [^10]: See [Scratch purging policy](scratch_purging_policy.md) for more information.
    [^11]: Project space can be increased to 40 TB per group by a RAS request, subject to the limitations that the minimum project space per quota cannot be less than 1 TB and the sum over all four general-purpose clusters cannot exceed 43 TB. The group's sponsoring PI should write to [technical support](../support/technical_support.md) to make the request.
    [^12]: Nearline space can be increased to 100 TB per group by a RAS request, summed over all four general-purpose clusters. The group's sponsoring PI should write to [technical support](../support/technical_support.md) to make the request.

    Since April 1, 2024, new Rapid Access Service (RAS) policies allow larger quotas for project and nearline spaces. For more details, see the "Storage" section at [Rapid Access Service](../policies/rapid_access_service.md). Quota changes larger than those permitted by RAS will require an application to the annual [Resource Allocation Competition](../running-jobs/resource_allocation_competition.md).  

=== "Trillium"

    | Filesystem Characteristics | | | | |
    | --- | --- | --- | --- | --- |
    | **Location** | **Quota** | **Expiration Time** | **On Login Nodes** | **On Compute Nodes** |
    | $HOME | 100 GB and 1,000,000 files per user | | yes | read-only |
    | $SCRATCH | 25 TB and 10,000,000 files per user | none at present | yes | yes |
    | $PROJECT | 1 TB and 2,000,000 files per default group; RAC groups receive a larger allocation with proportionally more files | | yes | read-only |
    | $ARCHIVE | by RAC storage allocation | | no | no |

    * Compute nodes do not have local storage.
    * Archive (a.k.a. nearline) space is on [HPSS](https://docs.scinet.utoronto.ca/index.php/HPSS)
    * Trillium does not currently provide version-based backups. The VAST file systems keep native snapshots, which can be used to recover recently deleted or modified files with `oops` while the snapshot is retained. A snapshot is not a replica of all data or of every version that ever existed.
    * RAS cannot increase project ($PROJECT) or nearline ($ARCHIVE) quotas on Trillium. Larger project allocations are available through the annual RAC, with the file quota scaled proportionally.

=== "Killarney"

    | Filesystem Characteristics | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- |
    | **Location** | **Quota** | | **Expiration Time** | **Backed Up** | **On Login Nodes** | **On Compute Nodes** |
    | $HOME | 50 GB per user | | none | yes | yes | yes |
    | $SCRATCH | AI Institute CIFAR Chairs | 2 TB per user | 2 months | no | yes | yes |
    | | AI Institute Faculty Affiliates | 1 TB per user | | | | |
    | | Faculty members, within an AI program | 500 GB per user | | | | |
    | | Faculty members, applying AI to other domains | 250 GB per user | | | | |
    | $PROJECT | AI Institute CIFAR Chairs | 5 TB | none | yes | yes | yes |
    | | AI Institute Faculty Affiliates | 2 TB | | | | |
    | | Faculty members, within an AI program | 1 TB | | | | |
    | | Faculty members, applying AI to other domains | 500 GB | | | | |

    * All filesystems are served from VastData storage
    * Backup means a recent snapshot, not an archive of all data that ever was.
    * See [Scratch purging policy](scratch_purging_policy.md) for more information on **expiration time**.

=== "TamIA"

    | Filesystem Characteristics | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- |
    | **Location** | **Quota** | | **Expiration Time** | **Backed Up** | **On Login Nodes** | **On Compute Nodes** |
    | $HOME | 25 GB per user | | none | no | yes | yes |
    | $SCRATCH | CIFAR AI Chairs | 2 TB per user | 2 months | no | yes | yes |
    | | AI Institute Faculty Affiliates | 1 TB per user | | | | |
    | | Faculty members, within an AI program | 500 GB per user | | | | |
    | | Faculty members, applying AI to other domains | 500 GB per user | | | | |
    | $PROJECT | CIFAR AI Chairs | 5 TB | none | no | yes | yes |
    | | AI Institute Faculty Affiliates | 2 TB | | | | |
    | | Faculty members, within an AI program | 500 GB | | | | |
    | | Faculty members, applying AI to other domains | 500 GB | | | | |

    * See [Scratch purging policy](scratch_purging_policy.md) for more information on **expiration time**.

=== "Vulcan"

    | Filesystem Characteristics | | | | | | |
    | --- | --- | --- | --- | --- | --- | --- |
    | **Location** | **Quota** | | **Expiration Time** | **Backed Up** | **On Login Nodes** | **On Compute Nodes** |
    | $HOME | 50 GB per user | | none | yes | yes | yes |
    | $SCRATCH | AI Institute CIFAR Chairs | 5 TB per user | 2 months | no | yes | yes |
    | | AI Institute Faculty Affiliates | 5 TB per user | | | | |
    | | Faculty members, within an AI program | 5 TB per user | | | | |
    | | Faculty members, applying AI to other domains | 5 TB per user | | | | |
    | $PROJECT | AI Institute CIFAR Chairs | 12.5 TB | none | yes | yes | yes |
    | | AI Institute Faculty Affiliates | 10 TB | | | | |
    | | Faculty members, within an AI program | 7.5 TB | | | | |
    | | Faculty members, applying AI to other domains | 5 TB | | | | |

    * See [Scratch purging policy](scratch_purging_policy.md) for more information on **expiration time**.

The backup policy on the home and project space is nightly backups which are retained for 30 days, while deleted files are retained for a further 60 days; note that is entirely distinct from the age limit for purging files from the scratch space. Trillium does not currently provide these backups; see the Trillium tab above for snapshot recovery. On a cluster that provides backups, contact [technical support](../support/technical_support.md) with the full path for the file(s) and desired version (by date) if you wish to recover a previous version.

## See also

* [Diskusage Explorer](diskusage_explorer.md)
* [Project layout](project_layout.md)
* [Using nearline storage](using_nearline_storage.md)
* [Sharing data](sharing_data.md)
* [Transferring data](../getting-started/transferring_data.md)
* [Tuning Lustre](tuning_lustre.md)
* [Archiving and compressing files](archiving_and_compressing_files.md)
* [Handling large collections of files](handling_large_collections_of_files.md)
* Parallel I/O introductory tutorial