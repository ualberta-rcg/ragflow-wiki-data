---
title: "Getting started"
slug: "getting_started"
lang: "base"

source_wiki_title: "Getting started"
source_hash: "39844e4656ae9617da01bc7b65311e7f"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:51:42.654369+00:00"

tags:
  []

keywords:
  - "Linux compatibility"
  - "general-purpose clusters"
  - "CCDB account"
  - "Access Systems"
  - "online and in-person training"
  - "non-interactive usage"
  - "resource requirements"
  - "technical support team"
  - "Alliance's regional partners"
  - "upcoming training events"
  - "job specifications"
  - "software license"
  - "login permissions"
  - "regional training calendars"
  - "AI research clusters"

questions:
  - "How do I request access to the various HPC systems (e.g., Narval, Trillium, Arbutus) through the CCDB portal?"
  - "Which cluster or resource should I select based on my software needs, licensing, and required memory, CPUs, GPUs, or storage?"
  - "Where can I find my username and the password policy for logging into all national systems via CCDB?"
  - "How frequently should I schedule or run this type of job?"
  - "What training opportunities (online and in‑person) are offered by the Alliance’s regional partners, and where can I find their calendars or materials?"
  - "How can I contact technical support to get help identifying my needs and being directed to the appropriate resources?"
  - "Which software do you intend to use, and does it require a commercial license?"
  - "Can the software be executed non‑interactively on a Linux operating system?"
  - "What are the estimated resource requirements (memory, CPU, accelerators, storage, network bandwidth) for a typical job?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## What do you want to do?
*   If you do not already have an account, see
    *   [Apply for a CCDB account](apply_for_a_ccdb_account.md)
    *   [Multifactor authentication](multifactor_authentication.md)
    *   [Frequently Asked Questions about the CCDB](frequently_asked_questions_about_the_ccdb.md)
