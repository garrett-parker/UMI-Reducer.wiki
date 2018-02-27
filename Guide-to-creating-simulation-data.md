'''
[garrettp@n2007 february]$ bowtie2-build myReferenceGenome.fasta myReferenceGenome

[garrettp@n2007 february]$ bowtie2 -x /u/home/g/garrettp/scratch2/february/myReferenceGenome -U reads.simulated.fastq | samtools view -bh -F 4 - >reads.simulated.bam

[garrettp@n2007 february]$ samtools view reads.simulated.bam
'''