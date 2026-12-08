# SNEG — refined gene models

This repository distributes refined gene model annotations produced by
the Squalomix consortium and collaborators.

## Background

[SNEG](https://squalomix.github.io/repos/sneg/) began as a project to
resolve gene names: standardised nomenclature grounded in orthology
read off separately established orthogroups, rather than best-hit
resemblance. In the course of that work it became clear that gene
names cannot be settled independently of the gene models that carry
them. Split and fused annotations, truncated open reading frames and
misplaced transcript ends all distort orthology inference, and a
correct name attached to a wrong model is of little use.

The project therefore grew into a comprehensive gene-model improvement
effort that places equal emphasis on:

- **gene-name resolution** — each symbol assigned to the ortholog it
  actually corresponds to, with unresolved candidates explicitly
  marked instead of being given misleading names;
- **exon-structure correction** — split annotations merged, fused
  annotations separated, missing loci recovered, and partial models
  completed or explicitly flagged;
- **UTR-endpoint correction** — transcript ends arbitrated with
  polyadenylation signals and transcript evidence, so that UTRs
  reflect measured transcript boundaries rather than annotation
  artefacts.

Every locus is triaged against the available evidence: cross-species
protein alignments, transcript junction and coverage evidence,
synteny, and gene-family phylogenies. Provenance is recorded in the
annotation itself, so that each change can be traced to its basis.

## Editions

| Species | Edition | Base annotation | Contents |
|---|---|---|---|
| *Oryzias latipes* (medaka, Hd-rR) | [NBRP26Nov](oryzias_latipes/NBRP26Nov/) | NCBI RS_2026_01 on Olatipes_Hd-rR_3.1 | 40,785 loci; BUSCO C:99.5% |
| *Monodelphis domestica* (gray short-tailed opossum) | [NIG26Dec](monodelphis_domestica/NIG26Dec/) | NCBI RS_2026_06 on mMonDom1.pri | 34,955 genes, 78,857 transcripts; BUSCO C:95.9% |

Each edition directory contains a public GFF3, an internal GFF3 with
per-row provenance, and a GTF conversion, together with a README.
Sequence FASTA files are not distributed here, to keep the repository
small; they can be derived from the GFF3 and the assembly sequence.
See the README in each directory for details.

## Licence and credit

Editions are released under CC BY 4.0 for the modifications and added
annotations. The underlying annotations derive from NCBI RefSeq;
please credit NCBI RefSeq when using these files, as stated in each
GFF3 header.

## Citation

If you use these gene models, please cite the Squalomix consortium
paper:

> Nishimura O, Rozewicki J, Yamaguchi K, et al. Squalomix: shark and
> ray genome analysis consortium and its data sharing platform.
> *F1000Research* 2022, 11:1077.
> https://doi.org/10.12688/f1000research.123591.1

Curation directed by Shigehiro Kuraku (National Institute of
Genetics, Japan).
