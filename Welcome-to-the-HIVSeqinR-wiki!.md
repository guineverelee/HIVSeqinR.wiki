
HIVSeqinR is an R-based pipeline that processes HIV near-full-genome sequences and classify genomes into "intact" or into various "defective" categories.  For each sequence input, this pipeline will label it with a single verdict.  There are 31 possible verdicts highlighted in yellow below (including “Intact,” “PrematureStop,” “Hypermut” etc).  When a verdict contains the words “Check,” it is a flag to alert users that there is an abnormality.  In these cases, I suggest users to manually validate that the pipeline’s verdict is correct.  The final MyVerdict for each sequence input can be found in the last column in output file "Output_MyBigSummary_DF_FINAL.csv." 

###########################
#As long as this following section is user-verified to be ready, press CTRL-A, then CTRL-R to run all lines in R
###########################
### Dependencies ###
#1. install library(Biostrings)
#2. install library(muscle)
#3. install blast+ suite, create HXB2 library installed in directory:
MyBlastnDir <- "/Users/guin/" #change as appropriate
#Follow blast+ suite installation instructions at
#https://www.ncbi.nlm.nih.gov/books/NBK279671/
#To create HXB2 library in blast+ suite, use commend:
# makeblastdb -in HXB2.fasta -parse_seqids -dbtype nucl 
# Make sure to rename R_HXB2.fasta to HXB2.fasta after copying file into dir where blast+ suite is installed
#4. Primer Settings:  Currently Optimized for these two 2nd round PCR primers. NGS library prep method must be shearing and adaptor-ligation based so that post de novo assembled contig is flanked by both primers
Primer2ndF_HXB2 <- "GCGCCCGAACAGGGACCTGAAAGCGAAAG"
Primer2ndR_HXB2 <- "TAAGCCTCAATAAAGCTTGCCTTGAGTGC"  #3UTRi "CTAGGGAACCCACTGCTTAAGCCT" or U5-547R "TAAGCCTCAATAAAGCTTGCCTTGAGTGC"
#5. Copy and paste all raw *.seq files in folder RAW_FASTA.  No dashes, *, or IUPAC mixture symbols are allowed (eg. N, R, S, Y etc)
##  Optional: Copy and paste all raw *.csv files in folder RAW_QC
#Final check:  Dir should have four files and at least one folder:
#(1) HIV Genome RefSeq ver04 AA.fasta
#(2) HIV Genome RefSeq ver04 NUC.fasta
#(3) R_HXB2.fasta
#(4) R_HIVSeqinR_Combined_ver04.R #This script
#(5) ./RAW_FASTA/ #folder containing fasta file(s) of post de novo assembled contigs
#(6) ./RAW_QC/ #optional, only if using the Massachusetts General Hospital CCDB Core service