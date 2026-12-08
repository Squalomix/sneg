# Refined gene model annotation for medaka Hd-rR (NBRP26Nov edition)

A comprehensively curated gene model annotation for the telomere-to-telomere (T2T) genome assembly of the Hd-rR strain of medaka (*Oryzias latipes*), Olatipes_Hd-rR_3.1 (GenBank assembly accession GCF_053564925.1; Suzuki et al., *Genome Research* 2026), refined from the NCBI annotation RS_2026_01 (EGAP 10.5).

The edition contains 40,785 loci (40,371 genes and 414 pseudogenes), including 23,909 protein-coding genes and 68,969 transcripts. BUSCO completeness (actinopterygii_odb10, protein mode): C 99.5% [S 97.1%, D 2.4%], F 0.2%, M 0.4%.

## Files

- `Olatipes_Hd-rR_3.1-NBRP26Nov.gff3.gz` — public edition GFF3
- `Olatipes_Hd-rR_3.1-NBRP26Nov_internal.gff3.gz` — internal edition GFF3 with per-row provenance
- `Olatipes_Hd-rR_3.1-NBRP26Nov.gtf.gz` — GTF conversion (gene_biotype attribute not retained)

Protein, CDS and transcript sequences, polyadenylation-signal tracks,
adoption/rename tables and the full curation report are not stored in
this repository for capacity reasons; sequences can be derived from
the GFF3 and the assembly sequence. The complete file set is archived
at figshare, DOI 10.6084/m9.figshare.35159998.

## Notes

- Transcript and protein identifiers of NCBI origin are retained unchanged.
- Generic GFF3-to-FASTA converters ignore transl_except and truncate selenoproteins at the first selenocysteine codon; use the protein file provided here for selenoproteins.
- Former LOC names of renamed genes are retained in the Alias attribute of the GFF3.

Curation directed by Shigehiro Kuraku (National Institute of Genetics, Japan); curation, verification and documentation prepared by Muse Spark (Meta AI).
