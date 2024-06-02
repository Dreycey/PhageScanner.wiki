Thank you for your interest in PhageScanner! This wiki contains information on installing and running the tool, in addition to examples of usage. Overall, this wiki can be used as the official documentation for the tool and will improve over time.

## **Installation**
**NOTE**: PhageScanner is only available on 64-bit macos and Ubuntu linux. To run the tool on windows, we recommend installing the *Ubuntu* Windows Subsystem for Linux (WSL). This limitation is due to some of the underlying tools PhageScanner uses, including: cd-hit, phanotate, and megahit. These all have C++ dependencies that are not inherently available on windows.

* [Installing Command Line Tool Dependencies](https://github.com/Dreycey/PhageScanner/wiki/Installing-command-line-tool-dependencies)

## **Using Each Pipeline**

* [Step 1 - Database Pipeline](https://github.com/Dreycey/PhageScanner/wiki/Building-the-Local-Database-of-proteins)
* [Step 2 - Training Pipeline](https://github.com/Dreycey/PhageScanner/wiki/Training-and-Testing-ML-models)
* [Step 3 - Predict Pipeline](https://github.com/Dreycey/PhageScanner/wiki/Run-on-metagenomic-data,-genomes-or-proteins)