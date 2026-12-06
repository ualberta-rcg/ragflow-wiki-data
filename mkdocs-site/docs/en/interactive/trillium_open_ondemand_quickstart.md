---
title: "Trillium Open OnDemand Quickstart/en"
slug: "trillium_open_ondemand_quickstart"
lang: "en"

source_wiki_title: "Trillium Open OnDemand Quickstart/en"
source_hash: "4e7c31e67fe7f6697cbeb578a7f38d78"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:35:22.357393+00:00"

tags:
  []

keywords:
  - "Slurm job templates"
  - "LibreChat sandbox"
  - "Open Composer"
  - "Supported applications"
  - "license"
  - "support ticket"
  - "remote desktop environment"
  - "Trillium"
  - "starting an application"
  - "Python virtual environment"
  - "My Interactive Sessions"
  - "template scripts"
  - "venv2jup kernel"
  - "h100_1.10 MIG profile"
  - "standard output and error messages"
  - "Software Modules"
  - "Job monitoring"
  - "Octave's GUI"
  - "Slurm scheduler"
  - "file browser"
  - "Undetermined session error"
  - "virtualenv activation"
  - "Interactive Apps"
  - "Terminal access"
  - "History tab"
  - "products"
  - "Length of job in hours"
  - "output.log"
  - "Open OnDemand"
  - "JupyterLab"
  - "GPU resources"
  - "Trillium Desktop GUI"
  - "NVIDIA H100 80GB GPUs"
  - "job's session card"
  - "Launch button"
  - "AMD EPYC 9654 CPU"
  - "job submission"
  - "specific restrictions"
  - "job script editor"
  - "limits"
  - "Trillium Shell Access"
  - "requested"
  - "myenv"
  - "JupyterHub limits"
  - "numpy"
  - "active session"
  - "Submit Support Ticket"
  - "1TB RAM"
  - "CascadeLake cores"
  - "Octave GUI"
  - "Trillium Desktop"
  - "job submission page"
  - "Trillium Slurm scheduler"
  - "Number of cores"
  - "VS Code extensions directory"
  - "interactive applications"

questions:
  - "How do you access and log into the Open OnDemand portal, and what two‑factor authentication methods are supported?"
  - "What capabilities does the Open OnDemand file browser provide, and how should you handle uploading files larger than the 10 GB limit?"
  - "How can you launch interactive applications (such as JupyterLab) through Open OnDemand, and which GPU resources are currently available for these jobs?"
  - "What job parameters can be configured on the job submission page?"
  - "Which GPU resource profile is currently available, and what are its memory and compute specifications?"
  - "Where can users find a tutorial for requesting a GPU?"
  - "How can you submit an interactive job, monitor its status, and cancel it using the OnDemand interface?"
  - "What are the two options for configuring JupyterLab, and how do you set up a custom Python virtual environment for use as a kernel?"
  - "Which applications are currently available for interactive sessions, and how can you request the installation of a new application?"
  - "How can you convert an activated Python virtual environment into a JupyterLab kernel?"
  - "What commands must be run to enable the installation of custom VS Code extensions on pre‑November 2026 code‑server installations?"
  - "What functionalities does LibreChat provide, and what actions are explicitly prohibited for the assistant?"
  - "How do you create a custom Python virtual environment named `myenv` from the JupyterLab terminal or Trillium Shell Access?"
  - "Which command should you run to install the `numpy` package into the newly created virtual environment?"
  - "After creating `myenv`, what steps are required to activate and use this virtual environment for your projects?"
  - "How do you navigate to and launch the Trillium Desktop application from the platform?"
  - "What resource options (cores, memory, job length) can you configure before submitting a Trillium Desktop session?"
  - "Which software’s graphical user interface is used as an example to run inside the Trillium Desktop environment?"
  - "How can you launch Octave’s GUI in a Trillium Desktop session, and which modules need to be loaded first?"
  - "What are the steps to submit a batch job with Open Composer, and which job parameters can you configure on the submission page?"
  - "How do you adjust the Image Quality and Image Compression settings for a remote desktop session, and why might you want to lower them?"
  - "What modifications are typically needed for the template scripts provided in Open Composer before they can be used for a specific job?"
  - "How must a job script conform to the limits set by the Trillium Slurm scheduler?"
  - "Where can users find detailed documentation on writing job scripts for the Trillium system?"
  - "How do you view, filter, and obtain detailed information about your submitted jobs in the Open Composer History tab?"
  - "What types of applications does Open Composer support for creating Slurm jobs?"
  - "How can you access a web‑based terminal, load software modules, and retrieve error logs for interactive sessions in Open Composer?"
  - "How do you locate and open the output.log file for your active session?"
  - "What type of information is contained in output.log, and how can it help you troubleshoot job issues?"
  - "What steps should you follow to submit a support ticket, and which files or details should you attach?"
  - "What causes the “Your session has entered a bad state” undetermined session error in Open OnDemand, and during which system events does it most commonly appear?"
  - "What are the step‑by‑step actions recommended to resolve this error, and what should a user do if the issue remains after following them?"
  - "In what key ways does Open OnDemand differ from the former JupyterHub regarding authentication, supported applications, resource limits, and system‑level alerts?"
  - "What are the different CPU and memory configurations available for the listed instances, and how do they differ in terms of core count and RAM?"
  - "How many NVIDIA H100 80GB GPUs are provided in the configuration that includes a 96‑core AMD EPYC 9654 CPU, and what is the total RAM for that setup?"
  - "What limitations were placed on JupyterHub usage, and how strictly were those limits enforced?"
  - "What needs to be requested before starting an application?"
  - "Who is allowed to request these limits?"
  - "What licensing requirement must be met for users of these products?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

