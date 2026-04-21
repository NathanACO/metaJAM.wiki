To run metaJAM efficiently you can either download the latest version on the metaJAM GitHub webpage, or using git clone
https://github.com/NathanACO/metaJAM.git

Please ensure that you have Nextflow installed on your HPC cluster, along with Conda and Docker (Apptainer/Singularity) container.

Once running Nextflow, you will not have to create or install any Conda environments or Cocker containers as Nextflow will handle that for you automatically.

After the first run, metaJAM will create different folders relative to the different steps of the pipeline, where the files will be stored:
- 00_Samples_prefix -> Containing files with list of processed samples at each step 
- 01_fastp -> Containing trimmed and merged pair-end read files
- 02_sga/02_prinseq -> Containing read files where low-complexity sequences have been removed
- 03_kraken_gtdb -> Containing the unclassified and classified microbial read files
- 04_mapping -> Containing the mapped and unmapped read files
- 05_filtering -> Containing the ngsLCA, bamdam and MMseqs2 files
- 99_metrics -> Containing metrics tsv-files
- 100_plots -> Containing plots
- log -> Containing one error and one out folder where the sbatch information is stored