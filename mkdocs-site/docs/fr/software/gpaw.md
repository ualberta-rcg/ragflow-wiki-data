---
title: "GPAW/fr"
slug: "gpaw"
lang: "fr"

source_wiki_title: "GPAW/fr"
source_hash: "02e429144c271bf91ee99abdfbbc43a2"
last_synced: "2026-11-22T02:53:44.276809+00:00"
last_processed: "2026-11-22T03:51:21.489276+00:00"

tags:
  - software
  - computationalchemistry

keywords:
  - "test calculation"
  - "wheels Python précompilés"
  - "gpaw"
  - "gpaw install-data"
  - "GPAW"
  - "SBATCH"
  - "GPAW_SETUP_PATH"
  - "environnement virtuel Python"
  - "libvdwxc"
  - "PAW‑datasets"
  - "OMP_NUM_THREADS"
  - "gpaw-setups-0.9.20000"
  - "gpaw -P 4"
  - "hybride OpenMP et MPI"
  - "PAW-datasets"

questions:
  - "Quels sont les prérequis et les étapes détaillées pour créer et activer un environnement virtuel Python dédié à GPAW ?"
  - "Comment installer les jeux de données GPAW et configurer correctement la variable d’environnement GPAW_SETUP_PATH ?"
  - "Quels éléments le test « gpaw test » affiche‑t‑il pour confirmer le bon fonctionnement de l’installation et des dépendances ?"
  - "Quels modules et quelles versions de logiciels (Python, GPAW, MPI, etc.) sont nécessaires pour exécuter le script présenté ?"
  - "Comment le script SLURM configure‑t‑il le parallélisme hybride OpenMP/MPI (ntasks, cpus‑per‑task, OMP_NUM_THREADS) pour atteindre le nombre total de cœurs souhaité ?"
  - "Où le script indique‑t‑il le chemin des jeux de données PAW et comment ce chemin est‑il exporté pour GPAW ?"
  - "What does the line “{{!}}{{!}} libvdwxc          no” indicate about the vdW-DF implementation in this GPAW run?"
  - "Where are the PAW datasets being loaded from, as shown in the output?"
  - "How many CPU cores are used for the initial test calculation and what command is used to start the parallel calculation?"