This page is specifically for the Open OnDemand service attached to Trillium. General information on the Open OnDemand instances in the clusters of the Alliance can be found on [Open OnDemand](open_ondemand.md).
 
## Porting existing virtual environments to Open OnDemand

**IMPORTANT: Because of the change of operating system and software stack, your existing virtual environment kernels for Python may not work right away in the OnDemand site. You should be able to activate your Python environments in a Trillium terminal (see [Terminal access](#terminal-access)) below, with all required Trillium modules loaded, and then issue the command `venv2jup` to get them working correctly. Please see [JupyterLab Configuration](#jupyterlab-configuration) for full instructions.**

## Introduction

This guide will watch you through the basic steps to get started with the SciNet Open OnDemand portal.
Open OnDemand (OOD) is a web-based platform that provides access to a wide range of scientific applications and computing resources, such as JupyterLab, R Studio, and Visual Studio Code. It allows you to interact with Trillium through a web browser instead of via a terminal, without the need to install any software on your local machine. You will be able to perform file management, submit/monitor jobs and run applications interactively. More information on this project can be found at [https://openondemand.org](https://openondemand.org).

## Logging into the Open OnDemand portal

To access the Open OnDemand portal, open a web browser and navigate to the following page: https://ondemand.scinet.utoronto.ca. You will be prompted to enter your Alliance username and password, followed by a second factor authentication via Duo or Yubikey. Once you have logged in, you will be taken to the Open OnDemand dashboard. From here you can access the various tools and applications available on the platform.

* [Dashboard Video Tutorial](https://youtu.be/XRozBBKwA8c?si=fmks5--qaAfm6Zat&t=1316)

## File management

The Open OnDemand platform provides a file browser that allows you to manage your files and directories on the filesystem. To access the file browser, click on the **Files** tab and select which directory you want to manage from the drop-down (`HOME`, `SCRATCH` or `PROJECT`). You will be taken to the file browser interface, where you can:

* Navigate through your directories
* Upload/download files
* Create new files/directories
* Delete files/directories
* Edit existing files

Storage quotas can also be displayed by clicking on the **Storage Quotas** link in the **Files** tab.

### Uploading files

The current file size upload limit is 10GB, if you need to upload a file larger than this or are facing upload issues due to a bad internet connection for example please try using [Globus](https://docs.scinet.utoronto.ca/index.php/Globus). There is a Globus button in the file browser at the top right, which will take you to the Globus web interface where you can log in with your Alliance username and password. The path navigated to in the Open OnDemand file browser will be the same path opened in Globus.

* [File Browser Video Tutorial](https://youtu.be/XRozBBKwA8c?si=e6Z2PvHRsCVmTKAQ&t=1510)

## Interactive applications

Open OnDemand also features interactive applications that can be run directly from your web browser. To access the applications, navigate to the **Interactive Apps** tab and select the application you want to run from the drop-down. This will then bring you to the job submission page where you can choose job parameters such as:

* Length of job in hours
* Number of cores
* Amount of memory to allocate (GB)
* GPU resources (**Note**: only the **h100_1.10** [MIG](../programming/multi-instance_gpu.md) profile is currently available, which provides 10GB of memory and 1/8 of the compute power of a full NVIDIA H100 GPU. [Requesting a GPU Video Tutorial](https://youtu.be/XRozBBKwA8c?si=64jipPoV-5ZzQpky&t=3025))
* Notify me by email when the job starts

When you have chosen your job parameters click on the **Launch** button to submit your job to the queue. You will be taken to the **My Interactive Sessions** page where you can see the status of your job, i.e. queued, running or completed. Once the job has been assigned a node and is running, you can click on the **Connect to ...** button to launch the application. The application will open in a new tab in your browser, and you can interact with it as if it was running locally.

If you would like terminal access to the node where the application is running, to monitor the performance for example you can click on the button beside **Host** starting with `>_`. This will open a terminal window in your browser where you can run commands on the node directly.

If for whatever reason you would like to kill the job, you can do so by clicking on the red **Cancel** button in the job panel in the **My Interactive Sessions** page.

* [Interactive Apps Video Tutorial](https://youtu.be/XRozBBKwA8c?si=9Fapd_d6jiNT6QqA&t=2118)

### Installed applications

We currently support the following applications:

* [JupyterLab/Notebook](https://jupyter.org)
* [Rstudio](https://posit.co/products/open-source/rstudio/?sid=1)
* [VSCode](https://code.visualstudio.com)
* Trillium Desktop
* [ParaView](https://www.paraview.org)
* [Forge DDT/MAP](https://www.linaroforge.com)
* [MATLAB](https://www.mathworks.com/products/matlab.html)
* [Ovito](https://www.ovito.org)
* [SAS](https://www.sas.com/en_ca/home.html)<sup>4</sup>
* [Stata](https://www.stata.com)<sup>4</sup>
* [Open Composer](https://github.com/RIKEN-RCCS/OpenComposer)
* [LibreChat](https://www.librechat.ai)

If you would like an application installed please email us at [support@scinet.utoronto.ca](mailto:support@scinet.utoronto.ca).

* [Jupyter Lab Video Tutorial](https://youtu.be/XRozBBKwA8c?si=Xxvu96XYVMNHocq8&t=2469)
* [Trillium Desktop Video Tutorial](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)

### JupyterLab Configuration

There are two ways to run JupyterLab:

**Option 1**: Working with the default Python 3 (ipykernel)

The default kernel comes with the following Python packages pre-installed: numpy, redis, jwcrypto, jupyterlmod, matplotlib, h5py, cython, pandas, ipympl, jupyterlab_favorites and jupyter-resource-usage. You can start a JupyterLab session with the default kernel and use these packages without any additional configuration. If you need to use other packages that are not listed above, you can load the required modules prior to starting your kernel by using the Software Modules tab located at the far left of the interface. If your kernel is already running you will need to shut it down and start it again for the changes to take effect by clicking Kernel > Shut Down Kernel in the top menu.

If you want to use a Python package that is not installed by default or included as a software module, you can create a Python virtual environment with the required packages installed and run it as a JupyterLab kernel (see **Option 2** below).

**Option 2**: Working with a [custom Python virtual environment](../software/python.md#creating_and_using_a_virtual_environment).

From a terminal (started either in JupyterLab or by clicking **Cluster** -> **Trillium Shell Access** from the OnDemand navigation bar) you can create your own Python virtual environment and install the packages you need. For example, to create a virtual environment called `myenv` and install the `numpy` package, you can run the following commands:

```bash
module load python/3.14.2
virtualenv --no-download ~/.virtualenvs/myenv
source ~/.virtualenvs/myenv/bin/activate
```
```bash
pip install numpy
```

To turn this into a JupyterLab kernel, run the `venv2jup` command from within the activated virtual environment:

```bash
venv2jup
```

When you start a JupyterLab session, you should now see your virtual environment, `myenv`, as a kernel option.

### VS Code Extensions

VS Code comes with ~40 default extensions.  Installing additional extensions is supported as well.  

For earlier versions of the code-server from before November 2026, if you wanted to install your own extensions, you needed to follow these steps:

* From a terminal, create symbolic links to the centrally installed code-server extensions in your `HOME` directory:
```bash
module load code-server
export CODESERVER_EXTENSIONS_DIR=$HOME/.local/share/code-server/extensions
mkdir -p $CODESERVER_EXTENSIONS_DIR
cp $MODULE_CODESERVER_EXTENSIONS_DIR/extensions.json $CODESERVER_EXTENSIONS_DIR
for f in $MODULE_CODESERVER_EXTENSIONS_DIR/*-*; do ln -s $f $CODESERVER_EXTENSIONS_DIR; done
```
* Add the following command to your `~/.bashrc` file: `export CODESERVER_EXTENSIONS_DIR=$HOME/.local/share/code-server/extensions` 
* Start a new VS Code interactive session and you will be able to install your own extensions.

### LibreChat (Coming Soon...)

LibreChat is a browser-based AI assistant that uses SciNet's AI inference service. The official LibreChat documentation can be found [here](https://www.librechat.ai/docs).

Each session has a private sandbox at `/scratch/<username>/librechat-workspace`, also shown on the session card. Put any files you want the assistant to read or change in that directory; your files outside it are not exposed to the assistant.

Two tools are enabled by default and can be turned off (or on) from the **+** menu in the chat box:
* **Sandbox files** — read and write files in the sandbox.
* **Run commands** — run commands in the sandbox. The compilers (`gcc`, `g++`), `make`, `git` and common utilities are available; shell and interpreter names (Python, bash) are rejected. Use the compilers to build and run code.

**LibreChat can:**
* Chat with SciNet AI in your browser. Inference runs on SciNet's AI service, so the session needs no GPU or local model.
* Read and write files in the session sandbox.
* Build and run code in the sandbox: e.g. `gcc`, `g++`, `make`, `git` and common command-line tools are available.
* Read the software stack under `/cvmfs/`.

**LibreChat cannot:**
* Run Python, shells or other interpreters through the command tool; those names are rejected by design.
* See or change your other files outside the sandbox, including the rest of scratch, home and project space.
* Submit or manage Slurm jobs. It can suggest commands for you to run, but it cannot call `sbatch`, `srun` or `squeue`.
* Search the web with a built-in tool: there is no web search or browsing integration at this time.

#### Permissions

The assistant acts with your permissions. Its tools are scoped to your account, it cannot do anything you cannot do yourself.

Prompts, and any sandbox files the assistant reads, are sent to SciNet's AI service. Do not put sensitive data in the chat or in the sandbox.

## Running an application GUI

If you would like to run software that has a graphical user interface (GUI) and is not yet installed as an interactive application, such as Octave, you can do so using the **Trillium Desktop** application. This app provides a remote desktop environment that you can access through your web browser. In the following example, we will run Octave's GUI:

1. Navigate to the **Interactive Apps** tab and select **Trillium Desktop** from the drop-down.
2. You will be taken to the job submission page. Choose how many cores and amount of memory you would like to allocate for your session in addition to your job length in hours. Then click on the **Launch** button to submit your job to the queue.
3. This will take you to the **My Interactive Sessions** page. Once your job is running, you have the option to improve the **Image Quality** and **Image Compression** of the desktop session. Depending on the speed of your internet connection, you may want to set these lower to improve performance and responsiveness of the desktop. Click on the **Connect to Trillium Desktop** button to launch the remote desktop environment in a new tab.
4. Once the desktop environment has loaded, open a terminal window using the desktop shortcut and load the required modules for Octave:
   ```bash
   $ module load StdEnv/2023 gcc/12.3 openmpi/4.1.5 octave/7.2.0
   ```
5. Now launch Octave's GUI by typing `octave --gui` in the terminal window.

You should now see Octave's GUI appear in the remote desktop environment. You can use this method to run other GUI applications as well, just make sure to load the appropriate modules before launching the application. Applications may have different ways to launch their GUI, so please refer to the application's documentation for more information. You can see the list of binaries installed for a given application by looking at its environment variable, e.g. run `ls $EBROOTOCTAVE/bin` to see the list of Octave binaries.

* [Octave GUI Video Tutorial](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)

## Job submission

Open OnDemand also provides a job submission interface that allows you to submit batch jobs to Trillium. This can be useful when you need more resources than the interactive jobs provide, i.e. exclusive access to 192 cores and 755GB of memory on a Trillium compute node.

The [Open Composer](https://github.com/RIKEN-RCCS/OpenComposer) app provides a suite of Slurm job template scripts that can be submitted directly to the Trillium scheduler. It also provides an interface to monitor your submitted jobs, via the **History** tab. You can access Open Composer by navigating to the **Jobs** drop-down menu and selecting **Open Composer** or by clicking on one of the Slurm job templates e.g. **MPI Slurm Job**, **OpenMP Slurm Job** and **Hybrid MPI/OpenMP Slurm Job**.

Once you have selected a job template, you will be taken to the job submission page. This is split between the job parameters on the left and the job script itself on the right. The job parameters let you control how many resources your job will use, such as the number of nodes, number of tasks per node, wall clock time and output file name. The job script section displays the script that will be submitted to the scheduler. Any changes made to the job parameters will be reflected in the job script automatically. You may also edit the job script directly if you wish.

The extra fields at the top of the page allow you to change how your job is submitted:

* **Script Location**: specifies the directory where the job script will be saved and where your job will be run from.
* **Script Name**: specifies the name of the job script file.
* **Job Name**: specifies the name of the job that will appear in the job queue.
* **Cluster**: allows you to change which cluster to submit your job to, e.g. Trillium (default) or Trillium-GPU. Selecting Trillium-GPU will provide an additional job parameter to request GPU resources.

Once you are happy with your job script, click on the **Submit** button to submit the job to the scheduler and save your script to the **Script Location**. If your job was submitted successfully, you will see a confirmation message at the top of the page with your job ID.

Note: The template scripts provided in Open Composer are basic examples to get you started. You will need to modify the job script further to suit your specific needs, such as loading your required modules and specifying input/output files. The job script still needs to conform to the limits set by the Trillium Slurm scheduler. Please refer to the Trillium [documentation](https://docs.alliancecan.ca/wiki/Trillium_Quickstart#Trillium_specific_restrictions) for more information on how to write job scripts.

For more detailed instructions on Open Composer please see the [user manual](https://riken-rccs.github.io/OpenComposer/docs/manual.html).

* [Open Composer Video Tutorial](https://youtu.be/XRozBBKwA8c?si=r5vcEw-lgM7xSJ6_&t=4263)

### Monitoring jobs in Open Composer

To monitor your submitted jobs in Open Composer, navigate to the **History** tab. This will display a list of all your submitted jobs, along with their status: Queued, Running, Completed, Failed. You can filter the jobs by using the **Filter** text box at the top right or by using the checkboxes below. Clicking on different column fields will give different information about the job:

* **Job ID**: opens the job in [my.SciNet](https://my.scinet.utoronto.ca/), which displays performance statistics and more detailed Slurm information about the job. Note: my.SciNet may show *Not found or not permitted* if the job hasn't started yet or was cancelled.
* **Application**: opens the job script editor of the template you used.
* **Script Location**: opens an OOD file browser window at the location of the job script. Clicking on the small terminal icon will open a terminal in the job script location.
* **Script Name**: displays the job script that was submitted to the scheduler.

To resubmit or modify a previously run job click on the job script under the **Script Name** column and click **Load Parameters**. This will take you back to the job submission page where further modifications can be made to the job.

### Supported applications

Open Composer currently supports the following applications for Slurm jobs:

* [MPI](../software/mpi.md)
* [OpenMP](../programming/openmp.md)
* Hybrid MPI/OpenMP
* [Python](../software/python.md)
* [R](../software/r.md)
* [VASP](../software/vasp.md)

## Job monitoring

To get an overview of all your jobs in the queue you can use the job monitoring interface. Navigate to the **Jobs** tab and select **Active Jobs**. You can filter the jobs by using the **Filter** text box at the top right. Columns can also be sorted by clicking on the column headers, for example you can sort by job status (running, completed, failed, etc.). Clicking on `>` to the left of a job will show you more details about the job, such as the start/end time, node list and account charged, etc. You might also want to show all jobs in the queue, you can do this by clicking on the drop-down menu at the top right and selecting **All Jobs**. A more detailed view of your jobs can still be found using the [myscinet portal](https://my.scinet.utoronto.ca).

* [Active Jobs Video Tutorial](https://youtu.be/XRozBBKwA8c?si=rf_JMYBFz9ytpkR_&t=1818)

## Terminal access

Sometimes you might prefer to use a terminal to interact with Trillium, Open OnDemand provides a web-based terminal that you can use to access the command-line interface. To access the terminal, navigate to the **Clusters** tab and select **Trillium Shell Access**. This will open a new tab in your browser with a terminal window where you can run commands as you would in a regular terminal session.

* [Terminal Access Video Tutorial](https://youtu.be/XRozBBKwA8c?si=REh17mvUn8q50iys&t=1904)

## Software modules

Trillium has a wide variety of software that can be accessed via modules. They can be loaded in your interactive sessions, terminal or job scripts in Open Composer. You can view the available modules and their versions using the **Module Browser** app, which can be accessed from the **Clusters** tab in the navigation bar. The module browser also provides a command that you can run in the terminal to load a particular module, which can be useful when writing job scripts for example.

## Debugging errors

If you encounter any errors while using an interactive Open OnDemand job, you can check the logs for more information. To access the logs, navigate to the **My Interactive Sessions** tab and find your active session. Click on the `output.log` link to open a separate tab which displays the output of your job. This file contains the standard output and error messages generated by the job, which can help you identify any issues that may have occurred during the session. If you require further assistance, click on the support ticket button shown in your job's session card. Please include the `output.log` file and any other relevant information to help us assist you more effectively.

## Troubleshooting

### Undetermined session error message *Your session has entered a bad state.*

This happens when the underlying compute process has lost track of the Open OnDemand session. It most commonly occurs during system maintenance when compute nodes and the Slurm scheduler are rebooted.

**Solution**

This procedure may not work if the Slurm scheduler is down.

1. Click on the *Cancel* button.
2. Check the session's *output.log* file for any error messages or maintenance-related notifications.
3. Resubmit your session.

If the issue persists, please click on the *Submit Support Ticket* button and attach your *output.log* file so we can investigate further.

## Video tutorials

* [Dashboard](https://youtu.be/XRozBBKwA8c?si=fmks5--qaAfm6Zat&t=1316)
* [File Browser](https://youtu.be/XRozBBKwA8c?si=e6Z2PvHRsCVmTKAQ&t=1510)
* [Interactive Apps](https://youtu.be/XRozBBKwA8c?si=9Fapd_d6jiNT6QqA&t=2118)
* [Jupyter Lab](https://youtu.be/XRozBBKwA8c?si=Xxvu96XYVMNHocq8&t=2469)
* [Trillium Desktop](https://youtu.be/XRozBBKwA8c?si=qvh56f5fvJpp5jrg&t=3117)
* [Job Submission with Open Composer](https://youtu.be/XRozBBKwA8c?si=r5vcEw-lgM7xSJ6_&t=4263)
* [Terminal Access](https://youtu.be/XRozBBKwA8c?si=REh17mvUn8q50iys&t=1904)
* [Job Monitoring](https://youtu.be/XRozBBKwA8c?si=rf_JMYBFz9ytpkR_&t=1818)

## Differences compared to the JupyterHub

| Feature | JupyterHub (decommissioned) | Open OnDemand |
| :--- | :--- | :--- |
| *authentication* | password | password + MFA |
| *first installed* | 2017 | 2025 |
| *last update* | 2021 | 2025 |
| *supports* | Jupyter Notebook, JupyterLab (R, Python, Julia) | Jupyter Notebook, JupyterLab (R, Python), Rstudio, VSCode, Desktop, SAS<sup>4</sup>, Stata<sup>4</sup>, ParaView, Forge DDT/MAP, MATLAB |
| *start and continue later* | Yes | Yes<sup>1</sup> |
| *command terminal* | No | Yes |
| *file management* | Yes (limited) | Yes |
| *monitor jobs* | No | Yes |
| *submit jobs* | No | Yes |
| *core limit* | 8 cores<sup>2</sup> | 20 cores (8 for high memory)<sup>3</sup> |
| *memory limit* | 48 GB<sup>2</sup> | 85 GB (500 GB for high memory)<sup>3</sup> |
| *time limits* | 3 days<sup>2</sup> | 3 days<sup>3</sup> |
| *operating system* | CentOS 7 | RockyLinux 9 |
| *software stack* | NiaEnv, CCEnv | CCEnv |
| *system issue alerts* | No | Yes |
| *user quota alerts* | No | Yes |
| *error logs* | No | Yes |
| *hardware* | 1 x CPU with 40 Intel "CascadeLake" cores at 2.5 GHz, 1TB RAM | 62 x CPU with 40 Intel "CascadeLake" cores at 2.5 GHz, 180GB RAM (default)<br>3 x CPU with 40 Intel "CascadeLake" cores at 2.5 GHz, 1TB RAM (high memory)<br>4 x NVIDIA H100 80GB GPUs, with 96-core AMD EPYC 9654 CPU at 2.4 GHz, 810GB RAM |

<sup>1</sup> Within the requested limits.

<sup>2</sup> Limits on JupyterHub were not implemented very strictly, so you could temporarily exceed these.

<sup>3</sup> Limits need to be requested before starting an application.

<sup>4</sup> Only for users with a license for these products.