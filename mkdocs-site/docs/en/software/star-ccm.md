---
title: "Star-CCM+/en"
slug: "star-ccm"
lang: "en"

source_wiki_title: "Star-CCM+/en"
source_hash: "365ae3d46f7b8c5b453f4dcd78969d73"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T04:01:46.556813+00:00"

tags:
  - software

keywords:
  - "run'"
  - "module load"
  - "cluster batch job submission"
  - "FLEXIBLAS"
  - "OnDemand"
  - "STAR-CCM+"
  - "Power-on-Demand (PoD) license"
  - "JupyterLab"
  - "firewall port settings"
  - "FIR"
  - "SLURM"
  - "Serial"
  - "license server configuration"
  - "JupyterHub"
  - "ssh tunnel"
  - "SLURM_TMPDIR"
  - "VncViewer"
  - "Slurm scripts"
  - "NCORE"
  - "Parallel on Local Host"
  - "starccm-mixed/21.02.008"
  - "BATCH_CMD='myMacro.java"
  - "LM_PROJECT"
  - "#SBATCH --time"
  - "#SBATCH --ntasks-per-node=1"
  - "license server"
  - "module load StdEnv/2023"
  - "-mpi openmpi40"
  - "STAR_MPI"
  - "#SBATCH --cpus-per-task"
  - "machinefile"
  - "CDLMD_LICENSE_FILE"
  - "SIM_FILE='mySample.sim'"
  - "starccm+"
  - "starccm/21.04.009"
  - "STAR-CCM+ license"
  - "rm -ri ~/.starccm*"
  - "#SBATCH --account"
  - "LM_PROJECT='22digit-PoD-License-Key'"

questions:
  - "What are the two licensing options available for researchers to use STAR‑CCM+ on the Alliance clusters, and how do they differ?"
  - "How should a user configure the `starccm.lic` file and related environment variables for both a local institutional license server and a Power‑on‑Demand (PoD) license?"
  - "What steps must be taken before submitting a batch job on a cluster, including firewall changes and cleanup of temporary STAR‑CCM+ files?"
  - "What is the purpose of periodically executing `rm -ri ~/.starccm*` and answering “yes” to the prompts?"
  - "Which SBATCH directives are included in the `starccm_job-nibi-nogpu.sh` script, and what resources do they request?"
  - "How many CPU cores per task and how much memory per node are allocated in this Slurm job configuration?"
  - "What is the purpose of the SLURM directives and module loads at the beginning of the script?"
  - "How does the script determine which MPI implementation and library settings to use based on the detected CPU vendor?"
  - "How does the script handle licensing for STAR‑CCM+, distinguishing between a Siemens PoD license key and an institutional license server?"
  - "What is the purpose of the `module load` commands at the beginning of the script?"
  - "How should the `SIM_FILE` and `LM_PROJECT` variables be configured for a specific simulation run?"
  - "When and how should the `BATCH_CMD` line be uncommented to execute Java macros, mesh, or run steps?"
  - "How does the script calculate and assign the total number of cores (NCORE) for the STAR‑CCM+ run?"
  - "What are the differences in how the script configures the license server when using a Siemens PoD key versus an institutional license?"
  - "How does the script choose and set the appropriate MPI implementation based on the detected CPU vendor?"
  - "How does the script retry launching STAR‑CCM+ when a license failure occurs, and what conditions stop the loop?"
  - "What are the required steps and environment variables to start STAR‑CCM+ in graphical mode via Open OnDemand?"
  - "Which module load commands should be used to access specific STAR‑CCM+ versions (mixed or R8) on the available StdEnv environments, and how do they differ for serial versus parallel execution?"
  - "What is the purpose of the SSH command that forwards ports to `$LICSERVER`?"
  - "How is the variable `NCORE` calculated from the SLURM environment variables?"
  - "What does the condition `if [ \"${EBVERSIONSTARCCM:0:2}\" -lt 20 ]; then` check for?"
  - "How can you launch STAR‑CCM+ in serial mode versus parallel on a local host?"
  - "What is the exact command shown for running STAR‑CCM+ with two processes?"
  - "Which URLs should be used to start a JupyterHub desktop session for FIR, NARVAL, and RORQUAL?"
  - "How do you load a StarCCM+ module and open the StarCCM+ (VNC) desktop using the Software Modules gear icon?"
  - "What steps must be taken to configure StarCCM+ to run in parallel on the local host, including the required command-line options?"
  - "How can you start StarCCM+ through a VNCViewer client on a login or compute node, and which module versions and environment modules are needed for different StarCCM+ releases?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

