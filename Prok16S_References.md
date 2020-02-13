# GTDB.r89

# BioProject33175
* https://www.ncbi.nlm.nih.gov/bioproject/33175

# NCBI Prokaryotic RefSeq Genomes
* https://www.ncbi.nlm.nih.gov/refseq/about/prokaryotes/
* https://www.ncbi.nlm.nih.gov/genome/browse#!/prokaryotes/refseq_category:reference 

# Process 
1. DB specific pre-processing
 * ref/GTDB-refine-v2.py
 * ref/BioProject33175-refine-v2.py
2. Mapping the common probes & further refinement
 * ref/16S_common_oligos.fa
 * run-exonerate-common.sh
 * ref/exonerate_common-to-refine-v3.py
3. Multiple Sequence Alignment
 * ref/split-fa-to-msa_in.py
 * msa/run-mafft.sh
 * msa/msa_out-to-consensus.py

# References
* wooper:/work/taejoon/Microbiome/