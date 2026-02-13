# Lowest common ancestor
Each mapped read is assigned to the lowest supported taxonomic node using ngsLCA.

# Post LCA
## Bamdam
They are then being processed by the post-LCA authentication toolkit bamdam.

## MMseqs2
An extra evaluation step can be performed by enabling MMseqs2 module of metaJAM. A set of bamdam's refined reads assigned to taxa of interest (define by the user or arbitrary taken as the 10 most abundant genus per kingdom) are queried against a large reference database. We advise for this step to use the NCBI nt database.

Several parameters can be specified on the different step:\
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
MMSEQS2_SPLIT_MEM_LIMIT (default=220G)\
