Welcome to the metaJAM wiki!

**metaJAM** was designed to be a simplified, scalable, reproducible and user-friendly Nextflow pipeline to address metagenomic analyses of ancient DNA, specifically designed for eukaryote detection. 

In this pipeline you will retrieve up-to-date tools for ancient metagenomic analysis and database creation, that we associate with different diagnostic and visualization plots to help you to better understand the taxonomic composition of your samples.

It has been designed to run different HPC systems with only one command line, requiring only a previous installation Nextflow dependencies together with Conda (https://conda.io) and Docker (https://www.docker.com) containerized environment systems.

The pipeline can run either from start to finish, or from any intermediate step as long as correct input files are provided. It also supports parallel execution, enabling simultaneous analysis of multiple ancient eDNA samples.
We also strongly advise to investigate the first Nextflow runs in order to refine and optimize performance and runtime, depending to your HPC cluster, samples and databases. 