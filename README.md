# Hybrid Genome Assembly Pipeline

A Nextflow pipeline that assembles a bacterial genome (*Alteromonas macleodii*) from Oxford Nanopore long reads, polishes it with Illumina short reads, annotates it, and evaluates the result against a reference genome for contiguity, completeness, and correctness.

Built for BF528 (Genomic Data Analysis) at Boston University and run on the BU Shared Computing Cluster.

## Pipeline

```
Illumina short reads ── FastQC
Nanopore long reads ── Filtlong ── Flye ── draft assembly ──────────────┐
                                             │                          │
                    short reads ── Bowtie2 (index + align) ── samtools  │
                                             │                          │
                                           Pilon ── polished assembly   │
                                             │                          │
                         ┌───────────────────┼──────────────┐           │
                      Prokka               BUSCO          QUAST ◄──── QUAST (unpolished)
                   (annotation)        (completeness)   (vs. NCBI reference)
```

| Step | Tool | Notes |
|------|------|-------|
| Short-read QC | FastQC v0.12.1 | Forward and reverse reads |
| Long-read filtering | Filtlong v0.3.0 | Drops reads under 500 bp, keeps the best 90% of bases |
| Assembly | Flye v2.9.6 | `--nano-hq` mode for high-quality Nanopore reads |
| Short-read alignment | Bowtie2 v2.5.4, samtools v1.22.1 | Index the draft assembly, align, sort, and index |
| Polishing | Pilon v1.24 | Corrects small errors and indels using the short-read alignments |
| Annotation | Prokka v1.14.6 | Gene annotation of the polished assembly (GFF) |
| Completeness | BUSCO | `alteromonas_odb12` lineage dataset |
| Reference comparison | QUAST v5.3.0, NCBI Datasets v18.6.0 | Polished and unpolished assemblies vs. GCF_000172635.2 |

Each tool runs in its own conda environment (defined in `envs/`), and each process lives in its own module under `modules/`.

## What I did

The project was built over three weeks, each adding to the pipeline:

1. **Week 1:** built the input channels from the sample sheet, short-read QC with FastQC, long-read filtering with Filtlong, and assembly with Flye.
2. **Week 2:** added short-read alignment with Bowtie2 and samtools, and polishing with Pilon.
3. **Week 3:** wired up the evaluation steps (BUSCO, NCBI Datasets, QUAST on both assemblies, BUSCO plot), wrote the Prokka module from scratch, and analyzed and wrote up the results.

`week3.nf` is the complete pipeline. `week1.nf` and `week2.nf` are kept to show how it was built up.

## Results

| Metric | Polished | Unpolished |
|--------|----------|------------|
| Contigs | 1 | 1 |
| Total length | 4,627,921 bp | 4,627,921 bp |
| Genome fraction (vs. reference) | 98.43% | 98.43% |
| Mismatches per 100 kbp | 18.18 | 18.33 |
| Indels per 100 kbp | 6.13 | 6.13 |
| Misassemblies | 19 | 19 |
| GC content | 44.70% | 44.70% |

**Contiguity.** Flye produced a single-contig assembly of about 4.63 Mb.

**Completeness.** BUSCO found 99.6% of expected *Alteromonas* genes complete (99.5% single-copy, 0.1% duplicated, 0.0% fragmented, 0.4% missing, n = 1,828).

**Correctness.** The assembly covers 98.4% of the reference genome at a low mismatch and indel rate. Pilon polishing changed very little, lowering mismatches from 18.33 to 18.18 per 100 kbp with indels unchanged, which suggests the Nanopore assembly was already highly accurate. QUAST reports 19 misassemblies relative to the reference, which may reflect real structural differences between this strain and the reference rather than assembly errors.

![BUSCO completeness](figures/busco_figure.png)

*Figure 1. BUSCO assessment of the polished assembly against the alteromonas_odb12 dataset. Nearly all expected single-copy genes were recovered complete.*

## Repository layout

```
week3.nf                     Complete pipeline
week1.nf, week2.nf           Earlier stages of the pipeline, kept for reference
nextflow.config              Parameters, conda/Singularity profiles, SGE cluster settings
bac_samples.csv              Sample sheet (long-read and paired short-read FASTQs)
modules/                     One Nextflow process per tool
envs/                        Conda environment for each tool
Project 1 Report.ipynb       Methods, results, figures, and discussion
figures/                     Key plots from the report
```

## Running it

Requires Nextflow and conda. Raw reads are not included; set their paths in `bac_samples.csv`.

```bash
# Test the workflow logic with empty placeholder files
nextflow run week3.nf -stub

# Full run on an SGE cluster with conda environments
nextflow run week3.nf -profile conda,cluster
```
