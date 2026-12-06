---
title: "Job scheduling policies/en"
slug: "job_scheduling_policies"
lang: "en"

source_wiki_title: "Job scheduling policies/en"
source_hash: "f9a2f76749e8d2e12fbb6d66b9a1ad80"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:33:26.903350+00:00"

tags:
  - slurm

keywords:
  - "walltime"
  - "sshare2"
  - "RecentUsage"
  - "whole nodes"
  - "idle nodes"
  - "base nodes"
  - "11% of group's allocation"
  - "backfilling"
  - "by-core jobs"
  - "RawUsage"
  - "99.66% of group's recent resource use"
  - "fairshare"
  - "large-memory nodes"
  - "time limits"
  - "GPU nodes"
  - "NormShares"
  - "resource allocation"
  - "fairshare priority"
  - "grad2"
  - "scheduling policy updates"
  - "Slurm MaxSubmit"
  - "fair tree algorithm"
  - "LevelFS"
  - "whole-node jobs"
  - "job limit 1000"
  - "priority hierarchy (grad2 < postdoc3 < prof1)"
  - "memory nodes"
  - "queued jobs"
  - "run time"
  - "by-node partitions"
  - "regular nodes"
  - "Resource Allocation Project"
  - "sshare command"
  - "lower than average fairshare"
  - "partition-stats"
  - "Scaled_LevelFS"
  - "RawShares"
  - "PercentUse"
  - "by-core partitions"

questions:
  - "How is job priority determined on the cluster, and what role does the “fair tree” algorithm play in that process?"
  - "What does the `--account` argument in `sbatch` specify, and how do the different account code prefixes (e.g., `rrg-`, `rpp-`, `def-`) indicate the type of project?"
  - "How does the `sshare` command display a project’s share, recent usage, and LevelFS, and how do these metrics influence scheduling priority for the project and its individual users?"
  - "How does grad2’s 1‑share allocation and 99.66 % recent resource usage result in a lower‑than‑average fairshare within the group?"
  - "Why are jobs submitted by grad2 expected to have slightly less priority than those from postdoc3, and those from postdoc3 less priority than jobs from prof1?"
  - "What is the overall relationship described between share allocation, resource consumption, and job‑submission priority among the group members?"
  - "How does a group’s fairshare (e.g., def‑prof1) determine the priority of its jobs relative to jobs from other research groups?"
  - "What is the definition and calculation of LevelFS, and how does its value indicate whether an association is over‑served, under‑served, or has no usage?"
  - "What additional information does the sshare2 utility provide compared to sshare, and what are the key fields shown in its output?"
  - "What does the RawShares field represent in this output?"
  - "How is the RecentUsage value derived from the sshare RawUsage?"
  - "Why does the PercentUse column show a value exceeding 100 % (e.g., 452.04 %) for def‑prof1_cpu?"
  - "How does the RecentUsage metric differ from the average usage shown on the Alliance Slurm portal, and how does this affect the calculated PercentUse and Scaled_LevelFS values?"
  - "When is it appropriate to request whole nodes instead of individual cores, and what policies govern inefficient core requests?"
  - "What are the time‑limit partitions on the general‑purpose clusters, and how does backfilling interact with these limits to improve system utilization?"
  - "How does the requested walltime of a job affect which node partitions it is eligible to run on?"
  - "In the `partition-stats` output, what do the two numbers separated by a colon (e.g., `12:170`) signify for each partition and walltime category?"
  - "What is the distinction between “whole‑node” jobs and “by‑core” jobs in the tables, and how does this distinction influence the reported counts of queued, running, and idle resources?"
  - "What criteria are used to route a submitted job to a specific resource category?"
  - "How are nodes allocated for jobs that require the entire resources of the node distinguished from other nodes?"
  - "What is the distinction between \"by-node\" and \"by-core\" partitions in terms of core usage?"
  - "What is the maximum runtime allowed for whole‑node and by‑core jobs on the regular nodes?"
  - "How many base nodes are classified as “regular” with 4 to 8 GB memory per core?"
  - "Which subset of the regular nodes is also permitted to run by‑core jobs of up to three hours?"
  - "What is the relationship between the different time‑based partitions (e.g., 3‑hour, 12‑hour, 24‑hour) described in the text?"
  - "Why should users avoid writing scripts that repeatedly call the `partition-stats` utility, and what should they do instead if they need automated parsing?"
  - "What is the maximum number of pending or running jobs a normal account can have on Narval, Nibi, and Rorqual, and how is this limit enforced?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

