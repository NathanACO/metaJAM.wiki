metaJAM is designed to work with Bowtie2 indexed databases, and can manage several different databases that you can enter in the config file.

# **Custom database masking & indexing**
We recommend hard-masking microbial-like contamination in your references using the metaJAM module based on the [GENEX](https://github.com/NikolayOskolkov/MCWorkflow) pipeline presented in [Oskolkov et al., 2025](https://doi-org.ezp.sub.su.se/10.1093/gigascience/giaf108). Masking is based on the [contents of the GTDB database](https://doi.org/10.17044/scilifelab.28491956), and may be completed with the references as individual fasta files or with a concatenated fasta containing all references. 

If ran, the GENEX module will generate bed files that contain the coordinates of sites of potential microbial contamination in the reference fasta files. The bed files can then be used either:    

a) with [bedtools](https://bedtools.readthedocs.io/en/latest/content/tools/maskfasta.html) to mask out contamination in the references *prior to* bowtie2 indexing or  
b) after the bowtie2 mapping step in the metaJAM pipeline, where the contaminant regions will be masked in the post-mapping bam output files. If you have a bed file that already contains the coordinates of the the regions to mask (e.g. from a previous GENEX run, or [those provided in the 2025 publication](https://figshare.scilifelab.se/articles/dataset/Coordinates_of_microbial_contamination_in_eukaryotic_reference_genomes/28380476?file=53267234)), they can be provided under the parameter `REGIONS_TO_MASK`.

Both strategies may be used on different databases in combination on the same run. 

Indexing your custom database will need be done outside the pipeline. See Bowtie2 documentation for indexing commands. 
For large database, the use of the --large-index option and multithreading are recommended:\
`bowtie2-build --large-index --threads X $Path2DB/Database.fasta $IndexDB/Database`
> [!NOTE]
This step can take a few days. For instance, for 100 complete genomes from mammals and plants, it took 1 day and 8 hours, and used a peak of 668 GB mem, using 16 threads.

# **Kraken2 microbial filtering**
Prior to mapping, Kraken2 can be used to filter microbial-like reads from your samples. You can use any microbial database at your convenience, but we suggest the GTDB database (accessible at: https://gtdb.ecogenomic.org/downloads) and build it with kraken2. You can also contact your HPC cluster admin to see if it's already built with Kraken2 and hosted (e.g., databases in https://benlangmead.github.io/aws-indexes/k2 are hosted in dardel cluster).

> [!NOTE]
We strongly encourage users to screen for microbial-like reads with both the reference masking step and the Kraken2 step for filtering samples, as these will significantly reduce the amount of false positives detected in the end of the pipeline when used in combination. 
	