2. Training and Test ML models
    - Basic usage
    ```
    python phagescanner.py train -c Path/To/Config.yaml -o path/to/output/directory/ -n name_for_files_<classname> -v debug
    ```
    - Example (multiclass pvps)
    ```
    python phagescanner.py train -c configs/multiclass_pvps/training_multiclass.yaml -o training_output -n TRAIN -v debug
    ```
    - Example (binary pvps)
    ```
    python phagescanner.py train -c configs/binary_pvps/training_binary.yaml -o binary_training_output -n TRAIN -v debug
    ```
    - Example (toxin proteins)
    ```
    python phagescanner.py train -c configs/phage_toxins/training_toxins.yaml -o phagetoxin_training -n TRAIN -v debug
    ```
    - Example (testing different features using baseline, logistic regression model)
    ```
    python phagescanner.py train -c configs/multiclass_pvps/feature_testing.yaml -o feature_testing -n TRAIN -v debug
    ```