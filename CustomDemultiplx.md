We recently tried to run V34 16S rRNA amplicons (designed for MiSeq 250PE) on MinION with 1D ligation library prep. This page explains how we demultiplex this data. 

1. Create the Illumina N5/N7 Index sequences with barcodes. 
```bash
$ <repo>/amplicons/make-ILMN_Nextera_adapters.py > ILMN_Nextera_adapters.fa
```
Output
```bash
$ head ILMN_Nextera_adapters.fa
>Nextera_N701
CAAGCAGAAGACGGCATACGAGAT TCGCCTTA GTCTCGTGGGCTCGG
>Nextera_N702
CAAGCAGAAGACGGCATACGAGAT CTAGTACG GTCTCGTGGGCTCGG
```

2. Align MinION reads to adapters (install BLAT first). 
```bash
$ blat ILMN_Nextera_adapters.fa my_MinION_data.pass.fa my_MinION_data.ILMN_Nextera_adapters.blat_psl
```

3. Demultiplex barcoded sequences
```bash
$ <repo>/amplicons/extract-Nextera-amplicons.py my_MinION_data.ILMN_Nextera_adapters.blat_psl.gz myMinION_data.pass.fa 
```
Output
```
>S00000001|N517-N702 9d7eac37-aed2-4000-a1c2-866ce6e8ea42
AGATGTGTATAAGGAACAGCCTACAGGGGCAGCAGTGGGAAATATTGGACAATGTTT...
>S00000002|N517-N705 ea5858f9-68df-47db-8a09-2ccf0ee4891b
ACAGCCTACGGGCGGCTGCAGCACTGGGAAGGGCACAGTCGAGCCGTGTGTGTGTGT...
```