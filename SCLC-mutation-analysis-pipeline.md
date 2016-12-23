## Overview

Identifying significantly mutated genes in SCLC - Lists of silent and non-silent mutations were either obtained from published data directly or obtained with the following analysis pipeline.  FASTQ files obtained from database center (EGAD00001000222) were processed with MuTect 1.1.4 to identify somatic mutations, the functional consequences of the mutations were annotated with Oncotator (v1.8.0.0) with default parameters. Finally, combined mutation data was processed with MutSigCV 1.0 with full coverage and covariates files as control.  Significantly mutated genes are determined based on p-values calculated by MutSigCV.

[[images/SCLC-analysis-pipeline.png]]

## MuTect

    module add java/1.6.0_31
    export _JAVA_OPTIONS="-Xmx2g"
    java -jar muTect-1.1.4.jar --analysis_type MuTect --reference_sequence ucsc.hg19.fasta --dbsnp dbsnp_138.hg19.vcf --cosmic b37_cosmic_v54_120711.vcf --intervals hg19intervals_ucsc.bed --input_file:normal reordered98739_hg19.bam --input_file:tumor reordered98735_hg19.bam --out 98735_hg19.call_stats.txt --coverage_file 98735_hg19.coverage.wig.txt --vcf 98735_hg19.vcf

## Oncotator

    module load oncotator
    oncotator --input_format=VCF --output_format=TCGAMAF --skip-no-alt --db-dir /ufrc/zhou/share/projects/Oncogenomics_varsha/oncotator/oncotator_v1_ds_Jan262014 /path/to/SCLC.muTect.vcf /path/to/oncotator_output.maf hg19

Use `--skip-no-alt` to exclude GT of 0/0 or ./. variants.

Use `--db-dir /ufrc/zhou/share/projects/Oncogenomics_varsha/oncotator/oncotator_v1_ds_Jan262014` for annotating genes.

`oncotator` usage guide: https://hpc.nih.gov/apps/oncotator/Usage/oncotator.usage.html

## MutSigCV

http://software.broadinstitute.org/cancer/software/genepattern/modules/docs/MutSigCV 

### Format for MutsigCV

    gene		patient		effect		categ
    VCAM1		S00022		silent		3
    PLOD1		S00022		nonsilent	4
    NBPF7		S00022		nonsilent	3	