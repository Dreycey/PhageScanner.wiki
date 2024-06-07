# Overview
Each pipeline uses a [YAML](https://en.wikipedia.org/wiki/YAML) configuration file to allow for modularity and extensibility in usage. In other words, PhageScanner can be used to detect many different categories/classes of proteins specified by an end-user. For example, if someone wants to predict toxic proteins AND see where the Phage Virion Proteins are, no problem. In this toy example, there would be one configuration for toxic proteins and another for PVPs. Then, during prediction, a separate configuration file can point to each model file. If one just want's to predict a specific class (PVP OR Toxic), this is also very easy. One configuration file can be used for each pipeline.

This guide walks through the configuration files and how they can be used. Examples can be found in the repository here: [PhageScanner/configs](https://github.com/Dreycey/PhageScanner/tree/master/configs)

## 