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
    - [Using Docker to install PhageScanner (and dependencies)](https://github.com/Dreycey/PhageScanner/wiki/Installing-command-line-tool-dependencies#using-docker-to-install-phagescanner)
    - [Using Linux Subsystem for Windows (WSL)](https://github.com/Dreycey/PhageScanner/wiki/Installing-command-line-tool-dependencies#using-anaconda)

# Installing dependencies for Linux/Mac

## Using Anaconda
If you are using a mac or linux operating system (or WSL/WSL2), then anaconda one of the easiest ways to install the command line tool dependencies. To begin, follow the directions for [installing miniconda](https://docs.anaconda.com/free/miniconda/miniconda-install/). From there, create a new [virtual environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) (i.e. `conda create -n phagescanner python==3.12.3`) and install the following tools. Of note, you can also download the direct dependencies using this environment (i.e. in the root directory, run `python -m pip install -r requirements.txt`). Then the tool can be used from this environment. 

**CD-HIT** ([see CDHIT package here](https://anaconda.org/bioconda/cd-hit))
```
conda install bioconda::cd-hit
```

**BLAST** ([see BLAST package here](https://anaconda.org/bioconda/blast))
```
conda install bioconda::blast
```

**Megahit** ([see Megahit package here](https://anaconda.org/bioconda/megahit))
```
conda install bioconda::megahit
```

**PHANOTATE** ([see Phanotate package here](https://anaconda.org/bioconda/phanotate))
```
conda install bioconda::phanotate
```

# Installing dependencies for Windows
There are couple of ways we recommend using PhageScanner on Windows. One method is to download the Windows Linux Subsystem (WSL) or to create a docker container for the dependencies. This guide walks through both of these options. 

## Using Docker to Install PhageScanner

### Using the Docker image host on DockerHub
PhageScanner is host on DockerHub at [https://hub.docker.com/r/dreyceyalbin/phagescanner](https://hub.docker.com/r/dreyceyalbin/phagescanner). This allows for easily downloading the Docker image and running the tool after installing Docker. This is the easiest way to start using PhageScanner, especially on Windows.

PhageScanner is available on [DockerHub](https://hub.docker.com/r/dreyceyalbin/phagescanner), simplifying its deployment on Windows:

* Download the Docker image:
```
docker pull dreyceyalbin/phagescanner
```

* Verify the installation:
```
docker run --rm dreyceyalbin/phagescanner --help
```

### Building Docker image locally
The docker image can be built locally to allow for more flexibility. There are two steps involved in this process:

* Navigate to the `Docker/` directory and build the image:
```
docker build -t dreyceyalbin/phagescanner .
```

* Test the image:
```
docker run --rm dreyceyalbin/phagescanner --help
```

## Windows Subsystem for Linux (WSL)
Another option is using the Windows Subsystem for Linux:

1. Install WSL with Ubuntu 22.00.0+ [following these directions.](https://learn.microsoft.com/en-us/windows/wsl/install). 
2. Install the dependencies using the Linux and Mac directions above. Make sure to follow the steps to verify the dependencies have been correctly installed.
3. Install Python v12 and PhageScanner:
    - Install Phage scanner using `python -m pip install -r requirements.txt` from the root directory.

After these steps, your system should be ready to test the examples provided by PhageScanner.
