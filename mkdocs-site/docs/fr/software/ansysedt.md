---
title: "AnsysEDT/fr"
slug: "ansysedt"
lang: "fr"

source_wiki_title: "AnsysEDT/fr"
source_hash: "9e73b485c38e3d09abb2cac38e7b891d"
last_synced: "2026-12-06T03:44:22.825305+00:00"
last_processed: "2026-12-06T04:32:20.076849+00:00"

tags:
  - software

keywords:
  - "SLURM"
  - "scripts Slurm"
  - "Licence SHARCNET"
  - "HPC and Analysis Options"
  - "bureau à distance"
  - "Options.txt"
  - "TransientGeoRadar.aedt"
  - "Use Automatic Settings"
  - "JupyterLab"
  - "cp -f"
  - "NIBI"
  - "ansysedt"
  - "soumission de tâches en lot"
  - "OnDemand"
  - "https://ondemand.sharcnet.ca"
  - "YOUR_AEDT_FILE"
  - "simulation électromagnétique"
  - "2024R2.1"
  - "ansys.lic"
  - "AnsysEDT"
  - "module load ansysedt/2024R2.1"
  - "licence"
  - "HFSS Antennas"

questions:
  - "Quels modules et solveurs électromagnétiques sont inclus dans la suite AnsysEDT et comment s'intègrent-ils aux flux de travail ECAD et MCAD ?"
  - "Comment configurer correctement le fichier de licence AnsysEDT sur un nœud de calcul et quelles sont les exigences de communication avec le serveur de licence ?"
  - "Quelles sont les étapes principales pour soumettre une tâche AnsysEDT en mode batch sur un cluster Slurm, y compris la création et l'adaptation du script de soumission ?"
  - "What environment variables and SLURM directives must be set before executing the `ansysedt` command in the provided scripts?"
  - "How are the input AEDT file and the optional `Options.txt` file defined and used for batch solving in both the single‑node and distributed‑node scripts?"
  - "Which steps are required to run Ansys EDT in graphical mode via OnDemand or JupyterLab according to the instructions?"
  - "What is the purpose of loading the `ansysedt/2024R2.1` module after loading `ansysedt/2023R2`?"
  - "How does the commented `cp` command differ between the v232 and v242 directories, and what file does it copy?"
  - "Which variable should be set to specify the input AEDT file, and what example filename is suggested?"
  - "Quels sont les systèmes ou adresses indiqués pour se connecter à Open OnDemand ou JupyterLab ?"
  - "Comment lancer un bureau à distance une fois connecté à un système OnDemand ?"
  - "Quelle est la fonction ou la spécificité de chaque adresse (NIBI, ondemand.sharcnet.ca, jupyterhub.fir.alliancecan.ca) dans ce processus d’accès ?"
  - "Quelle commande doit‑on exécuter dans le terminal pour charger le module AnsysEDT approprié avant de lancer l’interface graphique ?"
  - "Quelles sont les étapes à suivre dans le menu « Tools → Options → HPC and Analysis Options » pour désactiver les paramètres automatiques et vérifier la configuration de la machine ?"
  - "Comment configurer le fichier de licence ansys.lic pour utiliser la licence SHARCNET sur les clusters ?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

