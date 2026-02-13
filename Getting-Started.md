To run metaJAM efficiently you can either download the latest version on the metaJAM GitHub webpage, or using git clone
https://github.com/NathanACO/metaJAM.git

Please ensure that you have Nextflow dependency well installed on your HPC cluster, along conda and docker container.

Once running nextflow, you will not have to create or install any conda environments or docker containers as nextflow will handle all of that for you.

After the first run, metaJAM will creates different folders relative to the different steps of the pipeline, where the files will be stored:
- 00_Samples_prefix -> Containing files with list of processed samples at each step 
- 01_fastp
- 02_sga
- 03_kraken_gtdb
- 04_mapping
- 05_filtering
- 99_metrics
- log -> Containing one error and one out folder where the sbatch information are stored