*Parent page: [Running jobs](running_jobs.md)*

You can do much work on our clusters by [submitting jobs](running_jobs.md) that specify only the number of cores and a runtime limit.
However if you submit large numbers of jobs, or jobs that require large amounts of resources, you may be able to improve your productivity by understanding the policies affecting job scheduling.

## Priority and fair-share

The order in which jobs are considered for scheduling is determined by *priority*.
Priority on our systems is determined using the "fair tree" algorithm, described [here](https://slurm.schedmd.com/fair_tree.html) and [here](https://slurm.schedmd.com/SC14/BYU_Fair_Tree.pdf).

Each job is charged to a Resource Allocation Project (RAP). 
You specify the project with the `--account` argument to `sbatch`.
The project might hold a grant of CPU or GPU time from a [Resource Allocation Competition](https://www.computecanada.ca/research-portal/accessing-resources/resource-allocation-competitions/), in which case the account code will probably begin with `rrg-` or `rpp-`. Or it could be a non-RAC project, also known as a Rapid Access Service project, in which case the account code will probably begin with `def-`. See [Accounts and Projects](running_jobs.md#accounts-and-projects) for how to determine what account codes you can use.

Every project has a target usage level.  RAC projects have target levels determined by the number of CPU-years or GPU-years granted with each RAC award.  Non-RAC projects (i.e. `def-` accounts) all have equal target levels, and that equal value is adjusted every few minutes based on the number of projects that are active on the cluster.

**See also:** [Allocations and compute scheduling](allocations_and_compute_scheduling.md).

### Target and recent usage with `sshare`

As an example let us imagine a research group with the account code `def-prof1`. Members of this imaginary group have user names `prof1`, `grad2` and `postdoc3`. We can examine the group's usage and share information with the `sshare` command as shown below. Note that we must append `_cpu` or `_gpu` to the end of the account code, as appropriate, since CPU and GPU use are tracked separately.

```bash
[prof1@login1 ~]$ sshare -l -A def-prof1_cpu -u prof1,grad2,postdoc3
        Account      User  RawShares  NormShares     RawUsage ...  EffectvUsage ...    LevelFS ...
 -------------- --------- ---------- ----------- ------------ ... ------------- ... ---------- ...
 def-prof1_cpu                106677    0.000495 420830929919 ...      0.003531       0.140102 ...
  def-prof1_cpu     prof1          1    0.111111            0 ...      0.000000 ...        inf ...   
  def-prof1_cpu     grad2          1    0.111111 419393441764 ...      0.996584 ...   0.111492 ...
  def-prof1_cpu  postdoc3          1    0.111111   1437488154 ...      0.003416 ...  32.528263 ...
```

The output shown above has been simplified by removing several fields which are not relevant to this discussion. 
Furthermore the line that is *most* important for scheduling is the first one, highlighted in red.
This line describes the status of the project relative to all other projects using the cluster. 
In this example, the research group share is 0.0495% and they have used 0.3531% of the resources on the cluster.
The group's LevelFS is 0.14 which is quite low as the group has used more than their allocated share of resources. We would expect that jobs submitted by this group to have a fairly low priority.

Successive lines describe the status of each user relative to other users *in this project*. 
Reading the 3rd line, `grad2` has 1 share allocated within his group, representing 11% of the group's allocation, is responsible for 99.66% of the group's recent resource use and therefore has a lower than average level fairshare within the group. We would expect that jobs submitted by `grad2` to have slightly less priority than jobs submitted by `postdoc3`, which would have less priority than jobs submitted by `prof1`.
The priority of jobs belonging to `def-prof1` group as compared to the priority of jobs belonging to other research groups is determined solely by the group’s fairshare and not the users fairshare within the group.

The project by itself, or the user within a project, is referred to as an "association" in the Slurm documentation.
* `Account`, obviously, is the project name with `_cpu` or `_gpu` appended.
* `User`: Notice that the first line of output, the highlighted line, does not include a user name. 
* `RawShares` is proportional to the number of CPU-years or GPU-years that was granted to the project for use on this cluster in the Resource Allocation Competition. All non-RAC accounts have small equal numbers of shares.
    * For numeric reasons, inactive `def-` accounts (which do not have pending or running jobs) are given only one share.  Activity is checked periodically, so if you submit a job with an inactive account, it may take up to 15 minutes before the account shows the expected `RawShares` and `LevelFS`.
* `NormShares` is the number of shares assigned to the user or account divided by the total number of assigned shares within the level. So for the first line, the NormShares of 0.000495 is the fraction of the shares held by the project, relative to all other projects. The NormShares of 0.111111 on the other three lines are the fraction of shares held by each member of the project relative to the other members. (This project has nine members, but we only asked for information about three.)
* `RawUsage` is calculated from the total number of resource-seconds (that is, CPU time, GPU time, and memory) that have been charged to this account.  Past usage is discounted with a [half-life](https://en.wikipedia.org/wiki/Half-life) of one week, so usage more than a few weeks in the past will have only a small effect on priority.
* `EffectvUsage` is the association's usage normalized with its parent; that is, the project's usage relative to other projects, the user's relative to other users in that project. In this example, `grad2` has 99.66% of the project's usage, while `postdoc3` has 0.34%.
* `LevelFS` is the association's fairshare value compared to its siblings, calculated as `NormShares / EffectvUsage`.
    * If an association is over-served, the value is between 0 and 1.
    * If an association is under-served, the value is greater than 1. Associations with no usage receive the highest possible value, infinity.
    * For inactive `def-` accounts having `RawShares` set to one, the `LevelFS` equals a meaningless small number close to 0.0001.

A project which consistently uses its target amount will have a LevelFS near 1.0. If the project uses more than its target, then its LevelFS will be below 1.0 and the priority of new jobs belonging to that project will also be low. If the project uses less than its target usage then its LevelFS will be greater than 1.0 and new jobs will enjoy high priority.

In practice, the normalization factors used for `NormShares` and `EffectvUsage` are not the same. Consequently, `LevelFS` is not exactly equal to 1.0 when the usage matches the target. The `sshare2` utility can correct this discrepancy.

### Target and recent usage with `sshare2`

The `sshare2` utility receives a reduced set of arguments and prints only the most relevant fields. Here is an example with the same account used in the previous section.

```bash
[prof1@login1 ~]$ sshare2 -A def-prof1_cpu
 Account               RawShares  RecentUsage   PercentUse   Scaled_LevelFS
 -------------------- ---------- ------------ ------------ ----------------
 def-prof1_cpu            106677       482222      452.04%         0.221220
```

The different fields are:

* `RawShares`: same value as that reported by `sshare`.
* `RecentUsage`: this is the `sshare`'s `RawUsage` value downscaled by a factor that removes its time component (in seconds), which makes the result in the same units and scale as the `RawShares`.
    * Note: the `RecentUsage` behaves like a weighted average where the most recent usage has the most value. That is why the recent usage can look different than the average usage displayed on the [Alliance Slurm portal](https://portal.alliancecan.ca/slurm/), especially when the usage is not constant over time.
* `PercentUse`: equivalent to `RecentUsage / RawShares`, as a percentage.
    * When `RawShares` is 0 or 1, the result is `NA` because the account has expired or is inactive, respectively.
* `Scaled_LevelFS`: equivalent to `RawShares / RecentUsage` and similar to `sshare`'s `LevelFS`, but a value of 1.0 really means a recent usage equivalent to the target.

For convenience, when no account is specified on the command line, `sshare2` displays the information for all accounts associated to the current user. Optionally, the `-n` flag can be specified to remove the table header.

```bash
[prof1@login1 ~]$ sshare2 -n
 def-prof1_cpu            106677       482222      452.04%         0.221220
 def-prof1_gpu                 1            0           NA    872691.969325
```

## Whole nodes versus cores

Applications which can efficiently use more cores than are found in a single node may benefit from being scheduled on **whole nodes**. Some clusters have nodes reserved for jobs which request one or more entire nodes. See [whole nodes](advanced_mpi_scheduling.md#whole-nodes) on the page [Advanced MPI scheduling](advanced_mpi_scheduling.md) for example scripts and further discussion.

Note that requesting an inefficient number of processors for a calculation simply in order to take advantage of whole-node scheduling will be construed as abuse of the system. For example, a program which takes just as long to run on 192 cores as on 64 cores should request 64 cores, not 192. 

If you have huge amounts of serial work and can efficiently use [META-Farm](meta-farm.md), [GNU Parallel](gnu_parallel.md), [GLOST](glost.md), or [other techniques](https://docs.scinet.utoronto.ca/index.php/Running_Serial_Jobs_on_Niagara) to pack serial processes onto a single node, you are also welcome to use whole-node scheduling.

## Time limits

[Trillium](../clusters/trillium.md) accepts jobs of up to 24 hours run-time, [Fir](../software/fir.md), [Narval](../clusters/narval.md), [Nibi](../clusters/nibi.md) and [Rorqual](../clusters/rorqual.md) up to 7 days.
These limits are subject to change at the discretion of each site's sysadmin team.

On the general-purpose clusters, longer jobs are restricted to use only a fraction of the cluster by *partitions*. There are partitions for jobs of
* 3 hours or less,
* 12 hours or less,
* 24 hours (1 day) or less,
* 72 hours (3 days) or less,
* 7 days or less

Because any job of 3 hours is also less than 12 hours, 24 hours, and so on, shorter jobs can always run in partitions with longer time-limits. A shorter job will have more scheduling opportunities than an otherwise-identical longer job.

### Backfilling

The scheduler employs [backfilling](https://slurm.schedmd.com/sched_config.html) to improve overall system usage.

> Without backfill scheduling, each partition is scheduled strictly in priority order, which typically results in significantly lower system utilization and responsiveness than otherwise possible. Backfill scheduling will start lower priority jobs if doing so does not delay the expected start time of any higher priority jobs. Since the expected start time of pending jobs depends upon the expected completion time of running jobs, reasonably accurate time limits are important for backfill scheduling to work well.

Backfilling will primarily benefit jobs with short time limits, e.g. under 3 hours.

## Percentage of the nodes you have access to

This section aims at giving some insight into how the general-purpose clusters (Fir, Narval, Nibi, Rorqual) are partitioned. 

First, the nodes are partitioned into four different categories: 
* Base nodes, which have 4 or 8 GB of memory per core
* Large memory nodes, which have 16 to 96 GB of memory per core
* GPU nodes

Upon submission, your job will be routed to one of these categories based on what resources are requested. 

Second, within each of the above categories, some nodes are reserved for jobs which can make use of complete nodes (i.e. jobs which use all of the resources available on the allocated nodes). If your job only uses a few cores (or a single core) out of each node, it is only allowed to use a subset of the category. These are referred to as "by-node" and "by-core" partitions.

Finally, the nodes are partitioned based on the walltime requested by your job. Shorter jobs have access to more resources. For example, a job with less than 3 hours of requested walltime can run on any node that allows 12 hours, but there are nodes which accept 3 hour jobs that do *not* accept 12 hour jobs.

The utility `partition-stats` shows
* how many jobs are waiting to run ("queued") in each partition,
* how many jobs are currently running,
* how many nodes are currently idle, and
* how many nodes are assigned to each partition.

Here is some sample output from `partition-stats`:

```text
[user@login1 ~]$ partition-stats

Node type |                     Max walltime
          |     3 hr   |   12 hr   |   24 hr   |   72 hr   |   168 hr  |
----------|-------------------------------------------------------------
       Number of Queued Jobs by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |    12:170  |   69:7066 |   70:7335 |  386:961  |   59:509  |
Large Mem |     0:0    |    0:0    |    0:0    |    0:15   |    0:1    |
GPU       |     5:14   |    3:8    |   21:1    |  177:110  |    1:5    |
----------|-------------------------------------------------------------
      Number of Running Jobs by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |     8:32   |   10:854  |   84:10   |   15:65   |    0:674  |
Large Mem |     0:0    |    0:0    |    0:0    |    0:1    |    0:0    |
GPU       |     5:0    |    2:13   |   47:20   |   19:18   |    0:3    |
----------|-------------------------------------------------------------
        Number of Idle nodes by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |    16:9    |   15:8    |   15:8    |    7:0    |    2:0    |
Large Mem |     3:1    |    3:1    |    0:0    |    0:0    |    0:0    |
GPU       |     0:0    |    0:0    |    0:0    |    0:0    |    0:0    |
----------|-------------------------------------------------------------
       Total Number of nodes by partition Type (by node:by core)
----------|-------------------------------------------------------------
Regular   |   871:431  |  851:411  |  821:391  |  636:276  |  281:164  |
Large Mem |    27:12   |   27:12   |   24:11   |   20:3    |    4:3    |
GPU       |   156:78   |  156:78   |  144:72   |  104:52   |   13:12   |
----------|-------------------------------------------------------------
```

Looking at the first entry in the table, at the upper left, the numbers `12:170`, `0:0`, and `5:14` mean that there were
* 12 jobs waiting to run which requested 
    * whole nodes,
    * less than 8GB of memory per core, and 
    * 3 hours or less of run time. 
* 170 jobs waiting which requested
    * less than whole nodes and were therefore waiting to be scheduled on individual cores,
    * less than 8GB memory per core, and
    * 3 hours or less of run time. 
* 5 jobs waiting which requested 
    * a whole node equipped with GPUs and
    * 3 hours or less of run time.
* 14 jobs waiting which requested
    * single GPUs and
    * 3 hours or less of run time.

There were no jobs running or waiting which requested large-memory nodes and 3 hours of run time.

At the bottom of the table we find the division of resources by policy, independent of the immediate number of jobs. Hence there are 871 base nodes, called "regular" here (that is, nodes with 4 to 8 GB memory per core), which may receive whole-node jobs of up to 3 hours. Of those 871, 
* 431 of them may also receive by-core jobs of up to three hours, 
* 851 of them may receive whole-node jobs of up to 12 hours, 
* and so on.

It may help to think of these partitions as being like [Matryoshka (Russian) dolls](https://en.wikipedia.org/wiki/Matryoshka_doll). The 3-hour partition contains the nodes for the 12-hour partition as a subset. The 12-hour partition in turn contains the 24-hour partition, and so on.

The `partition-stats` utility does not give information about the number of cores represented by running or waiting jobs, nor the number of cores free in partly-assigned nodes in by-core partitions, nor about available memory associated with free cores in by-core partitions. 

Running `partition-stats` is somewhat costly to the scheduler. Please do not write a script which automatically calls `partition-stats` repeatedly. If you have a workflow which you believe would benefit from automatic parsing of the information from `partition-stats`, please contact [Technical support](../support/technical_support.md) and ask for guidance.

## Number of jobs

There may be a limit on the number of jobs you can have in the system at any one time.  

On [Narval](../clusters/narval.md), [Nibi](../clusters/nibi.md) and [Rorqual](../clusters/rorqual.md), normal accounts can have no more than 1000 jobs in a pending or running state at any time.  Each task of a [job array](job_arrays.md) counts as one job.  The limit is applied using Slurm's [MaxSubmit](https://slurm.schedmd.com/sacctmgr.html) parameter.

## Changes over time

See [Scheduling policy updates](scheduling_policy_updates.md) to see changes which might affect the behaviour of your job scripts, and when the changes were implemented.