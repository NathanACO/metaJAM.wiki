# Lowest common ancestor (LCA)
Each mapped read is assigned to the lowest supported taxonomic node using ngsLCA. This requires an NCBI accession ID to taxonomic ID file in order for the algorithm to correlate reads mapped to an accession with a taxon.

# Post LCA
## Bamdam
The reads are then being processed by the post-LCA authentication toolkit bamdam. It calculates the average DNA damage for each taxa in each sample, and outputs a tsv-file and the top damaged taxa per sample visualized with "smiley plots". Furthermore, bamdam also produces an interactive Krona-plot in html-format where the read counts of each taxa in each sample is shown and average DNA damage is colour coded. This file can be downloaded locally and inspected.

## MMseqs2
An extra evaluation step can be performed by enabling the MMseqs2 module of metaJAM. MMseqs2 is a Basic Local Alignment Search Tool (BLAST). A set of bamdam's refined reads assigned to taxa of interest (defined by the user or arbitrary taken as the 10 most abundant genus per kingdom) are queried against a large reference database. We advise to use the MMseqs2 NCBI nt database for this step.

Several parameters can be specified in the different steps:\
_bamdam_\
--stranded (default=ds)\
--minreads (default=5)\
--maxdamage (default=0.5)\
TOP_GENUS (default=10) # Number of the most abundant genus to plot for damage

_MMseqs2_
MMSEQS2_THREADS (default=60)\
MMSEQS2_MAX_SEQS (default=300)\
MMSEQS2_MIN_LENGTH (default=30)\
MIN_SEQID (default=0.93)\
MIN_BITS (default=50)\
MIN_QUERY_COV (default=0.95)\
MAX_EVALUE (default="1e-5")\
MMSEQS2_S (default=7.5)\
MMSEQS2_SPACED_KMER_MODE (default=1)\
MMSEQS2_SPLIT_MEM_LIMIT (default=220G)