*   If you are ready to log into a cluster, you probably want to know
    *   [what systems are available](#what-systems-are-available) and how to obtain login permissions;
    *   [what software is available](../programming/available_software.md);
    *   [how environment modules work](../programming/utiliser_des_modules.md);
    *   [how to submit jobs](../running-jobs/running_jobs.md);
    *   [how filesystems are organized](../storage-and-data/storage_and_file_management.md).
*   If you are new to HPC, you can
    *   read about how to connect to our HPC systems [with SSH](ssh.md) or [using your Web browser](../interactive/jupyterhub.md);
    *   [read an introduction to Linux systems](linux_introduction.md);
    *   [read about how to transfer files to and from our systems](transferring_data.md);
*   If you want to know which software and hardware are available for a specific discipline, a series of discipline guides is in preparation. At this time, you can consult the guides on
    *   [AI and Machine Learning](../software/ai-ml/ai_and_machine_learning.md)
    *   [Bioinformatics](../software/bioinformatics/bioinformatics.md)
    *   [Biomolecular simulation](../software/molecular-sim/biomolecular_simulation.md)
    *   [Computational chemistry](../software/chemistry/computational_chemistry.md)
    *   [Computational fluid dynamics](../programming/computational_fluid_dynamics.md) (CFD)
    *   Geographic information systems ([GIS](../software/gis.md))
    *   [Visualization](../software/visualization.md)
*   If you have hundreds of gigabytes of data to move across the network, [read about the Globus file transfer service](globus.md).
*   Python users can learn how to [install modules in a virtual environment](../software/python.md#creating-and-using-a-virtual-environment).
*   R users can learn how to [install packages](../software/r.md).
*   If you want to experiment with software that does not run well on our HPC clusters, [read about our cloud resources](../cloud/cloud.md).

For any other questions, you might try the *Search* box in the upper right corner of this page, the main page for [our technical documentation](../general/technical_documentation.md) or [contact us by email](../support/technical_support.md).

## Username and password
Your password to log into all national systems is [the same one you use to log into CCDB](https://ccdb.alliancecan.ca/). Your **username** will be displayed at the top of the CCDB page once you have logged in.

## What systems are available?

!!! tip "Requesting Access to Systems"
    You must request access separately to each of our systems. Visit the *Access Systems* page on [the CCDB portal](https://ccdb.alliancecan.ca/me/access_systems) to request access to systems suitable for your work.

*   [Arbutus](../cloud/cloud_resources.md) is a cloud site, which allows users to launch and customize virtual machines. See [Cloud](../cloud/cloud.md) for how to obtain access to Arbutus.
*   [Fir](../software/fir.md), Narval, [Nibi](../clusters/nibi.md), and Rorqual are **general-purpose clusters** (or supercomputers) composed of a variety of nodes including large memory nodes and nodes with accelerators such as GPUs.
*   [Trillium](../clusters/trillium.md) is a homogeneous cluster (or supercomputer) designed for **large parallel** jobs (>1000 cores).
*   [Killarney](../clusters/killarney.md), tamIA, and [Vulcan](../clusters/vulcan.md) are clusters in the Pan-Canadian Artificial Intelligence Computing Environment ([PAICE](https://www.alliancecan.ca/en/our-services/advanced-research-computing/pan-canadian-ai-compute-environment-paice)) and specialize in **AI research**.

In this documentation, we generally use the term "cluster" instead of "supercomputer" since it better reflects the architecture of our systems: A large number of individual computers, or "nodes", linked together as a unit, or "cluster".

## What system should I use?
This question is hard to answer because of the range of needs we serve and the wide variety of resources we have available. If the descriptions above are insufficient, contact our [technical support](../support/technical_support.md).

In order to identify the best resource to use, we may ask specific questions, such as:
*   What software do you want to use?
    *   Does the software require a commercial license?
    *   Can the software be used non-interactively? That is, can it be controlled from a file prepared prior to its execution rather than through a graphical interface?
    *   Can it run on the Linux operating system?
*   How much memory, time, computing power, accelerators, storage, network bandwidth and so forth—are required by a typical job? Rough estimates are fine.
*   How frequently will you need to run this type of job?

You may know the answer to these questions or not. If you do not, our technical support team is there to help you find the answers. They will then be able to direct you to the most appropriate resources for your needs.

## What training is available?

Most workshops are organized by the Alliance's regional partners; both online and in-person training opportunities exist on a wide variety of subjects and at different levels of sophistication. We invite you to consult the following regional training calendars and websites for more information,
*   WestDRI (Western Canada Research Computing covering both BC and the Prairies regions)
    *   [Training Materials website](https://training.westdri.ca): click on *Upcoming sessions* or browse the menu at the top for recorded webinars
    *   [UAlberta ARC Bootcamp](https://www.ualberta.ca/information-services-and-technology/research-computing/bootcamps.html): videos of previous sessions available
*   [SHARCNET](https://www.sharcnet.ca)
    *   [Training Events Calendar](https://www.sharcnet.ca/my/news/calendar)
    *   [YouTube Channel](http://youtube.sharcnet.ca/)
    *   [Online Workshops](https://training.sharcnet.ca/)
*   [SciNet](https://www.scinethpc.ca)
    *   [SciNet Education Site](https://education.scinet.utoronto.ca)
    *   [SciNet YouTube Channel](https://www.youtube.com/c/SciNetHPCattheUniversityofToronto)
*   [Calcul Québec](https://www.calculquebec.ca/en/)
    *   [Workshops](https://calculquebec.eventbrite.ca/)
    *   [Training information](https://www.calculquebec.ca/en/academic-research-services/training/)
*   [ACENET](https://www.ace-net.ca/)
    *   [Training information](https://www.ace-net.ca/training.html)
    *   [ACENET YouTube Channel](https://www.youtube.com/@ACENETDRI)
See the complete and merged list of [upcoming training events on Explora](https://explora.alliancecan.ca/events).