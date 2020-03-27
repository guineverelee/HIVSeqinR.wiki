PLEASE READ BEFORE USE:

Dear users,

1. This script is meant for analyzing linear HIV genomes WITH FLANKING **PRIMER binding sites** at 5' and 3' ends.  This script is made specifically for the analysis of post de novo derived consensus sequences that came from the MGH DNA core de novo assembly pipeline Ultracycler v1.0 (H Wang & B Seed to be published).    

2. This pipeline **will NOT take plasmid sequences** that contain HIV genomes.  For this and other customized needs, please feel free to contact me at guinevere.q.lee@gmail.com.

3. Please ensure each of your FASTA sequence names are **unique**.  Please ensure the only special characters in your FASTA sequence names is "_". HIVSeqinR will not take any sequence names with other special characters.

Best,
Guin

###########################################


Welcome to the HIVSeqinR wiki!

HIVSeqinR is an R-based pipeline that processes HIV near-full-genome sequences and classifies genomes into "intact" or into various "defective" categories.  For each sequence input, this pipeline will label it with a single verdict.  There are 31 possible verdicts highlighted in yellow in the documentation (including “Intact,” “PrematureStop,” “Hypermut” etc).  When a verdict contains the word “Check,” it is a flag to alert users that there is an abnormality.  In these cases, I suggest users manually validate that the pipeline’s verdict is correct.  The final MyVerdict for each sequence input can be found in the last column in output file "Output_MyBigSummary_DF_FINAL.csv." 

It also translates all coding regions into amino acids where appropriate.  It has minimal dependency (local NCBI blastn, R library(Biostrings), and R library(muscle).  It has been optimized for RAM efficiency.  Run time per intact-sequence on a 2017 Macbook Pro i7 16GB is approximately 30 seconds. 

To run the script: 

First, open R_HIVSeqinR_Combined_ver04.R in R studio.  As long as this following section is user-verified to be ready, press CTRL-A, then CTRL-R to run all lines in the R script.

Dependencies
1. install library(Biostrings)
2. install library(muscle)
3. install blast+ suite, create HXB2 library installed in directory:
MyBlastnDir <- "/Users/guin/" #change as appropriate
Follow blast+ suite installation instructions at
https://www.ncbi.nlm.nih.gov/books/NBK279671/
To create HXB2 library in blast+ suite, use commend:
makeblastdb -in HXB2.fasta -parse_seqids -dbtype nucl 
Make sure to rename R_HXB2.fasta to HXB2.fasta after copying file into dir where blast+ suite is installed
4. Primer Settings:  Currently Optimized for these two 2nd round PCR primers. NGS library prep method must be shearing and adaptor-ligation based so that post de novo assembled contig is flanked by both primers
Primer2ndF_HXB2 <- "GCGCCCGAACAGGGACCTGAAAGCGAAAG"
Primer2ndR_HXB2 <- "TAAGCCTCAATAAAGCTTGCCTTGAGTGC"  
5. Copy and paste all raw *.seq files in folder RAW_FASTA.  No dashes, *, or IUPAC mixture symbols are allowed (eg. N, R, S, Y etc)
Optional: Copy and paste all raw *.csv files in folder RAW_QC

Final check:  Dir should have four files and at least one folder:
(1) HIV Genome RefSeq ver04 AA.fasta
(2) HIV Genome RefSeq ver04 NUC.fasta
(3) R_HXB2.fasta
(4) R_HIVSeqinR_Combined_ver04.R 
(5) ./RAW_FASTA/ #folder containing fasta file(s) of post de novo assembled contigs
(6) ./RAW_QC/ #optional, only if using the Massachusetts General Hospital CCDB Core service