---
title: "AnsysEDT"
slug: "ansysedt"
lang: "base"

source_wiki_title: "AnsysEDT"
source_hash: "5882b56cb8f4f5ad438d713a1f24f222"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:32:06.243430+00:00"

tags:
  - software

keywords:
  - "GPU t4 requirement"
  - "salloc session"
  - "SLURM_TMPDIR"
  - "Alliance cluster"
  - "ansysedt crashes and won’t restart"
  - "pkill -9 -u $USER"
  - "SHARCNET ANSYS License"
  - "HFSS"
  - "Simulation -> Analyze All"
  - "ANSYSLI_SERVERS"
  - "TransientGeoRadar.aedtz"
  - "Options.txt"
  - "2026R1"
  - "File -> Close -> No"
  - "rm -rf ~/.mw"
  - "ANSYSMD_LICENSE_FILE"
  - "ansysedt"
  - "AnsysEDT graphical mode"
  - "Antennas example simulation"
  - "ansysedt -monitor -UseElectronicsPPE"
  - "OnDemand remote desktop"
  - "ANSYSLMD_LICENSE_FILE"
  - "AnsysEDT modules"
  - "YOUR_AEDT_FILE"
  - "2024R2.1"
  - "module load ansysedt"
  - "license server"
  - ".licenses/ansys.lic"
  - "AnsysEDT"
  - "AnsysEM"
  - "KMP_AFFINITY"
  - "Slurm script"

questions:
  - "How do you configure the AnsysEDT license file on a cluster node?"
  - "What are the required steps and parameters to submit an AnsysEDT job using a Slurm script on a single node?"
  - "Which AnsysEDT module versions and example input files are referenced in the provided batch script?"
  - "What does the `2024R2.1cp -fv $EBROOTANSYSEDT/v261/AnsysEM/Examples/HFSS/Antennas/TransientGeoRadar.aedtz` command accomplish in this script?"
  - "Which file extensions should be used for the `YOUR_AEDT_FILE` variable depending on the Ansys version (e.g., 2023R2, 2024R2.1, 2026R1)?"
  - "How does the script extract `YOUR_AEDT_FILE_PREFIX` from the specified `YOUR_AEDT_FILE` name?"
  - "What is the purpose of the `find` commands that search for `\"$YOUR_AEDT_FILE_PREFIX.*.lock\"` and `\"$YOUR_AEDT_FILE_PREFIX.*\"` before running the simulation?"
  - "How does the script differentiate between Ansys EDT versions (e.g., 2023R2, 2024R2.1, 2026R1) when selecting the input file and loading modules?"
  - "Which environment variables and batch options are exported or passed to `ansysedt` to configure licensing, temporary directories, and GPU usage?"
  - "What are the step‑by‑step instructions to launch AnsysEDT in graphical mode using an OnDemand system, including module loading, GUI start, and initial HPC option configuration?"
  - "Why must a compute desktop be started on a GPU node (specifically a t4 GPU) for AnsysEDT versions 2024R2.1 and 2026R1, and what settings should be verified in the “Machine” tab to avoid GUI crashes?"
  - "How can the Antennas example directories be copied for the 2024R2.1 and 2026R1 releases, and what are the subsequent actions to run a validation check, start the simulation, and troubleshoot a crashed AnsysEDT session?"
  - "What environment variables are displayed before launching the ANSYS EDT command, and how are they formatted in the script?"
  - "Why does the script set `KMP_AFFINITY=disabled` before executing `ansysedt`, and what effect does this have on the program’s performance?"
  - "Which SLURM‑related parameters are used in the `ansysedt` command line, and what role do they play in the distributed execution of the simulation?"
  - "Where can the detailed usage terms of the SHARCNET ANSYS License be found?"
  - "Which ANSYS modules are covered by the SHARCNET license and on which Alliance clusters can they be used for free?"
  - "What specific settings must be added to the ansys.lic file to configure the SHARCNET license on a cluster?"
  - "How do you start a simulation and run the analysis in AnsysEDT?"
  - "What is the procedure to quit AnsysEDT without saving the converged solution?"
  - "Which commands should be executed to recover from an AnsysEDT crash that prevents it from restarting?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

