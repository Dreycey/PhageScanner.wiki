# Overview
Each pipeline uses a [YAML](https://en.wikipedia.org/wiki/YAML) configuration file to allow for modularity and extensibility in usage. In other words, PhageScanner can be used to detect many different categories/classes of proteins specified by an end-user. For example, if someone wants to predict toxic proteins AND see where the Phage Virion Proteins are, no problem. In this toy example, there would be one configuration for toxic proteins and another for PVPs. Then, during prediction, a separate configuration file can point to each model file. If one just want's to predict a specific class (PVP OR Toxic), this is also very easy. One configuration file can be used for each pipeline.

This guide walks through the configuration files and how they can be used. Examples can be found in the repository here: [PhageScanner/configs](https://github.com/Dreycey/PhageScanner/tree/master/configs)

## Basic Example

Here we will walk through a basic config example used to predict if a protein is a Phage Virion Protein (PVP) or not. It should be noted that one configuration file can be used for all three pipelines. 

```yaml
clustering:
  deduplication-threshold: 100
  clustering-percentage: 90
  k_partitions: 5 # number of partitions in k-fold cross validation
classes:
  - name: PVP
    uniprot: "capsid AND cc_subcellular_location: virion AND reviewed: true"
    entrez: "bacteriophage[Organism] AND ((shaft[Title] OR sheath[Title]) AND tail[Title]) OR head-tail[Title] OR tail fiber[Title] OR portal[Title] OR minor tail[Title] OR major tail[Title] OR baseplate[Title] OR minor capsid[Title] OR major capsid[Title])"
  - name: non-PVP
    uniprot: "capsid NOT cc_subcellular_location: virion AND reviewed: true"
    entrez: "bacteriophage[Organism] NOT (bacteriophage[Organism] AND ((shaft[Title] OR sheath[Title]) AND tail[Title]) OR head-tail[Title] OR tail fiber[Title] OR portal[Title] OR minor tail[Title] OR major tail[Title] OR baseplate[Title] OR minor capsid[Title] OR major capsid[Title]))"
models:
  - name: "PVP-SVM (SVM)"
    model_info:
      model_name: "SVM"
      sequential: false
    features: # Options: "AAC", "DPC", "ISO", "PSEUDOAAC", "ATC", "CTD"
      - name: "DPC"
        parameters: # DPC must have 'gap_size' parameter. 0 for regular DPC
          gap_size: 0
      - name: "AAC"
      - name: "ATC"
      - name: "CTD"
      - name: "PCP"
```

There are three primary fields in the YAML file: (1) `clustering`, (2) `classes`, and (3) `models`.