[AnsysEDT](https://www.ansys.com/products/electronics) regroupe des solutions de simulation électromagnétique telles qu'Ansys HFSS, Ansys Maxwell, Ansys Q3D Extractor, Ansys SIwave et Ansys Icepak, utilisant des flux de travail de CAO électriques (ECAD) et mécaniques (MCAD). AnsysEDT s'intègre également à l'ensemble de la gamme Ansys de solveurs thermiques, fluides et mécaniques, permettant une analyse multiphysique complète.

## Licence

AnsysEDT est hébergé sur nos grappes, mais nous n'avons pas une licence qui permet un accès généralisé. Toutefois, plusieurs établissements, facultés et départements possèdent des serveurs de licences qui peuvent être utilisés dépendant de l'aspect légal de leur utilisation. En ce qui a trait à l'aspect technique, nos nœuds de calcul doivent pouvoir communiquer avec votre serveur de licence. Quand tout sera en place, vous pourrez charger le module `ansysEDT` qui localisera de lui-même la licence. En cas de difficulté, communiquez avec le soutien technique.

### Configurer votre propre fichier de licence

Pour indiquer votre licence ansysedt, créez un fichier nommé `$HOME/.licenses/ansys.lic` qui contient deux lignes. Pour les détails, voir Configurez votre propre fichier de licence.

## Soumettre des tâches en lots

Ansys EDT peut être exécuté de manière interactive en mode *batch* (sans interface graphique) en démarrant d'abord une session salloc avec les options `salloc --time=3:00:00 --tasks=8 --mem=16G --account=def-compte`; copiez-collez ensuite la commande `ansysedt` complète donnée à la dernière ligne de `script-local-cmd.sh` en vous assurant de spécifier manuellement `$YOUR_AEDT_FILE`.

### Scripts pour l'ordonnanceur Slurm

Les tâches peuvent être soumises à la file d'attente d'une grappe avec la commande `sbatch script-name.sh` en utilisant l'un des scripts Slurm pour nœud simple ci-dessous. Veuillez noter que ces scripts sont génériques et doivent probablement être modifiés selon la grappe utilisée. Avant de les utiliser, spécifiez le temps de simulation, la mémoire, le nombre de cœurs et remplacez `YOUR_AEDT_FILE` par le nom de votre fichier d'entrée. Une liste complète de options de ligne de commande peut être obtenue en démarrant AnsysEDT en mode graphique avec les commandes `ansysedt -help` ou `ansysedt -Batchoptionhelp` pour obtenir des fenêtres graphiques contextuelles déroulantes.

== "Nœud simple (ligne de commande)"
```bash
script-local-cmd.sh
#!/bin/bash

#SBATCH --account=account      # Specify your account (def or rrg)
#SBATCH --time=00-01:00        # Specify time (DD-HH:MM)
#SBATCH --mem=16G              # Specify memory (set to 0 to use all compute node memory)
#SBATCH --ntasks=8             # Specify number of cores to be used on a single node
#SBATCH --nodes=1              # Request one node (Do Not Change)

module load StdEnv/2023
#module load ansysedt/2023R2
module load ansysedt/2024R2.1

# Uncomment next line to run a test example:
#cp -f $EBROOTANSYSEDT/v232/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .
cp -f $EBROOTANSYSEDT/v242/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .

# Specify input file such as:
YOUR_AEDT_FILE="TransientGeoRadar.aedt"

echo "YOUR_AEDT_FILE = $YOUR_AEDT_FILE"
YOUR_AEDT_FILE_PREFIX="${YOUR_AEDT_FILE%%.*}"
echo "YOUR_AEDT_FILE_PREFIX = $YOUR_AEDT_FILE_PREFIX"; echo

# Remove previous output:
rm -rf $YOUR_AEDT_FILE.* ${YOUR_AEDT_FILE}results

# ---- do not change anything below this line ---- #

echo -e "\nANSYSLI_SERVERS= $ANSYSLI_SERVERS"
echo "ANSYSLMD_LICENSE_FILE= $ANSYSLMD_LICENSE_FILE"
echo -e "SLURM_TMPDIR= $SLURM_TMPDIR on $SLURMD_NODENAME\n"

export KMP_AFFINITY=disabled
ansysedt -monitor -UseElectronicsPPE -ng -distributed -machinelist list=localhost:1:$SLURM_NTASKS \
-batchoptions "TempDirectory=$SLURM_TMPDIR HPCLicenseType=pool HFSS/EnableGPU=0" -batchsolve "$YOUR_AEDT_FILE"
```

== "Single node (options file)"
```bash
script-local-opt.sh
#!/bin/bash

#SBATCH --account=account      # Specify your account (def or rrg)
#SBATCH --time=00-01:00        # Specify time (DD-HH:MM)
#SBATCH --mem=16G              # Specify memory (set to 0 to allocate all compute node memory)
#SBATCH --ntasks=8             # Specify number of cores to be used on a single node
#SBATCH --nodes=1              # Request one node (Do Not Change)

module load StdEnv/2023
#module load ansysedt/2023R2
module load ansysedt/2024R2.1

# Uncomment next line to run a test example:
#cp -f $EBROOTANSYSEDT/v232/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .
cp -f $EBROOTANSYSEDT/v242/Linux64/Examples/HFSS/Antennas/TransientGeoRadar.aedt .

# Specify input filename such as:
YOUR_AEDT_FILE="TransientGeoRadar.aedt"

echo "YOUR_AEDT_FILE = $YOUR_AEDT_FILE"
YOUR_AEDT_FILE_PREFIX="${YOUR_AEDT_FILE%%.*}"
echo "YOUR_AEDT_FILE_PREFIX = $YOUR_AEDT_FILE_PREFIX"; echo

# Remove previous output:
rm -rf $YOUR_AEDT_FILE.* ${YOUR_AEDT_FILE}results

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

## Mode graphique

Pour travailler en mode graphique, utilisez un système OnDemand ou JupyterLab et démarrez un bureau à distance comme suit :

### OnDemand

1. Connectez-vous à un système OnDemand avec une des adresses suivantes :  
   NIBI, `https://ondemand.sharcnet.ca`  
   FIR, `https://jupyterhub.fir.alliancecan.ca`  
   NARVAL, `https://portail.narval.calculquebec.ca/`  
   RORQUAL, `https://jupyterhub.rorqual.alliancecan.ca`  
   TRILLIUM, `https://ondemand.scinet.utoronto.ca`  
2. Sur le bureau, ouvrez une nouvelle fenêtre de terminal et exécutez :
   * `module load StdEnv/2023` (par défaut)
   * `module load ansysedt/2024R2.1` **OU** `ansysedt/2023R2`
   * Dans le terminal, entrez `ansysedt` et attendez que l'interface graphique soit affichée.
3. Vérifiez les configurations suivantes :  
   Effectuez ce qui suit une fois seulement :
   * Cliquez sur `Tools -> Options -> HPC and Analysis Options -> Edit`.
   * Quand le panneau *Analysis Configurations* s'affiche, supprimez la coche pour `Use Automatic Settings`.
   * Vérifiez que la configuration sous l'onglet `Machine` correspond aux ressources demandées, par exemple :  
     `Tasks 1 | Cores 4 | Allocated_Cores | GPUs 0 | RAM 90 | cochez Enabled`
   * Cliquez sur OK pour sauvegarder les modifications et fermer le panneau `Analysis Configuration`.
   * Cliquez sur OK pour fermer le panneau `HPC and Analysis Options`.
4. Pour obtenir les exemples 2024R2.1 Antennas, copiez son répertoire dans votre compte comme suit :
   * `module load ansysedt/2024R2.1`
   * `mkdir -p ~/Ansoft/$EBVERSIONANSYSEDT; rm -rf ~/Ansoft/$EBVERSIONANSYSEDT/Antennas`
   * `cp -a $EBROOTANSYSEDT/v242/Linux64/Examples/HFSS/Antennas ~/Ansoft/$EBVERSIONANSYSEDT`
5. Exécutez l'exemple :
   * Ouvrez un des fichiers `.aedt` et cliquez sur `HFSS -> Validation Check`
   * Cliquez sur simulation -> setup -> advanced -> Mesh/Solution options -> Use Defaults.
   * Lancez la simulation en cliquant sur `Simulation -> Analyze All`.
   * Pour fermer sans sauvegarder la solution, cliquez sur `File -> Close -> No`.
6. Si ansysedt plante et ne peut être redémarré, essayez d'exécuter les commandes suivantes :
   * `pkill -9 -u $USER -f "ansys*|mono|mwrpcss|apip-standalone-service"`
   * `rm -rf ~/.mw` (ansysedt exécutera à nouveau la première configuration au démarrage).

## Particularités selon le site

### Licence SHARCNET

Les conditions d'utilisation de la licence ANSYS de SHARCNET (qui inclut AnsysEDT) se trouvent sur la page wiki pour Ansys, ainsi que les autres informations; elles ne sont pas répétées ici. 

#### Fichier de licence

La licence Ansys de SHARCNET peut être utilisée sans frais avec les modules AnsysEDT pour les travaux de recherche sur nos grappes. Pour ce faire, configurez votre fichier `ansys.lic` comme suit :

```bash
[username@cluster:~] cat ~/.licenses/ansys.lic
setenv("ANSYSLMD_LICENSE_FILE", "1055@license3.sharcnet.ca")
setenv("ANSYSLI_SERVERS", "2325@license3.sharcnet.ca")