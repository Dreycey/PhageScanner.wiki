# Overview
The training pipeline is used to train the models after the database pipeline has downloaded and partitioned the protein classes. The goal of this pipeline is to allow for testing many different models and the features for each model (via the configuration file). 

# Basic Usage   
```
python phagescanner.py predict -c Path/To/Config.yaml -o path/to/output/directory/ -t ("reads", "genome", or "protein") -n name_for_files_<classname> -i <input file> -v debug
```

# Examples

- multiclass pvps
```
python phagescanner.py train -c configs/multiclass_pvps/training_multiclass.yaml -o training_output -n TRAIN -v debug
```

- binary pvps
```
python phagescanner.py train -c configs/binary_pvps/training_binary.yaml -o binary_training_output -n TRAIN -v debug
```

- toxin proteins
```
python phagescanner.py train -c configs/phage_toxins/training_toxins.yaml -o phagetoxin_training -n TRAIN -v debug
```

- testing different features using baseline, logistic regression model
```
python phagescanner.py train -c configs/multiclass_pvps/feature_testing.yaml -o feature_testing -n TRAIN -v debug
```