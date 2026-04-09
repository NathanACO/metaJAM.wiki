After the Kraken2 step where microbial-like reads are excluded from the samples, the unclassified reads are then aligned to reference databases with Bowtie2.

In order to speed up the process and to reduce the amount of HPC resources, metaJAM process different databases as a funnel strategy, sequentially mapped against the different databases, mapping each time the unmapped reads of the previous database to the next one.

The user can define which databases to use. Note: users must provide Bowtie2 index databases themselves. It is recommended to include the most extensive database first in line, for example PhyloNorway for plants, followed by less extensive or more targeted databases.

Once the mapping is completed, the bam-files for each sample is merged before entering the LCA-step.
