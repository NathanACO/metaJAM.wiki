After Kraken2 step, the classified reads are then aligned to reference databases with Bowtie2.

In order to speed up the process and to reduce the amount of resources, metaJAM process different databases as a funnel strategy, sequentially mapped against the different databases, mapping each time the unmapped reads of the previous database to the next one.
