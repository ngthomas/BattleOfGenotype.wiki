```bash

ls -v -1 analysis/align/*sorted.bam > analysis/geno/freebayes/bam.filelist
samtools faidx  data/veritas/ref_sequence.fasta
freebayes-parallel <(fasta_generate_regions.py data/veritas/ref_sequence.fasta 400) 8 -f data/veritas/ref_sequence.fasta -L analysis/geno/freebayes/bam.filelist >analysis/geno/freebayes/unfiltered.vcf


ls -v -1 analysis/align/*sorted.bam > analysis/geno/angsd/bam.filelist
angsd -b analysis/geno/angsd/bam.filelist -GL 1 -doMajorMinor 1 -doMaf 2 -SNP_pval 1e-4 -doGeno 7 -doPost 1 -baq 1 -ref data/veritas/ref_sequence.fasta -P 10 -out analysis/geno/angsd/angsdput

```