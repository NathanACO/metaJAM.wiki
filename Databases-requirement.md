metaJAM is designed to work with Bowtie2 indexed databases, and can manage several different databases that you can fill in the config file.

1) **Custom database indexing**
You will first have to index your databases as this is for now not featured in the pipeline.

2) ** Microbial masking of custom databases**
Once your database generated containing your taxa of interest, we advise to masked it for microbial contamination.
This can be done using the microbial masking module of metaJAM, providing only a bed file or a concatenated fasta file contains your genomes of interest directly.

3) **Kraken2 microbial filtering**
Prior to mapping, a Kraken2 microbial filtering is applied on the samples. You can use any microbial database at your convenience, nevertheless we so far strongly encourage you to use the GTDB database, accessible at: https://gtdb.ecogenomic.org/downloads


