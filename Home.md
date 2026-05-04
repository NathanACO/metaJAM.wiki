Welcome to the metaJAM wiki!

**metaJAM** was designed to be a simplified, scalable, reproducible, and user-friendly Nextflow pipeline to address metagenomic analyses of ancient DNA, specifically designed for eukaryote detection. 

In this pipeline you will recieve up-to-date tools for ancient metagenomic analysis, paired with different diagnostic and visualization plots to help you to better understand the taxonomic composition of your samples.

It has been designed to run on different HPC systems and requires only a previous installation of Nextflow (https://www.nextflow.io/) dependencies together with conda (https://conda.io) for software version control.

The pipeline can run either from start to finish, or from any intermediate step with the provision of a list of correctly-formatted input files. It also supports parallel execution, enabling simultaneous analysis of multiple ancient eDNA samples. You could also insert intermediate inputs to run together with the batch of samples that starts from the process before the inserted step, which provides maximum flexibility.

We strongly advise users to investigate the first few Nextflow outputs for a given project and then adjust their settings to optimize performance, as resource demands will vary with different HPC cluster, sample, and database configurations.  