# Welcome to the PhageScanner Wiki

Thank you for exploring PhageScanner! This wiki acts as the official documentation, offering detailed guidance on installation, configuration, and utilization of the tool. As PhageScanner continues to evolve, this documentation will be updated to reflect new features and enhancements. For users eager to dive in, the [Quick Start Guide](https://github.com/Dreycey/PhageScanner/wiki/Quick-Start) provides a streamlined approach to get up and running quickly.

## Installation Requirements and Recommendations
**NOTE**: PhageScanner is specifically designed for 64-bit macOS and Ubuntu Linux platforms. Windows users can still engage with PhageScanner through alternative methods due to dependencies on certain tools like cd-hit, phanotate, and megahit that have specific C++ requirements not native to Windows environments.

- For a traditional installation, follow the detailed steps in the [PhageScanner Installation Guide](https://github.com/Dreycey/PhageScanner/wiki/Installation-guide-for-PhageScanner).
- Windows users are recommended to utilize the Docker image provided for ease of setup or install the Ubuntu Windows Subsystem for Linux (WSL) to create a compatible environment.

## Comprehensive Guide to PhageScanner Pipelines
PhageScanner is structured around three primary pipelines, each designed to integrate smoothly into the next, facilitating a comprehensive workflow from data preparation to detailed genomic analysis:

1. **Database Pipeline**: This initial stage involves constructing a robust database of proteins. Essential for the later stages, this database supports the training and application of machine learning models by providing a well-curated foundation of protein sequences.
   - [Build the Local Database of Proteins](https://github.com/Dreycey/PhageScanner/wiki/Building-the-Local-Database-of-proteins)

2. **Training Pipeline**: At this stage, machine learning models are trained using the data prepared in the previous step. This pipeline is critical for developing models capable of accurately predicting protein classes based on their sequences.
   - [Training and Testing ML Models](https://github.com/Dreycey/PhageScanner/wiki/Training-and-Testing-ML-models)

3. **Prediction Pipeline**: The final pipeline uses the trained models to annotate new genomes or metagenomics datasets, applying the insights gained from the training to practical, real-world datasets.
   - [Run on Metagenomic Data, Genomes, or Proteins](https://github.com/Dreycey/PhageScanner/wiki/Run-on-metagenomic-data,-genomes-or-proteins)

Each pipeline allows for significant customization through configuration files, enabling researchers to tailor PhageScanner’s functionality to meet specific scientific needs, from discovering novel protein functions to detailed genomic annotations.

## Configuration Flexibility
Configuring PhageScanner is pivotal for leveraging its full potential. Configuration files dictate how proteins are classified, which models are employed, and the specifics of the feature extraction process:

- **Configuration Files Guide**: Learn how to set up and modify these files to customize the prediction and training processes, adapting PhageScanner to various research requirements and experimental setups.
  - [PhageScanner Configuration Files](https://github.com/Dreycey/PhageScanner/wiki/PhageScanner-Configuration-Files)

This enhanced documentation is designed to facilitate a deeper understanding and more effective use of PhageScanner, supporting both new users and seasoned researchers in the field of bioinformatics.
