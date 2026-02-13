We follow a "classic" strategy to pre-process the raw demultiplexed sequencing reads.

# **Adapter removal and merging**
The removal of sequencing adapters is so far built to run with Fastp, including adapter trimming, poly-X tail trimming (trim_poly_x), and merging of overlapping forward and reverse read.
The parameters are by default defined to be specific to ancient DNA samples, however they can be customizable in the config file.

_Fastp_\
-overlap_len_require (default=20)\
-l (default=30)

# **Low complexity and duplicates filtering**
Two different tools can be used to process this step, SGA or Prinseq.
All will perform quite similarly, even if the precautious should be taken when defining the dust threshold, notably in SGA.
The default parameters for both of the tools are nevertheless adapted for ancient DNA studies, but can customizable.

_SGA_\
--dust-threshold (default=4)

_PRINSEQ_\
-lc_method (default=dust)\
-lc_threshold (default=4)\
-min_len (default=35)\
-derep (default=1)