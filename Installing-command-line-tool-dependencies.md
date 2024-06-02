# Overview
There are several command line tools that PhageScanner uses within the pipeline. Some of these tools are made to be used on Unix systems (many bionformatics tools are made for HPC), so this guide attempts to outline the steps for multiple operating systems. The tools needed are as follows:

1. CD-HIT - used in the `database` pipeline to cluster proteins to ensure duplicates are not used during testing and training.
2. BLAST - Blast is used as a pseudo model in both the `train` and `predict` pipelines.
3. Megahit - Used for assembling read in the `predict` pipeline.
4. Phanotate - Used to find open reading frames in the `predict` pipeline.

This guide contains directions for installing each of these dependencies for Mac, Linux, and Windows.
- Installation Directions for Linux and Mac
    - [Using miniconda](https://github.com/Dreycey/PhageScanner/wiki/Installing-command-line-tool-dependencies#using-anaconda)
- Installation Directions for Windows
    - [Using Linux Subsystem for Windows (WSL)](https://github.com/Dreycey/PhageScanner/wiki/Installing-command-line-tool-dependencies#using-anaconda)
    - [Using Docker to install tools](https://github.com/Dreycey/PhageScanner/wiki/Installing-command-line-tool-dependencies#using-anaconda)

# Installing dependencies for Linux/Mac

## Using Anaconda
If you are using a mac or linux operating system (or WSL/WSL2), then anaconda one of the easiest ways to install the command line tool dependencies. To begin, follow the directions for [installing miniconda](https://docs.anaconda.com/free/miniconda/miniconda-install/). From there, create a new [virtual environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) (i.e. `conda create -n phagescanner python==3.12.3`) and install the following tools. Of note, you can also download the direct dependencies using this environment (i.e. in the root directory, run `python -m pip install -r requirements.txt`). Then the tool can be used from this environment. 

**CD-HIT**
- Using Conda ([see CDHIT package here](https://anaconda.org/bioconda/cd-hit))
```
conda install bioconda::cd-hit
```

**BLAST**
- using Conda ([see BLAST package here](https://anaconda.org/bioconda/blast))
```
conda install bioconda::blast
```

**Megahit**
- using Conda ([see Megahit package here](https://anaconda.org/bioconda/megahit))
```
conda install bioconda::megahit
```

**PHANOTATE**
- using Conda ([see Phanotate package here](https://anaconda.org/bioconda/phanotate))
```
conda install bioconda::phanotate
```

# Installing dependencies for Windows
There are couple of ways we recommend using PhageScanner on Windows. One method is to download the Windows Linux Subsystem (WSL) or to create a docker container for the dependencies. This guide walks through both of these options. 

## Windows Subsystem for Linux (WSL)

1. Download the Windows Linux Subsystem (WSL) with Ubuntu 22.00.0+ [follow directions here](https://learn.microsoft.com/en-us/windows/wsl/install). 
2. Install the dependencies using the Linux and Mac directions above. Make sure to follow the steps to verify the dependencies have been correctly installed.
3. Download python v12 and PhageScanner. Install Phage scanner using `python -m pip install -r requirements.txt` from the root directory.
4. From there, everything should be set! You can start testing the examples.

## Create a Docker Image for each dependency.

1. Follow the directions to [Install docker](https://docs.docker.com/desktop/install/windows-install/). Here we used WSL2 to install docker (instead of Hyper-V), but both should work as intended.
2. Create a docker image for each tool:
    - [CDHIT Docker](https://hub.docker.com/r/weizhongli1987/cdhit/tags)
        - Install: `docker pull weizhongli1987/cdhit:4.8.1`
        - Install Test: `docker run --rm weizhongli1987/cdhit:4.8.1 cd-hit -h`
    - [Megahit](https://hub.docker.com/r/vout/megahit#!)
        - Install: `docker pull vout/megahit`
        - Initial Test: `docker run --rm vout/megahit --version`
        - Test: `docker run --rm -v C:/Path/To/PhageScanner/examples:/input -v C:/path/to/output/directory:/output vout/megahit -r /input/GCF_000912975.1_ViralProj227117_genomic.fna -o /output/run1`
    - [BLAST Docker](https://hub.docker.com/r/staphb/blast)
        - Install: `docker pull staphb/blast`
    - [Phanotate Docker](https://hub.docker.com/r/nanozoo/phanotate/tags)
        - Install: `docker pull nanozoo/phanotate:1.2.2--0712b1b`
3. enable using the docker images each of the pipelines. [To be continued]
