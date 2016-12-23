some links on the topic of Variant Call Format (VCF) files.

* [overview of VCF file format](http://gatkforums.broadinstitute.org/gatk/discussion/1268/what-is-a-vcf-and-how-should-i-interpret-it)
* [proposal to use `pandas.DataFrame` for `pyvcf`](https://github.com/jamescasbon/PyVCF/issues/89)
* [our fork of `pandasVCF`](https://github.com/zhoulab/pandasVCF)

## VCF "melting" scripts

VCF has a pivoted table structure. These structures can be melted into a column-concise format.

* [`pyvcf`](https://github.com/jamescasbon/PyVCF) seems to have a [VCF melting script](https://github.com/jamescasbon/PyVCF/blob/master/scripts/vcf_melt). However, it does not exclude samples without calls.
* BEDOPS's [`vcf2bed`](http://bedops.readthedocs.io/en/latest/content/reference/file-management/conversion/vcf2bed.html) converts VCF to BED format
* [gtamazian/bioformats](https://github.com/gtamazian/bioformats) has the function [`variants.vcf2bed`](https://github.com/gtamazian/bioformats/blob/master/bioformats/variants.py#L156)
* [erscott/pandasVCF](https://github.com/erscott/pandasVCF) parses a VCF file into a `pandas.DataFrame` object