# bcftools mpileup

> Generate a BCF/VCF file containing genotype likelihoods for each position, from aligned reads..
> See also: `bcftools`.
> More information: <https://samtools.github.io/bcftools/bcftools.html>.

- Generate a pileup from a BAM file against a reference::

``bcftools mpileup --fasta-ref {{reference.fa}} {{alignments.bam}} --output {{variants.bcf}}``
