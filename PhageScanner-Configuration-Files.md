# Overview

Each pipeline in PhageScanner utilizes a [YAML](https://en.wikipedia.org/wiki/YAML) configuration file to enhance modularity and extensibility. This flexibility allows users to tailor the system to detect various classes of proteins according to specific needs. For instance, if there is a need to predict both toxic proteins and locate Phage Virion Proteins (PVPs), users can simply set up one configuration for each category. During the prediction process, separate configuration files can direct to the corresponding model files. It's also straightforward to focus on a single class, like PVP or toxic proteins, using just one configuration file per class.

This guide provides an overview of the configuration files and their practical applications. Example configurations can be found in the repository here: [PhageScanner/configs](https://github.com/Dreycey/PhageScanner/tree/master/configs)

## Basic Example

Below is a basic configuration example for predicting whether a protein is a Phage Virion Protein (PVP). It's important to note that a single configuration file can serve all three pipelines.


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

In this YAML file, there are three main sections: (1) `clustering`, (2) `classes`, and (3) `models`. The `clustering` section details how proteins are grouped after being downloaded. The `classes` section defines the target classes for the model and specifies which proteins fit into each category using queries to Uniprot and/or Entrez. The `models` section outlines which models to train and which feature extractors to use, with an example here of an SVM model, named "PVP-SVM (SVM)", utilizing five different feature types listed in the `features` section.

### The "clustering" section
As mentioned, this section contains information regarding how the proteins are grouped (i.e. clustered) after having been downloaded. The proteins are clustered to prevent duplicates from showing up in both the testing and training datasets (the CDHIT command line tool is used to perform this operation). There are three subsections that need to be specified here:

- `deduplication-threshold` (int) - This is the threshold used for removing duplicates. If the this is set to 100, then any proteins that share the exact same sequence identity will be removed. If 90, then any proteins that share more than 90% sequence identity will be removed, leaving only one.  (we recommend `100`)
- `clustering-percentage` (int) - This threshold is applied *after* the deduplication threshold for clustering proteins into groups. This parameter is used to restrict the sequence similarity between proteins in different partitions so the testing and training datasets don't share similar proteins. This should be lower than the deduplication threshold. (we recommend `90`)
- `k_partitions` (int) - This parameter specifies the number of partitions that need to be created for [k-fold cross validation](https://en.wikipedia.org/wiki/Cross-validation_(statistics)) during the training pipeline. Increasing this size amounts to allowing for more training data to be used during model training iteration, though it increases the amount of time to train since each model is tested. (we recommend `5` or `10`)

### The "classes" section

### The "models" section

# Options for feature extractors
There are many feature extractors available in the PhageScanner pipeline. This allows for easily testing different features with the available models. In addition, this gives a lot of flexibility in reproducing other models used in the literature. The table below outlines the feature extractors available in PhageScanner, and each feature extractor can be combined as shown in the example. Of note, the vectors returned from each feature extractor are concatenated to create the final vector used for each model. Therefore, adding too many features should also be considered in advance. 


| Name                             | Config Specifier     | Vector Size                     | Description                                                                                     |
|----------------------------------|----------------------|---------------------------------|-------------------------------------------------------------------------------------------------|
| Amino Acid Composition           | `AAC`                | 20                              | Calculates the frequency of each amino acid in the protein.                                      |
| Dipeptide Composition            | `DPC`                | 400 (20x20)   (optional parameter: `gap_size`)                  | Analyzes the frequency of two adjacent amino acids, optionally separated by a specified gap.    |
| Tripeptide Composition           | `TPC`                | 8000 (20x20x20)                | Measures the frequency of tripeptides, i.e., sequences of three consecutive amino acids.        |
| Isoelectric Point                | `ISO`                | 1                               | Determines the isoelectric point of a protein, indicating at which pH it carries no net charge. |
| Pseudo-Amino Acid Composition    | `PSEUDOAAC`          | Variable (20+ custom features)  | Calculates a modified amino acid composition that includes additional biological information.   |
| Atomic Composition               | `ATC`                | 5 (C, H, N, O, S)               | Computes the frequency of various atoms present within the protein's amino acids.               |
| Composition, Transition, Distribution | `CTD`         | Variable                        | Analyzes the composition, transition, and distribution of amino acid properties in a protein.   |
| Protein Chemical Properties      | `PCP`                | 10+ based on specific properties| Extracts a profile of chemical properties like hydrophobicity and charge from the protein.      |
| Chemical Features                | `CHEMFEATURES`       | 16+ based on complex attributes | Obtains a wide range of chemical and physical properties of the protein.                        |
| Sequential One-Hot               | `SEQUENTIALONEHOT`   | 2000x20 (or sequence length x 20)| Generates a one-hot encoded matrix representing the protein sequence for deep learning models.  |
| Hashed Sequence                  | `HASH_SEQ`           | Configurable (e.g., 50)         | Creates a hashed feature vector of the protein sequence to manage large data efficiently.       |
| Protein Sequence                 | `PROTEINSEQ`         | Sequence length                 | Returns the raw sequence of the protein without any transformation.                             |

# Options for Models

| Name                    | Model Specifier       | Architecture Description                                                                                           |
|-------------------------|-----------------------|--------------------------------------------------------------------------------------------------------------------|
| Support Vector Machine  | `SVM`                 | **Library:** Scikit-Learn. A pipeline that standardizes data using `StandardScaler` and then applies an `SVC` with probability estimates enabled. |
| Feedforward Neural Network | `FFNN`            | **Library:** Keras. Consists of an input layer, three dense layers with 100 and 200 units respectively, ReLU activation, and dropout layers for regularization, ending in a softmax output layer. |
| Multinomial Naive Bayes | `MULTINAIVEBAYES`     | **Library:** Scikit-Learn. Utilizes the `MultinomialNB` classifier, suitable for classification with discrete features. |
| Gradient Boosting       | `GRADBOOST`           | **Library:** Scikit-Learn. Utilizes `GradientBoostingClassifier` with parameters set for learning rate, number of estimators, and tree depth. |
| Random Forest           | `RANDOMFOREST`        | **Library:** Scikit-Learn. Employs the `RandomForestClassifier` with specified maximum tree depth and random state control for reproducibility. |
| BLAST                   | `BLAST`               | **Library:** Custom BLASTWrapper. Uses local BLAST installations to compare sequences against a database, not a typical ML model but used for sequence classification. |
| Logistic Regression     | `LOGREG`              | **Library:** Scikit-Learn. Implements `LogisticRegression` with multi-class set to 'ovr' (one-vs-rest) for binary classification. |
| Convolutional Neural Network | `CNN`            | **Library:** Keras. Built with a `Conv1D` layer followed by `MaxPooling1D`, `BatchNormalization`, and `Flatten` layers. It also includes dense layers with dropout and L1 regularization, ending in a softmax output layer for classification. |
| Recurrent Neural Network| `RNN`                 | **Library:** Keras. Features an `LSTM` layer for sequence processing, followed by dense layers with a large number of units (1000, 100), and concludes with a softmax layer for output. |

