# LRR_AA_to_Genomic Pipeline
This repository holds a resource pipeline for identifying the genomic positions of the Leucine Rich Repeat (LRR) region in Toll-like Receptors (TLRs) from corresponding amino acid (AA) positions. 

SDale_Individual_Project_Final_Report.Rmd and SDale_Individual_Project_Final_Report.html provides full pipeline with reproducible script and additional details. 

Bibliography_SDale_Final_Project.bib provides citations for literature cited throughout this project.

AmJBot.csl refers to the Citation Style Language (CSL) file for the American Journal of Botany.

packages.bib

Additional file structure is as follows:

EEB_603_Individual_Project_Final_Report (primary folder)

00_Metadata` (*nested folder*)
  
TLR_info_table.csv

01_Reference_Genome_Info (nested folder)

(All reference genome info for the Gyrfalcon downloaded from NCBI Genbank)

GCF_015220075.1_bFalRus1.pri_genomic.fna (reference genome)

GYRF_Genomic_Annotation.gtf (annotation file)

02_NCBI_AA_Fastas (nested folder)

(NCBI AA fasta files downloaded directly from NCBI for each gene and saved as .fasta file)

GYRF_TLR3_AA.fasta

GYRF_TLR4_AA.fasta

GYRF_TLR5_AA.fasta

03_PROSITE_LRR_Coordinates (nested folder)

(PROSITE LRR coordinated csvs columns include: Gene, AA_Start, AA_Stop)

GYRF_TLR3_LRR_AA_Coordinates.csv

GYRF_TLR4_LRR_AA_Coordinates.csv

GYRF_TLR5_LRR_AA_Coordinates.csv

04_LRR_Function (nested folder)

map_aa_to_genome.R
05_Genomic_Coordinates (nested folder)

(Genomic LRR coordinates csvs columns include: Gene_Name, Genomic_Start, Genomic_Stop)

GYRF_TLR3_LRR_Genomic_Coordinates.csv

GYRF_TLR4_LRR_Genomic_Coordinates.csv

GYRF_TLR5_LRR_Genomic_Coordinates.csv
