# Overview
The training pipeline is used to train the models after the database pipeline has downloaded and partitioned the protein classes. The goal of this pipeline is to allow for testing many different models and the features for each model (via the configuration file). The input for PhageScanner is a genome, set of genomes, or a metagenomic dataset. Therefore, the only input for the models are the primary protein sequences gleaned from the DNA sequences. To expand the potential of the models, different features are extracted from the primary sequence of the protein. PhageScanner has many different feature extractors built-in and these feature extractors can be swapped and tested for any of the models specified.

# Basic Usage   
```
python phagescanner.py train -c Path/To/Config.yaml \
                             -o path/to/output/directory/ \
                             --database_csv_path <path to database CSV files> \
                             -v debug
```

# Minimal Configuration File Requirements
While the same configuration file can be used for all three pipelines, this pipeline requires a configuration file specifications:

1. **The model type to build and the feature extractors to use.** The training pipeline allows for building and testing many different models, as well as feature extractors. The configuration file needs to know which model to use, the feature extractors to use, and the name you'd like to give each model.
2. **The dataset (i.e. output of the database pipeline).** This portion of the config requires specifying the output of the database pipeline to specify what the protein classes are and the location for those proteins.

The below example shows a general example of this configuration file: 
```yaml
classes:
  - name: KnownToxin
    uniprot: '(bacteriophage AND reviewed: true AND ((go:0090729)) OR ("Cholera toxin" AND CTX) OR ("exotoxin C" AND (go:0090729)) OR ("exotoxin A" AND "(SpeA)" AND (go:0090729)) OR ("Verotoxin" OR "shiga-like toxin" AND (go:0090729)) OR ("Botulinum toxin" AND (go:0090729)) OR ("Diphtheria toxin" AND (go:0090729)) OR ("Toxic shock" AND (go:0090729)) OR ("Ctx" AND (go:0090729)) OR ("Shiga toxin Stx" AND (go:0090729)) OR (bacteriophage AND (go:0090729)))'
  - name: Non-Toxin
    uniprot: 'bacteriophage NOT (go:0090729) AND reviewed: true'
models:
  - name: "BLAST"
    model_info:
      model_name: "BLAST"
      sequential: false
    features:
      - name: "PROTEINSEQ" # only option for blast
  - name: "Baseline Model - Logistic Regression"
    model_info:
      model_name: "LOGREG"
      sequential: false
    features: # Options: "AAC", "DPC", "ISO", "PSEUDOAAC", "ATC", "CTD"
      - name: "DPC"
        parameters: # DPC must have 'gap_size' parameter. 0 for regular DPC
          gap_size: 0
```

# Examples

- **Binary PVPs.** This is the common example of splitting proteins into being either Phage Virion Proteins (PVPs) or not. 
```
python phagescanner.py train -c configs/binary_pvps_config.yaml -o binary_training_output -db ./binary_database/ -v debug
```

- **Multiclass PVPs.** This is example with splitting the Phage Virion Proteins (PVPs) into multiple classes for higher granularity than the binary approach.
```
python phagescanner.py train -c configs/multiclass_config.yaml -o training_output -db ./multiclass_database/ -v debug
```
- testing different features using baseline, logistic regression model, for the multiclass PVPs.
```
python phagescanner.py train -c configs/feature_testing_config.yaml -o feature_testing -db ./multiclass_database/ -v debug
```


- **Toxin proteins.** This example shows the flexibility of the pipeline, which extends far beyond only PVPs. For example, one may want to know if a phage genome contains any toxins in order to develop a safe phage therapy cocktail.
```
python phagescanner.py train -c configs/phagetoxins_config.yaml -o phagetoxin_training -db ./toxin_database/ -v debug
```