---
title: "Accessing the PAICE clusters"
slug: "accessing_the_paice_clusters"
lang: "base"

source_wiki_title: "Accessing the PAICE clusters"
source_hash: "94a4cdcfc1459cd20806f8eabb17ccfe"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:15:35.318570+00:00"

tags:
  []

keywords:
  - "FairShare shares"
  - "principal investigator (PI)"
  - "PAICE clusters"
  - "tier allocation"
  - "AI project (AIP)"

questions:
  - "What are the requirements for a user to run jobs or receive large storage allocations on any PAICE cluster?"
  - "How should a principal investigator create and tier an AI Project (AIP) depending on whether they are affiliated with an AI institute or not?"
  - "How are the four PAICE user tiers allocated fair‑share percentages, and what impact does this have on job scheduling and resource distribution?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

To run jobs or be granted large storage allocations (i.e. project and scratch) on any PAICE cluster ([Killarney](../clusters/killarney.md), [tamIA](../clusters/tamia.md), [Vulcan](../clusters/vulcan.md)) a user must belong to an AI project (AIP), and the AIP must have a tier assigned to it.

## For PIs

An AIP belongs to a principal investigator (PI). **If the PI is affiliated with one of the three AI institutes** ([AMII](https://www.amii.ca/), [MILA](https://mila.quebec/en), [Vector](https://vectorinstitute.ai/)), then their home institute should create the AIP and assign it a tier.

**If the PI is not affiliated with an AI institute** but is either researching AI or using AI in their research, then the PI should visit [CCDB -> Resources -> General Access to PAICE Systems](https://ccdb.alliancecan.ca/paice/general_access_to_paice_systems) and check the appropriate box. This will create an AIP and assign it a tier.

To sponsor researchers in their AIP, the PI must:
1. In the *Resource Allocation Projects* table on the [CCDB home page](https://ccdb.alliancecan.ca), click on the RAPI to get to the RAP management page.
2. At the top of the RAP management page, click on *Manage RAP memberships.*
3. In the *Add Members* section, enter the CCRI of the users you want to add.

## For users

Once your PI has added you to their AIP, you must [request access](https://ccdb.alliancecan.ca/me/access_services) to specific clusters.

!!! note
    PAICE clusters may impose further requirements for access, such as registering an SSH key pair at [CCDB -> My Account -> SSH Keys](https://ccdb.alliancecan.ca/ssh_authorized_keys).

# Job Submission

The PAICE sites do not participate in the Resource Allocation Competition (RAC) and instead derive cluster computational allocations by grouping Projects into one of four groups, which are then allocated resources on the three clusters.

## Identification and Grouping
There are 4 Tiers of users identified;

*   Canada CIFAR AI Chairs and Equivalents and their research teams
*   AI Institute Faculty Affiliates
*   Faculty members with a tenure track appointment at a Canadian university within an AI program
*   Faculty members with a tenure track appointment at a Canadian university applying AI to other domains

Users are assigned to an AI-specific slurm Account and POSIX group with the prefix of "aip-" versus the more familiar "rrg-" or "rpp-" used on the non-PAICE sites. Users must utilize this naming structure in their job submissions and [storage allocations](../storage-and-data/storage_and_file_management.md) while using the PAICE clusters.

## Scheduling Calculations
Each of the above Tiers are assigned a FairShare value that is proportional to the overall cluster's Shares as per the following chart;

### PAICE Tiering Allocations
| Tier | % total shares |
| :--- | :-----------: |
| **CIFAR AI Chairs** | 45% |
| **AI Institute Faculty Affiliates** | 40% |
| **Faculty members, within an AI program** | 10% |
| **Faculty members, applying AI to other domains** | 5% |

A Tier's allocation percentage will be further equally divided among the Projects assigned to the Tier and are expressed as the FairShare value in the scheduler's Project/Account.

Aside from this method of assigning Shares to an Account, the same methodology of scheduler job priority management that is outlined in [Allocations and compute scheduling](../running-jobs/allocations_and_compute_scheduling.md) is in effect on the PAICE clusters.