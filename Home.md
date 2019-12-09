# **Project I: Arbuscular mycorrhizal fungal (AMF) diversity and community composition under long-term organic and conventional farming affected by reduced summer precipitation.**

* we examined 48 samples, 24 samples per time point <br>
* single-molecule real time (SMRT) DNA sequencing was performed, 1.5kb long fragment (part of SSU and LSU, and entire ITS region) was amplified <br>
* 4 Sequel SMRT cells were sequenced on PacBio Sequel platform (samples were prepared with SMRTbell™ Template Prep Kit 1.0-SPv3) <br>
* CCS reads, in total 481165 sequencing reads were generated; 2500 to 19000 reads per sample <br>
* demultiplexing with Lima (PacBio barcode demultiplexer) <br>
* as next DADA2 (R script), version 1.12.1. in R version 3.6.1 <br>
* as input: 481165 sequencing reads, after filtering, dereplication, chimeras removal: 188162 sequencing reads  <br>
* filtering and trimming parameters: filterAndTrim(fnFs, filtFs, maxN=0, rm.phix=TRUE, compress=TRUE, multithread=FALSE, trimLeft=25, trimRight=25, truncQ=20, maxEE=2)<br>
* error rates: learnErrors(filtFs, multithread=TRUE, nbases=1e+09) <br>
* sequences with less than 50bp and longer than 1500bp were removed <br>
* final number of ASVs: 199  <br>
* taxonomy was assigned against the UNITE2019 database with DECIPHER package using the IDTAXA algorithm, set.seed=62 other downstream analyses performed with phyloseq package, version 1.28.0 <br>