[AnsysEDT](https://www.ansys.com/products/electronics) bundles electromagnetics simulation solutions such as Ansys HFSS, Ansys Maxwell, Ansys Q3D Extractor, Ansys SIwave, and Ansys Icepak using electrical CAD (ECAD) and mechanical CAD (MCAD) workflows. AnsysEDT also integrates with the complete Ansys portfolio of thermal, fluid, and mechanical solvers for comprehensive multiphysics analysis.

## Licensing

The Alliance is a hosting provider for AnsysEDT. This means we have the software installed on our clusters, but do not provide a generic license accessible to everyone. However, many institutions, faculties, and departments already have license servers that can be used if the legal aspects can be worked out. Network changes would need to be made to enable the license server to be reached from the cluster compute nodes. The Ansys software would then be able to check out licenses after loading the ansysedt module. For help contact [technical support](../support/technical_support.md).

### Configuring your license file

Specify your ansysedt license server by creating a file named `$HOME/.licenses/ansys.lic` consisting of two lines. See [Configuring your license file](ansys.md#configuring-your-license-file) on the ansys wiki page for further details.

## Cluster batch job submission

AnsysEDT can be run interactively in batch (non-gui) mode by first starting an salloc session with options `salloc --time=3:00:00 --tasks=8 --mem=16G --account=def-account` and then copy-pasting the full `ansysedt` command found in the last line of *script-local-cmd.sh*, being sure to manually specify $YOUR_AEDT_FILE.

### Slurm scripts

Jobs may be submitted to a cluster queue with the `sbatch script-name.sh` command using either of the following single node scripts. Please note these scripts are generic and may require modifications on various clusters. Before using them, specify the simulation time, memory, number of cores and replace YOUR_AEDT_FILE with your input file name. A full listing of command line options can be obtained by starting AnsysEDT in [graphical mode](ansys.md) with commands `ansysedt -help` or `ansysedt -Batchoptionhelp` to obtain scrollable graphical popups.

=== "Single node (command line)"

    ```bash
    #!/bin/bash

    #SBATCH --account=account      # Specify your account (def or rrg)
    #SBATCH --time=00-01:00        # Specify time (DD-HH:MM)
    #SBATCH --mem=16G              # Specify memory (set to 0 to use all compute node memory)
    #SBATCH --ntasks=8             # Specify number of cores to be used on a single node
    #SBATCH --nodes=1              # Request one node (Do Not Change)

    module load StdEnv/2023
    #module load ansysedt/2023R2
    #module load ansysedt/2024R2.1
    module load ansysedt/2026R1
    module list

    # Retrieve a sample input file for loaded module version
    #cp -fv $EBROOTANSYSEDT/v232/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .    # 2023R2
    #cp -fv $EBROOTANSYSEDT/v242/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .    # 2024R2.1
    cp -fv $EBROOTANSYSEDT/v261/AnsysEM/Examples/HFSS/Antennas/TransientGeoRadar.aedtz .    # 2026R1
    echo

    # Specify input filename such as:
    #YOUR_AEDT_FILE="TransientGeoRadar.aedt"    # uncomment for 2023R2 or 2024R2.1
    YOUR_AEDT_FILE="TransientGeoRadar.aedtz"    # uncomment for 2026R1 or newer

    echo "YOUR_AEDT_FILE = $YOUR_AEDT_FILE"
    YOUR_AEDT_FILE_PREFIX="${YOUR_AEDT_FILE%%.*}"
    echo "YOUR_AEDT_FILE_PREFIX = $YOUR_AEDT_FILE_PREFIX"; echo

    # Remove any previous output files or directories:
    find . -maxdepth 1 -name "$YOUR_AEDT_FILE_PREFIX.*.lock" -exec echo "Warning {} found and will be deleted" \; && echo
    find . -name "$YOUR_AEDT_FILE_PREFIX.*" -not -name "$YOUR_AEDT_FILE" -exec rm -rfv {} \; && echo

    # ---- do not change anything below this line ---- #

    echo -e "\nANSYSLI_SERVERS= $ANSYSLI_SERVERS"
    echo "ANSYSLMD_LICENSE_FILE= $ANSYSLMD_LICENSE_FILE"
    echo -e "SLURM_TMPDIR= $SLURM_TMPDIR on $SLURMD_NODENAME\n"

    export KMP_AFFINITY=disabled
    ansysedt -monitor -UseElectronicsPPE -ng -distributed -machinelist list=localhost:1:$SLURM_NTASKS \
    -batchoptions "TempDirectory=$SLURM_TMPDIR HPCLicenseType=pool HFSS/EnableGPU=0" -batchsolve "$YOUR_AEDT_FILE"
    ```

=== "Single node (options file)"

    ```bash
    #!/bin/bash

    #SBATCH --account=account      # Specify your account (def or rrg)
    #SBATCH --time=00-01:00        # Specify time (DD-HH:MM)
    #SBATCH --mem=16G              # Specify memory (set to 0 to allocate all compute node memory)
    #SBATCH --ntasks=8             # Specify number of cores to be used on a single node
    #SBATCH --nodes=1              # Request one node (Do Not Change)

    module load StdEnv/2023
    #module load ansysedt/2023R2
    #module load ansysedt/2024R2.1
    module load ansysedt/2026R1
    module list

    # Retrieve a sample input file for loaded module version
    #cp -fv $EBROOTANSYSEDT/v232/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .    # 2023R2
    #cp -fv $EBROOTANSYSEDT/v242/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .    # 2024R2.1
    cp -fv $EBROOTANSYSEDT/v261/AnsysEM/Examples/HFSS/Antennas/TransientGeoRadar.aedtz .   # 2026R1
    echo

    # Specify input filename such as:
    #YOUR_AEDT_FILE="TransientGeoRadar.aedt"    # uncomment for 2023R2 or 2024R2.1
    YOUR_AEDT_FILE="TransientGeoRadar.aedtz"    # uncomment for 2026R1 or newer

    echo "YOUR_AEDT_FILE = $YOUR_AEDT_FILE"
    YOUR_AEDT_FILE_PREFIX="${YOUR_AEDT_FILE%%.*}"
    echo "YOUR_AEDT_FILE_PREFIX = $YOUR_AEDT_FILE_PREFIX"; echo

    # Remove any previous output files or directories:
    find . -maxdepth 1 -name "$YOUR_AEDT_FILE_PREFIX.*.lock" -exec echo "Warning {} found and will be deleted" \; && echo
    find . -name "$YOUR_AEDT_FILE_PREFIX.*" -not -name "$YOUR_AEDT_FILE" -exec rm -rfv {} \; && echo

    # Specify options filename:
    OPTIONS_TXT="Options.txt"

    # Write sample options file
    rm -f $OPTIONS_TXT
    cat > $OPTIONS_TXT <<EOF
    \$begin 'Config'
    'TempDirectory'='$SLURM_TMPDIR'
    'HPCLicenseType'='pool'
    'HFSS/EnableGPU'=0
    \$end 'Config'
    EOF

    # ---- do not change anything below this line ---- #

    echo -e "\nANSYSLI_SERVERS= $ANSYSLI_SERVERS"
    echo "ANSYSLMD_LICENSE_FILE= $ANSYSLMD_LICENSE_FILE"
    echo -e "SLURM_TMPDIR= $SLURM_TMPDIR on $SLURMD_NODENAME\n"

    export KMP_AFFINITY=disabled
    ansysedt -monitor -UseElectronicsPPE -ng -distributed -machinelist list=localhost:1:$SLURM_NTASKS \
    -batchoptions $OPTIONS_TXT -batchsolve "$YOUR_AEDT_FILE"
    ```

## Graphical use

To run AnsysEDT in graphical mode use an [OnDemand](../clusters/nibi.md#access_through_open_ondemand_ood) or JupyterLab system to start a remote desktop as follows:

### OnDemand

1. Connect to an OnDemand system using one of the following URLs in your laptop browser:
    - [NIBI](../clusters/nibi.md#access_through_open_ondemand_ood): `https://ondemand.sharcnet.ca`
    - FIR: `https://jupyterhub.fir.alliancecan.ca`
    - NARVAL: `https://portail.narval.calculquebec.ca/`
    - RORQUAL: `https://jupyterhub.rorqual.alliancecan.ca`
    - TRILLIUM: `https://ondemand.scinet.utoronto.ca`

    !!! important
        On nibi you must start a COMPUTE DESKTOP with a `GPU: t4 (15G)` for the GUI to work with versions 2024R2.1 or 2026R1 as described below. Not doing so will result in the GUI crashing on startup with a (core dumped) output message. Other OnDemand systems may also require your Compute Desktop to be started on a GPU node to avoid this problem. This section will be updated once more testing has been completed on the various OnDemand and Jupyter systems to clarify if/how the ansysedt GUI can be used on compute nodes without a GPU as well as which other GPU types maybe selected besides the t4 on compute nodes with a GPU.

2. Open a new terminal window in your desktop and run:
    - `module load StdEnv/2023` (default)
    - `module load ansysedt/2026R1` **OR** `ansysedt/2024R2.1` **OR** `ansysedt/2023R2`
    - Type `ansysedt` in the terminal and wait for the gui to start

3. Verify the following settings (the following only needs to be done once):
    - Click `Tools -> Options -> HPC and Analysis Options -> Edit`
    - When the Analysis Configuration panel appears untick `Use Automatic Settings`
    - Ensure the settings in the `Machine` tab correspond requested desktop resources such as: `Tasks 1 | Cores 4 | Allocated_Cores | GPUs 0 | RAM 90 | tic Enabled`
    - Click the OK button to save any changes and close the `Analysis Configuration` panel
    - Click the OK button to close the `HPC and Analysis Options` panel

4. 
    - **4a.** To retrieve the 2024R2.1 Antennas examples, copy its directory under your account as follows:
        - `module load ansysedt/2024R2.1`
        - `mkdir -p ~/Ansoft/$EBVERSIONANSYSEDT; rm -rf ~/Ansoft/$EBVERSIONANSYSEDT/Antennas`
        - `cp -a $EBROOTANSYSEDT/v242/Linux64/Examples/HFSS/Antennas ~/Ansoft/$EBVERSIONANSYSEDT`
    - **4b.** To retrieve the 2026R1 Antennas examples, copy its directory under your account as follows:
        - `module load ansysedt/2026R1`
        - `mkdir -p ~/Ansoft/$EBVERSIONANSYSEDT; rm -rf ~/Ansoft/$EBVERSIONANSYSEDT/Antennas`
        - `cp -a $EBROOTANSYSEDT/v261/AnsysEM/Examples/HFSS/Antennas ~/Ansoft/$EBVERSIONANSYSEDT`

5. Now to run the example:
    - Open one of the Antennas examples `.aedt` files then click `HFSS -> Validation Check`
    - Click simulation -> setup -> advanced -> Mesh/Solution options -> Use Defaults
    - Start simulation running by clicking `Simulation -> Analyze All`
    - To quit without saving the converged solution click `File -> Close -> No`

6. If ansysedt crashes and won't restart try running the following commands:
    - `rm -rf ~/.mw` (ansysedt will re-run first-time configuration on startup)
    - `pkill -9 -u $USER -f "ansys*|mono|mwrpcss|apip-standalone-service"`

## Site-Specific

### SHARCNET license

The usage terms of the SHARCNET ANSYS License (which includes AnsysEDT) along with other various details maybe found in the SHARCNET license section of the Ansys wiki and will not be repeated here.

#### License file

The SHARCNET Ansys license can be used for the AnsysEDT modules on any Alliance cluster by any researcher for free, by configuring your `ansys.lic` file as follows:

```bash
[username@cluster:~] cat ~/.licenses/ansys.lic
setenv("ANSYSLMD_LICENSE_FILE", "1055@license3.sharcnet.ca")
setenv("ANSYSLI_SERVERS", "2325@license3.sharcnet.ca")