status:
  downloaded: true
  converted: true
  tagged: true
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## Description
[GPAW](https://wiki.fysik.dtu.dk/gpaw/) est un code de théorie de la fonctionnelle de la densité (DFT) [Python](python.md) basé sur la méthode des ondes augmentées par projecteur (PAW) et l'environnement de simulation atomique (ASE).

## Créer un environnement virtuel GPAW
Nous offrons des [roues Python précompilées](../programming/available_python_wheels.md) pour GPAW qui peuvent être installées dans un [environnement virtuel Python](python.md).

1.  Vérifiez quelles versions sont disponibles.
    ```bash
    name@server ~]$ avail_wheels gpaw
    name    version    python    arch
    ------  ---------  --------  ------
    gpaw    22.8.0     cp39      avx2
    gpaw    22.8.0     cp38      avx2
    gpaw    22.8.0     cp310     avx2
    ```

2.  Chargez un module Python (ici `python/3.10`).
    ```bash
    (ENV) [name@server ~]$ module load python/3.10
    ```

3.  Créez un nouvel environnement virtuel.
    ```bash
    name@server ~]$ virtualenv --no-download venv_gpaw
    created virtual environment CPython3.10.2.final.0-64 in 514ms
    [...]
    ```

4.  Activez l'environnement virtuel (`venv`).
    ```bash
    name@server ~]$ source venv_gpaw/bin/activate
    ```

5.  Installez `gpaw` dans `venv`.
    ```bash
    (venv_gpaw) [name@server ~]$ pip install --no-index gpaw
    [...]
    Successfully installed ... gpaw-22.8.0+computecanada ...
    ```

6.  Téléchargez les données et installez-les dans le système de fichiers `SCRATCH`.
    ```bash
    (venv_gpaw) [name@server ~]$ gpaw install-data $SCRATCH
    Available setups and pseudopotentials
      [*] https://wiki.fysik.dtu.dk/gpaw-files/gpaw-setups-0.9.20000.tar.gz
    [...]
    Setups installed into /scratch/name/gpaw-setups-0.9.20000.
    Register this setup path in /home/name/.gpaw/rc.py? [y/n] n
    As you wish.
    [...]
    Installation complete.
    ```

7.  Configurez `GPAW_SETUP_PATH` pour pointer vers le répertoire des données.
    ```bash
    (venv_gpaw) [name@server ~]$ export GPAW_SETUP_PATH=$SCRATCH/gpaw-setups-0.9.20000
    ```

8.  Lancez les tests, qui sont très rapides.
    ```bash
    (venv_gpaw) [name@server ~]$ gpaw test
    ------------------------------------------------------------------------------------------------------------
    | python-3.10.2     /home/name/venv_gpaw/bin/python                                                         |
    | gpaw-22.8.0       /home/name/venv_gpaw/lib/python3.10/site-packages/gpaw/                                 |
    | ase-3.22.1        /home/name/venv_gpaw/lib/python3.10/site-packages/ase/                                  |
    | numpy-1.23.0      /home/name/venv_gpaw/lib/python3.10/site-packages/numpy/                                |
    | scipy-1.9.3       /home/name/venv_gpaw/lib/python3.10/site-packages/scipy/                                |
    | libxc-5.2.3       yes                                                                                     |
    | _gpaw             /home/name/venv_gpaw/lib/python3.10/site-packages/_gpaw.cpython-310-x86_64-linux-gnu.so |
    | MPI enabled       yes                                                                                     |
    | OpenMP enabled    yes                                                                                     |
    | scalapack         yes                                                                                     |
    | Elpa              no                                                                                      |
    | FFTW              yes                                                                                     |
    | libvdwxc          no                                                                                      |
    | PAW-datasets (1)  /scratch/name/gpaw-setups-0.9.20000                                                     |
    -----------------------------------------------------------------------------------------------------------
    Doing a test calculation (cores: 1): ... Done
    Test parallel calculation with "gpaw -P 4 test".
    ```

    ```bash
    (venv_gpaw) [name@server ~]$ gpaw -P 4 test
    ------------------------------------------------------------------------------------------------------------
    | python-3.10.2     /home/name/venv_gpaw/bin/python                                                         |
    | gpaw-22.8.0       /home/name/venv_gpaw/lib/python3.10/site-packages/gpaw/                                 |
    | ase-3.22.1        /home/name/venv_gpaw/lib/python3.10/site-packages/ase/                                  |
    | numpy-1.23.0      /home/name/venv_gpaw/lib/python3.10/site-packages/numpy/                                |
    | scipy-1.9.3       /home/name/venv_gpaw/lib/python3.10/site-packages/scipy/                                |
    | libxc-5.2.3       yes                                                                                     |
    | _gpaw             /home/name/venv_gpaw/lib/python3.10/site-packages/_gpaw.cpython-310-x86_64-linux-gnu.so |
    | MPI enabled       yes                                                                                     |
    | OpenMP enabled    yes                                                                                     |
    | scalapack         yes                                                                                     |
    | Elpa              no                                                                                      |
    | FFTW              yes                                                                                     |
    | libvdwxc          no                                                                                      |
    | PAW-datasets (1)  /scratch/name/gpaw-setups-0.9.20000                                                     |
    -----------------------------------------------------------------------------------------------------------
    Doing a test calculation (cores: 4): ... Done
    ```
    Les résultats du dernier test se trouvent dans le fichier `test.txt` qui se trouvera dans le répertoire courant.

## Exemple de script pour une tâche
Le script suivant est un exemple de parallélisation hybride OpenMP et MPI. Ici, `virtualenv` se trouve dans votre répertoire `$HOME` et les ensembles de données sont dans `$SCRATCH` comme ci-dessus.

```bash
#!/bin/bash
#SBATCH --ntasks=8
#SBATCH --cpus-per-task=4
#SBATCH --mem-per-cpu=4000M
#SBATCH --time=0-01:00
module load gcc/9.3.0 openmpi/4.0.3
source ~/venv_gpaw/bin/activate

export OMP_NUM_THREADS="${SLURM_CPUS_PER_TASK:-1}"
export GPAW_SETUP_PATH=/scratch/$USER/gpaw-setups-0.9.20000

srun --cpus-per-task=$OMP_NUM_THREADS gpaw python my_gpaw_script.py
```
Le script utilise un seul nœud avec 8 tâches MPI (`ntasks`) et 4 fils OpenMP par tâche MPI pour un total de 32 cœurs. Vous voudrez probablement modifier ces valeurs pour que le produit corresponde au nombre de cœurs d'un nœud entier; voir [Systèmes nationaux](../clusters/national_systems.md) ou le guide de démarrage pour votre grappe de calcul.

Le fait de configurer `OMP_NUM_THREADS` comme expliqué ci-dessus fait en sorte qu'il ait toujours la même valeur que `cpus-per-task` ou 1 lorsque `cpus-per-task` n'est pas défini. Le chargement des modules `gcc/9.3.0` et `openmpi/4.0.3` fait en sorte que la bonne bibliothèque MPI soit utilisée pour la tâche, la même qui a été utilisée pour construire les roues.