Thank you for your interest in PhageScanner! This wiki contains information on installing and running the tool, in addition to examples of usage. Overall, this wiki can be used as the official documentation for the tool and will improve over time. If you'd like to quickly get started without visiting the other Wiki pages, please visit the [Quick Start Guide](https://github.com/Dreycey/PhageScanner/wiki/Quick-Start) Wiki page first.

## **Installation**
**NOTE**: PhageScanner is only available on 64-bit macos and Ubuntu linux. To run the tool on windows, we recommend using the provided Docker image OR installing the *Ubuntu* Windows Subsystem for Linux (WSL). This limitation is due to some of the underlying tools PhageScanner uses, including: cd-hit, phanotate, and megahit. These all have C++ dependencies that are not inherently available on windows.

* [PhageScanner Installation Guide](https://github.com/Dreycey/PhageScanner/wiki/Installation-guide-for-PhageScanner)

## **Using Each Pipeline**
There are three fundamental pipelines in the PhageScanner tool. Each of these pipelines feeds into the next: (1) Download the training dataset, (2) Training the machine learning models, (3) Using the models to annotate genomes and metagenomics datasets. Each pipelines is configurable to allow end-users extreme flexibility in creating new models to predict new variations of protein classes (ex. "Toxic Protein", "Phage Virion Protein", "Lysogenic").

* [Step 1 - Database Pipeline](https://github.com/Dreycey/PhageScanner/wiki/Building-the-Local-Database-of-proteins)
* [Step 2 - Training Pipeline](https://github.com/Dreycey/PhageScanner/wiki/Training-and-Testing-ML-models)
* [Step 3 - Predict Pipeline](https://github.com/Dreycey/PhageScanner/wiki/Run-on-metagenomic-data,-genomes-or-proteins)

Each pipeline also allows for using configuration files which allow for the flexibily defining the protein classes to predict, and the models and feature extractors to use. See the below page for information on how to set up and use these configuration files:

* [Step 0 - Configuration Files](https://github.com/Dreycey/PhageScanner/wiki/PhageScanner-Configuration-Files)