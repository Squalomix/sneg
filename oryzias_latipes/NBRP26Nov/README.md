# Refined gene model annotation for medaka Hd-rR (NBRP26Nov edition)

A comprehensively curated gene model annotation for the telomere-to-telomere (T2T) genome assembly of the Hd-rR strain of medaka (*Oryzias latipes*), Olatipes_Hd-rR_3.1 (GenBank assembly accession GCF_053564925.1; Suzuki et al., *Genome Research* 2026), refined from the NCBI annotation RS_2026_01 (EGAP 10.5).

The edition contains 40,785 loci (40,371 genes and 414 pseudogenes), including 23,909 protein-coding genes and 68,969 transcripts. BUSCO completeness (actinopterygii_odb10, protein mode): C 99.5% [S 97.1%, D 2.4%], F 0.2%, M 0.4%.

## Files

- `Olatipes_Hd-rR_3.1-NBRP26Nov.gff3.gz` — public edition GFF3
- `Olatipes_Hd-rR_3.1-NBRP26Nov_internal.gff3.gz` — internal edition GFF3 with per-row provenance
- `Olatipes_Hd-rR_3.1-NBRP26Nov_proteins.faa.gz` — proteins of all transcripts (transl_except-aware; selenocysteine = U)
- `Olatipes_Hd-rR_3.1-NBRP26Nov_cds.fna.gz` — CDS sequences
- `Olatipes_Hd-rR_3.1-NBRP26Nov_transcripts.fna.gz` — transcript sequences
- `Olatipes_Hd-rR_3.1-NBRP26Nov.gtf.gz` — GTF conversion (gene_biotype attribute not retained)
- `ensembl_adoptions_2026-11-29.tsv` — evidence for the 35 adopted Ensembl-only loci
- `renames_2026-11-29.tsv` — old/new names for the 844 renamed genes
- `pas_sites_Hd-rR_3.1.bed.gz`, `pas_sites_variants_Hd-rR_3.1.bed.gz` — polyadenylation-signal tracks used for 3′ end arbitration
- `complete_report_2026-11-29.pdf` — full report of all curation procedures (in Japanese)

## Notes

- Transcript and protein identifiers of NCBI origin are retained unchanged.
- Generic GFF3-to-FASTA converters ignore transl_except and truncate selenoproteins at the first selenocysteine codon; use the protein file provided here for selenoproteins.
- Former LOC names of renamed genes are retained in the Alias attribute of the GFF3.

Curation directed by Shigehiro Kuraku (National Institute of Genetics, Japan); curation, verification and documentation prepared by Muse Spark (Meta AI).
