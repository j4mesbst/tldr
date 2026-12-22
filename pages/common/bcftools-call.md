# bcftools call

> Call SNPs and indels from the genotype likelihoods produced by `bcftools mpileup`..
> See also: `bcftools`.
> More information: <https://samtools.github.io/bcftools/bcftools.html>.

- Call variants, applying a default prior for mutation rate::

``bcftools call --multiallelic-caller --variants-only --output {{out.vcf}} {{variants.bcf}}``
