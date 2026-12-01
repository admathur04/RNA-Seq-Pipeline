# Bulk RNA-seq Pipeline Setup and Use

This repository contains an interactive Jupyter notebook for processing **paired-end bulk RNA-seq** data. The pipeline can start with paired FASTQ files, reuse existing name-sorted BAMs, or use a combination of both.

```text
Paired FASTQs → FastQC → fastp → FastQC → HISAT2 → BAM files
                                                    ↓
Existing name-sorted BAMs ───────────────────→ featureCounts
                                                    ↓
                                          MultiQC + DESeq2
```

The notebook contains an interface for entering project information, assigning samples and running the pipeline. Reference files and sequencing data are stored separately from the notebook.

## What you need

- A Mac, or a Windows computer running Ubuntu through WSL.
- Paired-end FASTQ files, existing name-sorted BAMs, or both.
- The pipeline notebook and the reference folder described below.
- Enough storage for the reference folder, input reads, trimmed reads, BAM files and results. If you use an external drive, keep it connected while the pipeline is running.

## Reference folder

Download and unzip the RNA-seq reference folder **[download link to be added]**. Place the resulting `references` folder somewhere with enough free space. You will enter the path to this folder in the notebook.

The reference folder must have this structure:

```text
references/
├── rnaseq_hg38/
│   └── hisat2_index/
│       └── hg38_tran/
│           ├── genome_tran.1.ht2
│           ├── genome_tran.2.ht2
│           ├── ...
│           └── genome_tran.8.ht2
└── funcotator_dataSources.v1.8.hg38.20230908g.chrfix/
    └── gencode/
        └── hg38/
            └── gencode.v43.annotation.REORDERED.gtf
```

The reference folder contains the hg38 HISAT2 index and the GENCODE v43 annotation used by the pipeline. The notebook expects these names and paths. Point it to the **parent `references` folder**, not to one of the folders inside it.

Mac example:

```text
/Users/yourname/references
```

Windows example when using WSL:

```text
/mnt/c/Users/YourName/references
```

---

## First-time setup: Mac

### 1. Install Miniforge