[STAR-CCM+](https://mdx.plm.automation.siemens.com/star-ccm-plus) is a multidisciplinary engineering simulation suite to model acoustics, fluid dynamics, heat transfer, rheology, multiphase flows, particle flows, solid mechanics, reacting flows, electrochemistry, and electromagnetics. It is developed by Siemens.

## License Limitations
The Alliance is authorized to host STAR-CCM+ binaries on its clusters. Researchers will need to purchase a license from [Siemens](https://www.plm.automation.siemens.com/global/en/buy/) in order to use the software. There are two [options](https://community.sw.siemens.com/s/article/How-faculty-members-in-academic-institutions-can-get-access-to-Simcenter-STAR-CCM). Most research groups will purchase a [Power-on-Demand (PoD) license](https://community.sw.siemens.com/s/question/0D54O00006FKu39SAD/licensing-how-power-on-demand-pod-licensing-for-starccm-works) which simply connects to a remotely hosted license server and requires only a license key to use. The second option is more complex and requires setting up and then managing a locally hosted institutional license server along with the purchase of a Simcenter STAR-CCM+ academic pack. For this to work, the local firewall of your STAR-CCM+ license server will need to be reconfigured. You will need to ask the administrator of your license server at your institution to open its flex and static vendor ports so they are BOTH reachable from the Network Address Translation (NAT) nodes for each of the Alliance clusters that you will be using. To get a list of NAT nodes for your administrator, [submit a ticket](../support/technical_support.md) including:
1.  the names of ALL of the Alliance clusters you will be using
2.  the hostname (FQDN) or public IP address of your STAR-CCM+ license server along with its flex and static vendor port numbers.

## Configuring your Account
To configure your account to use a license server with the Star-CCM+ module, create a license file `$HOME/.licenses/starccm.lic` with the following layout:

```` text title="starccm.lic"
SERVER <server> ANY <flexport>
USE_SERVER
````

where `<server>` and `<flexport>` should be changed to specify the hostname (or IP address) and the static vendor port of the license server respectively.

!!! note

    Manually setting `CDLMD_LICENSE_FILE` equal to `<port>@<server>` in your Slurm script is not required, as this variable is automatically set whenever a Star-CCM+ module is loaded.

### PoD License File
To run jobs, researchers with a Power-on-Demand (PoD) license must manually set the `LM_PROJECT` environment variable to your *22digit-PoD-License-Key* as shown in the sample Slurm scripts below. The following `~/.licenses/starccm.lic` file must also be configured on each cluster where jobs are to be run:

```` text title="starccm.lic"
SERVER flex.cd-adapco.com ANY 1999
USE_SERVER
````

## Cluster Batch Job Submission
Before submitting jobs on a cluster, you must set up a `~/.licenses/starccm.lic` file on each cluster where you will run jobs. If you have a PoD license, then the required firewall changes have already been done on all of the Alliance clusters. If, however, you will be using a local institutional license server, then you will need to [submit a problem ticket](../support/technical_support.md) to request the one-time network firewall changes be made between the cluster(s) and your local license server. If you have problems getting the licensing to work, then try removing or renaming file `~/.flexlmrc` since previous search paths and/or license server settings may be stored in it.

!!! warning "Temporary Files"

    Temporary output files from Star-CCM+ job runs may accumulate in hidden directories named `~/.star-version_number`, consuming valuable quota space. These can be removed by periodically running `rm -ri ~/.starccm*` and replying "yes" when prompted.

## Slurm Scripts

<div class="tabbed-set" data-tabs="1">
<div class="tabbed-block" data-title="Nibi">
````bash linenums="1" title="starccm_job-nibi-nogpu.sh"
#!/bin/bash

#SBATCH --account=def-group   # Specify some account
#SBATCH --time=00-01:00       # Time limit: dd-hh:mm
#SBATCH --nodes=1             # Specify 1 or more nodes
#SBATCH --cpus-per-task=16    # Specify cores per node (192 max)
#SBATCH --mem=64G             # Specify memory per node (0 max)
#SBATCH --ntasks-per-node=1   # Do not change this value
#SBATCH --constraint=granite  # Use intel cpu only base nodes
#SBATCH --switches=1          # Use 1 network switch (optional)

module load StdEnv/2023

#module load starccm/21.04.009-R8
module load starccm-mixed/21.04.009
module list

SIM_FILE='mySample.sim'        # Specify your input sim filename
#BATCH_CMD='myMacro.java,run'  # Uncomment to specify java macros, mesh, run, step

# Comment the next line when using a local institutional license server
LM_PROJECT='22digit-PoD-License-Key'  # Specify your Siemens PoD Key here

# ------- no changes required below this line --------

# Redirect from ~/.star-VERSION# to $SLURM_TMPDIR
export STARCCM_TMP="$SLURM_TMPDIR"

slurm_hl2hl.py --format STAR-CCM+ > "$SLURM_TMPDIR"/machinefile
NCORE=$((SLURM_NNODES * SLURM_CPUS_PER_TASK * SLURM_NTASKS_PER_NODE))

echo "Checking $CDLMD_LICENSE_FILE ..."
server=$(head -n1 "$CDLMD_LICENSE_FILE" | awk '{print $2}')
port=$(cat "$CDLMD_LICENSE_FILE" | grep -Eo '[0-9]+$')
nmap "$server" -Pn -p "$port" | grep -v '^$'; echo

CPU_VENDOR=$(lscpu | awk '/Vendor ID/{print $3}')
echo "CPU_VENDOR= $CPU_VENDOR"
if [ "$CPU_VENDOR" == GenuineIntel ]; then
  if [ "${EBVERSIONSTARCCM:0:2}" -lt 20 ]; then
    STAR_UCX="-xsystemucx"
    export FLEXIBLAS=StarMKL
  else
    STAR_FLEXIBLAS="-flexiblaslib MKL"
  fi
  STAR_MPI="-mpi intel"
  STAR_FABRIC="-fabric tcp"
elif [ "$CPU_VENDOR" == AuthenticAMD ]; then
  if [ "${EBVERSIONSTARCCM:0:2}" -lt 20 ]; then
    STAR_UCX="-xsystemucx"
    export FLEXIBLAS=StarAOCL
  else
    STAR_FLEXIBLAS="-flexiblaslib AOCL"
    STAR_PRELOAD="-ldpreload /usr/lib64/libdrm_amdgpu.so.1"
  fi
  STAR_MPI="-mpi openmpi40"
fi

if [ -n "$LM_PROJECT" ]; then
   echo "Siemens PoD license server ..."
   starccm+ -jvmargs "-Xmx4G -Djava.io.tmpdir=$SLURM_TMPDIR" -batch "$BATCH_CMD" -power -podkey "$LM_PROJECT" -np "$NCORE" -nbuserdir "$SLURM_TMPDIR" -machinefile "$SLURM_TMPDIR"/machinefile "$JAVA_FILE" "$SIM_FILE" "$STAR_MPI" "$STAR_UCX" "$STAR_FABRIC" "$STAR_FLEXIBLAS" "$STAR_PRELOAD"
else
   echo "Institutional license server ..."
   [ "$(command -v lmutil)" ] && lmutil lmstat -c ~/.licenses/starccm.lic -a | egrep "license1|UP|use|$USER"; echo
   starccm+ -jvmargs "-Xmx4G -Djava.io.tmpdir=$SLURM_TMPDIR" -batch "$BATCH_CMD" -np "$NCORE" -nbuserdir "$SLURM_TMPDIR" -machinefile "$SLURM_TMPDIR"/machinefile "$JAVA_FILE" "$SIM_FILE" "$STAR_MPI" "$STAR_UCX" "$STAR_FABRIC" "$STAR_FLEXIBLAS" "$STAR_PRELOAD"
fi
````
</div>
<div class="tabbed-block" data-title="Fir/Narval/Rorqual">
````bash linenums="1" title="starccm_job-fnr-nogpu.sh"
#!/bin/bash

#SBATCH --account=def-group   # Specify some account
#SBATCH --time=00-01:00       # Time limit: dd-hh:mm
#SBATCH --nodes=1             # Specify 1 or more nodes
#SBATCH --cpus-per-task=16    # Specify cores per node (192 max)
#SBATCH --mem=64G             # Specify memory per node (0 max)
#SBATCH --ntasks-per-node=1   # Do not change this value

module load StdEnv/2023

#module load starccm/21.04.009-R8
module load starccm-mixed/21.04.009
module list

SIM_FILE='mySample.sim'        # Specify your input sim filename
#BATCH_CMD='myMacro.java,run'  # Uncomment to specify java macros, mesh, run, step

# Comment the next line when using an institutional license server
LM_PROJECT='22digit-PoD-License-Key'  # Specify your Siemens PoD Key here

# ------- no changes required below this line --------

# Redirect from ~/.star-VERSION# to $SLURM_TMPDIR
export STARCCM_TMP="$SLURM_TMPDIR"

slurm_hl2hl.py --format STAR-CCM+ > "$SLURM_TMPDIR"/machinefile
NCORE=$((SLURM_NNODES * SLURM_CPUS_PER_TASK * SLURM_NTASKS_PER_NODE))

echo "Checking $CDLMD_LICENSE_FILE ..."
server=$(head -n1 "$CDLMD_LICENSE_FILE" | awk '{print $2}')
port=$(cat "$CDLMD_LICENSE_FILE" | grep -Eo '[0-9]+$')
nmap "$server" -Pn -p "$port" | grep -v '^$'; echo

export FLEXIBLAS=NETLIB
STAR_MPI="-mpi openmpi"
if [ "$RSNT_CPU_VENDOR_ID" == intel ]; then
  export FLEXIBLAS=StarMKL
  STAR_MPI="-mpi intel"
elif [ "$RSNT_CPU_VENDOR_ID" == amd ]; then
  export FLEXIBLAS=StarAOCL
fi
echo "FLEXIBLAS=$FLEXIBLAS"

if [ "${EBVERSIONSTARCCM:0:2}" -lt 20 ]; then
  STAR_UCX="-xsystemucx"
fi

if [ -n "$LM_PROJECT" ]; then
   echo "Siemens PoD license server ..."
   starccm+ -jvmargs "-Xmx4G -Djava.io.tmpdir=$SLURM_TMPDIR" -batch "$BATCH_CMD" -power -podkey "$LM_PROJECT" -np "$NCORE" -nbuserdir "$SLURM_TMPDIR" -machinefile "$SLURM_TMPDIR"/machinefile "$SIM_FILE" "$STAR_MPI" "$STAR_UCX"
else
   echo "Institutional license server ..."
   [ "$(command -v lmutil)" ] && lmutil lmstat -c ~/.licenses/starccm.lic -a | egrep "license1|UP|use|$USER"; echo
   starccm+ -jvmargs "-Xmx4G -Djava.io.tmpdir=$SLURM_TMPDIR" -batch "$BATCH_CMD" -np "$NCORE" -nbuserdir "$SLURM_TMPDIR" -machinefile "$SLURM_TMPDIR"/machinefile "$SIM_FILE" "$STAR_MPI" "$STAR_UCX"
fi
````
</div>
<div class="tabbed-block" data-title="Trillium">
````bash linenums="1" title="starccm_job-trillium-nogpu.sh"
#!/bin/bash

#SBATCH --account=def-group   # Specify some account
#SBATCH --time=00-01:00       # Time limit: dd-hh:mm
#SBATCH --nodes=1             # Specify 1 or more nodes
#SBATCH --cpus-per-task=192   # Specify cores per node (192 max)
#SBATCH --mem=0               # Specify memory per node (0 max)
#SBATCH --ntasks-per-node=1   # Do not change this value
#SBATCH --output=slurm-%j.out # Writes to slurm-$SLURM_JOB_ID.out

cd "$SLURM_SUBMIT_DIR"          # Submit from $SCRATCH/some/dir

module load StdEnv/2023

#module load starccm/21.04.009-R8
module load starccm-mixed/21.04.009
module list

SIM_FILE='mySample.sim'        # Specify your input sim filename
#BATCH_CMD='myMacro.java,run'  # Uncomment to specify java macros, mesh, run, step

# Comment the next line when using an institutional license server
LM_PROJECT='22digit-PoD-License-Key'  # Specify your Siemens PoD Key here

# These settings are used instead of your ~/.licenses/starccm.lic
# (settings shown will use the cd-adapco pod license server)
FLEXPORT=1999                    # Specify server static flex port
VENDPORT=2099                    # Specify server static vendor port
LICSERVER=flex.cd-adapco.com     # Specify license server hostname

# ------- no changes required below this line --------

# Redirect from ~/.star-VERSION# to $SLURM_TMPDIR
export STARCCM_TMP="$SLURM_TMPDIR"

export CDLMD_LICENSE_FILE="$FLEXPORT@127.0.0.1"
ssh tri-gw -L "$FLEXPORT":"$LICSERVER":"$FLEXPORT" -L "$VENDPORT":"$LICSERVER":"$VENDPORT" -N -f

slurm_hl2hl.py --format STAR-CCM+ > "$SLURM_TMPDIR"/machinefile
NCORE=$((SLURM_NNODES * SLURM_CPUS_PER_TASK * SLURM_NTASKS_PER_NODE))

export FLEXIBLAS=StarAOCL
echo "FLEXIBLAS=$FLEXIBLAS"
STAR_MPI="-mpi openmpi"

if [ "${EBVERSIONSTARCCM:0:2}" -lt 20 ]; then
  STAR_UCX="-xsystemucx"
fi

# Workaround for license failures:
# until the exit status is equal to 0, we try to get Star-CCM+ to start (here, for at least 5 times).
i=1
RET=-1
while [ "$i" -le 5 ] && [ "$RET" -ne 0 ]; do
        [ "$i" -eq 1 ] || sleep 5
          echo "Attempt number: "$i""
          if [ -n "$LM_PROJECT" ]; then
          echo "Siemens PoD license server ..."
          starccm+ -jvmargs "-Xmx4G -Djava.io.tmpdir=$SLURM_TMPDIR" -batch "$BATCH_CMD" -power -podkey "$LM_PROJECT" -np "$NCORE" -nbuserdir "$SLURM_TMPDIR" -machinefile "$SLURM_TMPDIR"/machinefile "$SIM_FILE" "$STAR_MPI" "$STAR_UCX"
        else
          echo "Institutional license server ..."
          starccm+ -jvmargs "-Xmx4G -Djava.io.tmpdir=$SLURM_TMPDIR" -batch "$BATCH_CMD" -np "$NCORE" -nbuserdir "$SLURM_TMPDIR" -machinefile "$SLURM_TMPDIR"/machinefile "$SIM_FILE" "$STAR_MPI" "$STAR_UCX"
        fi
        RET=$?
        i=$((i+1))
done
exit "$RET"
````
</div>
</div>

## Graphical Use
To run Star-CCM+ in graphical mode, it is recommended to use an [OnDemand](https://docs.alliancecan.ca/wiki/nibi#access_through_open_ondemand_ood) or JupyterLab system to start a remote desktop. In addition to configuring `~/.licenses/starccm.lic`, research groups with a PoD license should also run `export LM_PROJECT='22digit-PoD-License-Key'` before starting `starccm+`. Additional command line options such as **-power** may also need to be appended depending on your license type. Note that running `module avail starccm` will display all *mixed* and *R8* versions that are available to load within the StdEnv/version you currently have loaded (e.g., 2020 or 2023). Alternatively, running `module spider starccm` will show all *mixed* and *R8* module versions available to load within both StdEnv module versions that could be loaded (e.g., 2020 and 2023).

### OnDemand
1.  To start an OnDemand desktop session, click one of the following OnDemand links:
    *   [NIBI](https://docs.alliancecan.ca/wiki/nibi#access_through_open_ondemand_ood): `https://ondemand.sharcnet.ca`
    *   TRILLIUM: `https://ondemand.scinet.utoronto.ca`
2.  Open a new terminal window in your desktop and run one of:
    *   **STAR-CCM+ 18.04.008 (or newer versions)**
        -   `module load StdEnv/2023` (default)
        -   `module load starccm-mixed/21.04.009` **OR** `starccm/21.04.009-R8`
        -   `starccm+ -rr server` (Process Options="Serial")
        -   `starccm+ -rr server -np 2 -mpi openmpi40` (Process Options="Parallel on Local Host")
    *   **STAR-CCM+ 15.04.010 -> 17.06.008 (version range)**
        -   `module load StdEnv/2020` (retired)
        -   `module load starccm-mixed/17.06.008` **OR** `starccm/17.06.008-R8`
        -   `starccm+` (Process Options="Serial")
        -   `starccm+ -np 2` (Process Options="Parallel on Local Host")

### JupyterLab
1.  Start a JupyterHub desktop session by clicking one of the following JupyterHub links:
    *   FIR: `https://jupyterhub.fir.alliancecan.ca`
    *   NARVAL: `https://portail.narval.calculquebec.ca/`
    *   RORQUAL: `https://jupyterhub.rorqual.alliancecan.ca`
2.  In the left-hand vertical icon selector menu, click the Software Modules gear icon (typically hexagon-shaped) at the bottom.
3.  Highlight a Star-CCM+ module such as `starccm-mixed/21.02.008` **OR** `starccm/21.02.008-R8` and click Load.
4.  In the desktop environment, click the `StarCCM+ Mixed(VNC)` **OR** `StarCCM (VNC)` icon that appears.
5.  To run Star-CCM+ with multiple cores for compute purposes:
    *   Click File -> New and a *Create a File* configurator panel should appear.
    *   Change the default Serial Process Option by instead ticking the **Parallel on Local Host** radio button.
    *   Add `-mpi openmpi40` to the end of the **Command:** string located at the bottom of the panel.
    *   Finally, click the **OK** button and the Star-CCM+ GUI should appear.

### VncViewer
These instructions are retained for legacy purposes only:
1.  Connect with a VncViewer client to a login or compute node by following [TigerVNC](../interactive/vnc.md).
2.  Open a new terminal window in your desktop and run one of:
    *   **STAR-CCM+ 18.04.008 (or newer versions)**
        -   `module load StdEnv/2023` (default)
        -   `module load starccm-mixed/21.02.008` **OR** `starccm/21.02.008-R8`
        -   `starccm+ -rr server` **OR** `starccm+ -rr server -np 2 -mpi openmpi40`
    *   **STAR-CCM+ 15.04.010 -> 17.06.008 (version range)**
        -   `module load StdEnv/2020` (retired)
        -   `module load starccm-mixed/17.06.008` **OR** `starccm/17.06.008-R8`
        -   `starccm+`