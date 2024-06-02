# Overview
The prediction pipeline is used to annotate input genomes, metagenomic data, or proteins. This pipeline represents the ultimate goal and uniqueness of the tool: predict PVPs or other protein classes given DNA sequences as input. Most other machine learning tools are heavily focused on being able to only annotate proteins, where the utility of the models are not wrapped into a pipeline. This is the gap that PhageScanner fills. 

# Basic Usage

Required Arguments:
```
python phagescanner.py predict -c Path/To/Config.yaml \
                               -o path/to/output/directory/ \
                               -t ("reads", "genome", or "protein") \
                               -n name_for_files_<classname> \
                               -i <input file> \
                               --training_output <path to training output directory>
```

Optional Arguments:
```
python phagescanner.py predict -c Path/To/Config.yaml \
                               -o path/to/output/directory/ \
                               -t ("reads", "genome", or "protein") \
                               -n name_for_files_<classname> \
                               -i <input file> \
                               --training_output <path to training output directory> \
                               --megahit_path <path to megahit exe> [Default: 'megahit']
                               --phanotate_path <path to phanotate.py> [Default: 'phanotate.py'] \
                               --probability_threshold [Default: 0.5]
                               -v debug
```

- **The cuttoff probability threshold.** The probability threshold cutoff allows for introducing a threshold on the confidence for the predictions. A lower cutoff allows for predictions even if a class has a low probability (i.e. sensitivity), while a higher threshold allows for increased certainty in the annotation (i.e. precision). 

# Configuration File
While the same configuration file can be used for all three pipelines, the prediction pipeline takes requires the following to be specified in the configuration file:

1. **The models and feature extractors to be used for annotation.** After having trained the models during the training pipeline, we now aim to use them as a tool toward annotating genomic data (i.e. assembled genomes and/or sequencing data). Therefore, the prediction pipeline requires knowing both the location of the trained models (saved locally), the mapping from index to protein class, and the feature extractors being used (order matters). 
2. **The protein classes.** The protein classes are used to create a mapping between the ouptut vector and the class name.

**Example:**
```
classes:
  - name: PVP
  - name: non-PVP
models:
  - name: "PhANNs (FFNN)"
    model_path: "training_output/PhANNs (FFNN)" # local path.
    index2class_file: "training_output/index2class_name.csv" # local path.
    model_info:
      model_name: "FFNN"
      sequential: false
    features: # Options: "AAC", "DPC", "ISO", "PSEUDOAAC", "ATC", "CTD"
      - name: "DPC"
        parameters: # DPC must have 'gap_size' parameter. 0 for regular DPC
          gap_size: 0
      - name: "DPC"
        parameters: # DPC must have 'gap_size' parameter. 0 for regular DPC
          gap_size: 2
```

# Examples

- **Genomes.** Full genomes can be used as input. For example, an assembled bacteriophage genome.
```
python phagescanner.py predict -t "genome" -c configs/multiclass_config.yaml -o prediction_output -n "OUTPREFIX" -i examples/GCF_000912975.1_ViralProj227117_genomic.fna -v debug
```

- **Reads.** If sequencing reads (metagenomic, for example) may have proteins of interest, then these will be assembled and scanned. 
```
python phagescanner.py predict -t "reads" -c configs/multiclass_config.yaml -o prediction_output -n "OUTPREFIX" -i examples/test_c100000_n10_e0.0.fq -v debug
```

- **Proteins.** This is an example using a fasta file with proteins. Each protein is given a specific example.
```
python phagescanner.py predict -t "protein" -c configs/multiclass_config.yaml -o prediction_output -n OUTPREFIX -i examples/Phage_Collar_proteins.fa -v debug
```