Download and install [Miniforge for macOS](https://github.com/conda-forge/miniforge#download). Choose the Apple Silicon installer for an M-series Mac or the x86_64 installer for an Intel Mac. Follow the installation prompts and allow it to initialize your shell. Close and reopen Terminal when the installation finishes.

### 2. Download the pipeline

On the repository page, select **Code → Download ZIP**. Unzip the download and place the folder somewhere convenient, such as the Desktop.

Open Terminal and go to that folder. For example:

```bash
cd ~/Desktop/RNA-seq-Pipeline
```

Use the name of your actual folder; a ZIP download may add `-main` to its name. You can also type `cd ` in Terminal, then drag the folder from Finder into the Terminal window and press Return.

### 3. Create and activate the environment

Copy the following command into Terminal:

```bash
conda create -n rna_pipeline --override-channels -c conda-forge -c bioconda --strict-channel-priority \
  python=3.11 jupyterlab ipykernel ipywidgets \
  fastqc fastp hisat2 samtools subread multiqc r-base r-ggplot2 bioconductor-deseq2
```

Accept the installation when prompted. When it finishes, activate the environment and add it to Jupyter:

```bash
conda activate rna_pipeline
python -m ipykernel install --user --name rna_pipeline --display-name "Python (rna_pipeline)"
```

### 4. Start JupyterLab

```bash
jupyter lab
```

JupyterLab will open in your browser. Open `rnaSeq_pipeline.ipynb` and select the **Python (rna_pipeline)** kernel. Keep the Terminal window open while you use the notebook.

---

## First-time setup: Windows

Use **Ubuntu through Windows Subsystem for Linux (WSL)** for the pipeline. Install the tools inside Ubuntu, rather than in regular Windows Command Prompt.

### 1. Install WSL and Ubuntu

Open **PowerShell as Administrator** and run:

```powershell
wsl --install
```

Restart your computer when prompted. Open **Ubuntu** from the Start menu and follow the prompts to create a Linux username and password. If Ubuntu is already installed through WSL, open it and continue to the next step. See Microsoft's [WSL installation instructions](https://learn.microsoft.com/en-us/windows/wsl/install) if needed.

### 2. Install Miniforge inside Ubuntu

In Ubuntu, download and install the Linux version of [Miniforge](https://github.com/conda-forge/miniforge#download). For a typical Intel or AMD Windows computer, run:

```bash
curl -L -o ~/Miniforge3.sh https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash ~/Miniforge3.sh
```

Follow the prompts and allow the installer to initialize your shell. Close and reopen Ubuntu when it finishes. For Windows on ARM, use the Linux aarch64 installer from the Miniforge download page instead.

### 3. Download the pipeline

On the repository page, select **Code → Download ZIP**, then unzip it in Windows. In Ubuntu, go to the unzipped folder. For example, if it is on your Windows Desktop:

```bash
cd /mnt/c/Users/YourName/Desktop/RNA-seq-Pipeline
```

Replace `YourName` and the folder name with your own. A ZIP download may add `-main` to the folder name. In WSL, Windows drives appear under `/mnt/`, so `C:\\Users\\YourName` becomes `/mnt/c/Users/YourName`.

### 4. Create and activate the environment

In Ubuntu, run:

```bash
conda create -n rna_pipeline --override-channels -c conda-forge -c bioconda --strict-channel-priority \
  python=3.11 jupyterlab ipykernel ipywidgets \
  fastqc fastp hisat2 samtools subread multiqc r-base r-ggplot2 bioconductor-deseq2
```

Accept the installation when prompted. When it finishes, run:

```bash
conda activate rna_pipeline
python -m ipykernel install --user --name rna_pipeline --display-name "Python (rna_pipeline)"
```

### 5. Start JupyterLab

```bash
jupyter lab
```

Open the JupyterLab link printed in Ubuntu if your browser does not open automatically. Open `rnaSeq_pipeline.ipynb` and select the **Python (rna_pipeline)** kernel. Keep the Ubuntu window open while you use the notebook.

---

## Using the pipeline

### 1. Open the notebook

Open Terminal on a Mac, or Ubuntu on Windows, and run:

```bash
conda activate rna_pipeline
jupyter lab
```

If JupyterLab does not open automatically, copy the first `http://localhost:...` link printed in the terminal and paste it into your browser. Open `rnaSeq_pipeline.ipynb` and select the **Python (rna_pipeline)** kernel. Keep the terminal open.

### 2. Enter project information

Run the first **two code cells** in order. The introductory text at the top is not a code cell. The setup form will appear:

![Project setup form](rna-readme-images/01-project-setup.png)

Enter your reads folder, results folder, run name and parent references folder. Select the experiment design, enter the number and names of your donors and conditions, and choose the library strandedness. Replace the example paths with your own. Then click **Save paths/design**.

### 3. Choose whether to reuse BAMs

![Condition input plan](rna-readme-images/02-input-plan.png)

- If you want to align all samples from FASTQs, select **Freshly align everything**.
- If you have name-sorted BAMs for every sample in a condition, select **Reuse BAMs** for that condition and enter the folder containing those files. Leave other conditions unchecked to process them from FASTQs.

The current version chooses reuse by **condition**. A reused BAM must correspond to the exact sample and end in `.name_sorted.bam`. Even if every sample uses a BAM, the current interface requires at least one FASTQ in the reads folder.

Click **Save condition input plan**.

### 4. Assign files to samples

![Sample input table](rna-readme-images/03-assign-samples.png)

For each row, select either the matching **name-sorted BAM** or the matching **R1 and R2 FASTQ files**, depending on the input plan. Check that the files match the sample, donor and condition in that row, then click **Save samples.csv**.

A summary will appear:

![Saved sample summary](rna-readme-images/04-saved-summary.png)

### 5. Run the pipeline

Run the remaining three code cells in order. The **Run pipeline** form will appear:

![Pipeline run controls](rna-readme-images/05-run-pipeline.png)

1. Choose the number of **threads** and whether to run FastQC on the raw FASTQs.
2. Click **Load conditions from samples.csv**, then select the **baseline condition** for differential expression.
3. Select the **DESeq2 design** that matches your experiment: unpaired groups or paired samples from the same donors. Auto chooses based on the donor IDs; confirm it matches your design.
4. Click **Run RNA-seq Pipeline**. Keep JupyterLab, the terminal and any external drive open and connected until the run finishes.
