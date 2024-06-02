There are several command line tools that PhageScanner uses within the pipeline:

1. CD-HIT - used in the `database` pipeline to cluster proteins to ensure duplicates are not used during testing and training.
2. BLAST - Blast is used as a pseudo model in both the `train` and `predict` pipelines.
3. Megahit - Used for assembling read in the `predict` pipeline.
4. Phanotate - Used to find open reading frames in the `predict` pipeline.

Each of these tools can be installed in several ways. Below we show different methods for installing each of these tools.

#### CD-HIT
- Using Conda ([see CDHIT package here](https://anaconda.org/bioconda/cd-hit))
```
conda install bioconda::cd-hit
```

#### BLAST
- using Conda ([see BLAST package here](https://anaconda.org/bioconda/blast))
```
conda install bioconda::blast
```

#### Megahit
- using Conda ([see Megahit package here](https://anaconda.org/bioconda/megahit))
```
conda install bioconda::megahit
```

#### PHANOTATE
This is installed as part of the pip install (i.e. in the `requirements.txt` file)
