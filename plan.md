# Plan: standardized sequencing QC on Sage's existing Nextflow stack

A proof of concept. It will probably never reach production, and if it does it will look
different. The question behind it: **how much of the QC one submitting lab (BWH) did by hand can
be reproduced with pipelines Sage already runs, with nf-core, or with other existing tools?** This
plan covers that pipeline configuration and its glue, run on Sage's Seqera Platform: smoke-tested
on nf-core test profiles, then run on the lab's full public human data, staged from Synapse.
Comparing those runs against the lab's published numbers is a separate effort and not part of this
plan. Every
choice favors an existing component over new code, and the new code it does ask for is small and
named.

Starting point: the memo on how BWH
quality-controlled its deposits. Phases 0 to 5 are scoped to that one center, so "the lab" below
means BWH. Evidence for every claim about Sage tooling:
the surveys of what Sage and nf-core already run and of what Sage has written down.

Human data only. The lab's mouse deposits (the two mouse ATAC records in GSE195688, and all of
GSE272888) are not run and not compared against.

## What the surveys settle

- **Bulk RNA-seq and 10x scRNA-seq are already wired at Sage.** The Airflow DAG factory in
  `orca-recipes` launches `nf-core/rnaseq` and `nf-core/scrnaseq` (with Cell Ranger and
  CellBender) for NTAP. This plan uses the same pipelines with params that mirror those entries,
  on the same Seqera Platform under `-profile sage`.
- **Nothing at Sage or nf-core covers single-cell ATAC.** `nf-core/scrnaseq`'s Cell Ranger ARC
  path does the counting for Multiome; per-nucleus ATAC QC is new code wherever it goes. That is
  why it is last and smallest.
- **MultiQC is the consolidation layer.** Every pipeline here emits one, and MultiQC accepts any
  number of output directories plus custom-content tables in one run. The cross-assay report is a
  configuration, not a system.
- **The samplesheet is the interface.** Use each pipeline's samplesheet format unchanged.

## What the BWH memo asks a pipeline to reproduce

| Assay | The lab's recipe | The pipeline that approximates it |
|---|---|---|
| Bulk RNA-seq | Salmon with `--gcBias --validateMappings --numBootstraps 100` (the timecourse batch ran STAR first), tximport, DESeq2; RIN gate at the bench | `nf-core/rnaseq` on its default STAR+Salmon route, the lab's flags through `--extra_salmon_quant_args`. The bias flags are **not** pipeline defaults. The RIN gate has no counterpart in the reads. |
| Bulk ATAC-seq (human) | Bowtie2; picard duplicates; MACS2 `-f BAMPE --nolambda`; IDR at 0.05 (0.01 above 100k peaks); no blacklist | `nf-core/atacseq` 2.1.2 with `--aligner bowtie2`. Its consensus peak set stands in for IDR. It adds a blacklist filter the lab did not apply. |
| 10x Multiome | Cell Ranger ARC 2.0.0 on GRCh38; keep nuclei with genes > 1,000, log10(genes)/log10(UMIs) > 0.7, mito < 20%, nucleosome signal < 2, TSS enrichment > 1; no doublet or ambient step | `nf-core/scrnaseq --aligner cellrangerarc` for counting, then one R script, the `cell_qc` entry, that computes the five metrics as the lab did (Signac for the ATAC two) and counts nuclei against the thresholds. |
| scRNA-seq | "The Cell Ranger pipeline was used"; nothing else stated | `nf-core/scrnaseq --aligner cellranger`, then the same `cell_qc` entry on the RNA-side thresholds. |

Bulk ATAC is in scope because Incoming E carries 6 human ATAC samples.

The memo's own conclusions carry over: bulk needs no discovery, the Multiome recipe is
reproducible on paper, and the 10x summary table is the artifact to ask a lab for.

## Runtime

Sage's Seqera Platform, in the `complementaire-project` workspace, under `-profile sage`. That
profile, from nf-core/configs, points `igenomes_base` at `s3://sage-igenomes/igenomes` and caps a
task at 128 GB and 32 CPUs, which covers STAR on the full genome and Cell Ranger ARC.

- **Full references.** Bulk runs use GRCh38 from `s3://sage-igenomes`: the explicit fasta, GTF,
  gene BED and STAR index paths Sage's NTAP rnaseq entry uses, and the atacseq `GRCh38` genome
  key. The Cell Ranger run reads `refdata-gex-GRCh38-2020-A` in place from NTAP's bucket, the
  same path NTAP's own scrnaseq entry uses. `refdata-cellranger-arc-GRCh38-2020-A-2.0.0` exists in
  no Sage workspace and is unpacked once onto this workspace's bucket.
- **Inputs are FASTQs converted from SRA.** The deposits are public in SRA, which serves a run as
  a `.sra` container. nf-sra2fastq reads those containers where they sit on NCBI's
  `sra-pub-run-odp`, checks every FASTQ it writes against the container's own read and base counts,
  and publishes to the workspace bucket; synindex then registers the FASTQs in Synapse, which holds
  the record of what each run consumed. The containers are transport: nothing copies, keeps or
  indexes them. Each nf-core run, and the `temposeq` entry, reads a samplesheet of those FASTQs'
  bucket paths. The `cell_qc` and `report` entries read earlier runs' outputs instead.
- **Launch.** With sage-seqera-harness, from this repository's `runs.yml`, each pipeline on its
  test profile first. running.md has the steps.

## Development data

Two kinds of data, both on Seqera. nf-core test profiles come first wherever one exists: `rnaseq`,
`atacseq`, `scrnaseq` with Cell Ranger, `scrnaseq` with Cell Ranger ARC on the inputs its own ARC
test uses, and `scdownstream`. Then the lab's own deposits, whole, from Synapse:

| Source | Accession | Runs | Exercises |
|---|---|---|---|
| Incoming E | GSE195688 | two human BMP ATAC replicates, SRR17818474 and SRR17818473; one human RNA library across four lanes, SRR17818510 to SRR17818513 | `atacseq` (including its consensus peaks, which need two replicates) and `rnaseq`, including its lane merging |
| Multiome, human fetal | GSE260926 | the E59 GEX and ATAC libraries, two lanes each, SRR28237197 to SRR28237200 | the Cell Ranger ARC path, `cell_qc` on all five metrics |
| scRNA-seq, human | GSE267139 | the E59 epiphysis library, SRR28982099 | the Cell Ranger path, `cell_qc` on the RNA metrics |
| TempO-Seq, TAMU | GSE268877 | three of 23 samples, one per cell source, two lanes each | the `temposeq` entry |

The first real input is the ATAC pair, whose converted FASTQs are indexed into Synapse folder
`syn78578643`. The chemistry of each 10x run is read from its record, not assumed: GSE267139 is
10x 3' v3 (16 bp barcode, 12 bp UMI) with a 150 bp barcode read. ENA's FASTQs for GSE260926 drop
the 24 bp ATAC barcode read, which is why every source is converted from SRA's normalized objects:
they keep all four reads. Conversion publishes each 10x library under the file names the Cell
Ranger ARC path parses.

## Deliverables

- **Runs, params and samplesheets** for each run: `runs.yml`, `params/` and `samplesheets/`,
  launched and recorded with sage-seqera-harness. A params file carries the run's science params
  only; what is true of a pipeline at Sage is in the catalog.
- **nf-namhub-processing's pipeline**: `main.nf`, one process per step under `modules/local/`,
  `nextflow_schema.json`, the `test` profile and CI, running the four scripts in `bin/` listed per
  phase.
- **`multiqc/multiqc_config.yml`**: the cross-assay report configuration, which the `report`
  entry runs.
- **The coverage table**, kept with the working notes outside the repository: one row per step
  in the lab's recipes (from the memo tables), saying which component covers it, and whether by
  design it *matches* (same tool and settings), *approximates* (different tool, same intent), is
  *not covered*, or is *added* (a step the lab did not do). Each phase fills in its rows.

## Repository layout this plan produces

The layout is under Decisions, in *What follows from them*.

## Phases

### Phase 0: workspace, pipeline scaffold, references and inputs

1. **Workspace.** Launch rights in `complementaire-project` and a `SYNAPSE_AUTH_TOKEN` workspace
   secret. Confirm the runtime: `nf-core/scrnaseq -r 4.2.0 -profile test,sage` completes on Seqera.
2. **Pipeline scaffold.** `main.nf` choosing a workflow by `params.entry`, `nextflow_schema.json`,
   the `test` profile with stub fixtures in `assets/test/`, and CI that stub-runs each entry and
   runs the pre-commit hooks.
3. **References.** Confirm cross-account read of NTAP's `refdata-gex-GRCh38-2020-A`, and unpack
   `refdata-cellranger-arc-GRCh38-2020-A-2.0.0` onto the workspace bucket. The bulk references are
   already in `s3://sage-igenomes`.
4. **Inputs.** Convert each source accession with nf-sra2fastq and index the FASTQs into Synapse.
   GSE195688 comes first: it fills both the ATAC and the RNA samplesheet.
5. `thresholds/jachim-2026.yml`: the five thresholds from the memo, nothing else.

Acceptance: a test profile completes on Seqera, CI's stub run of every entry passes, both 10x
references resolve from a run, and GSE195688 converts to checked FASTQs.

### Phase 1: scRNA-seq

The first priority, and the one where Sage's existing configuration does most of the work. The
fixture is dissociated cells, not nuclei. snRNA-seq is exercised by the Multiome GEX library in
phase 4.

1. **Run** `nf-core/scrnaseq -r 4.2.0 --aligner cellranger` with `protocol: 10XV3` and the
   `refdata-gex-GRCh38-2020-A` `cellranger_index`, mirroring the `ntap_add5_scrnaseq` entry on the
   current release. CellBender runs as in that entry. Run on the test profile, then on the
   GSE267139 library.
2. **Thresholds.** The `cell_qc` entry runs `bin/cell_qc.R`, which reads Cell Ranger's filtered matrix (the lab did no ambient
   step, so the checker reads the same matrix the lab filtered) and `thresholds/jachim-2026.yml`,
   computes genes, UMIs and mitochondrial fraction per cell, and writes one MultiQC custom-content
   TSV per sample: assay, cells in, cells failing each criterion, cells out. It writes no filtered
   object; nothing in this plan consumes one. The nucleosome and TSS columns are blank when no
   fragments file is given.

Acceptance: on the full library, a MultiQC report with Cell Ranger, CellBender and threshold
sections. The coverage table's scRNA-seq rows are filled in. Doublet detection
is recorded as *not covered*; the lab did not do it either (see the optional step in phase 5).

### Phase 2: bulk RNA-seq

1. **Run** `nf-core/rnaseq -r 3.26.0` on the default STAR+Salmon route with
   `--extra_salmon_quant_args '--gcBias --validateMappings --numBootstraps 100'`, the Incoming E
   flags. This is the route Sage runs and the one the lab's timecourse batch ran. Run on the
   test profile, then on the Incoming E RNA library.

Acceptance: the pipeline's MultiQC on the full library. Bulk samples get metrics and no pass or fail;
the lab's only bulk gate was RIN, which is not in the reads.

### Phase 3: bulk ATAC-seq

1. **Run** `nf-core/atacseq -r 2.1.2 --aligner bowtie2` on the `GRCh38` genome key, which brings
   the pipeline's ENCODE v3 blacklist, with `conf/macs2_nolambda.config` as config text. Run on the
   test profile and then on the two Incoming E replicates as one group, so the consensus peak set
   is produced.
2. **Record in the coverage table** which of the pipeline's MACS2 options express the lab's
   `-f BAMPE --nolambda` call, and that IDR is *not covered* and the blacklist is *added*.

Acceptance: the pipeline's MultiQC (ataqv, deepTools, peak counts, consensus peaks) on the two
replicates, and the coverage table's ATAC rows filled in.

### Phase 4: 10x Multiome

The only phase with new analysis code, and it is the ATAC half of the one script from phase 1.

1. **Count.** `nf-core/scrnaseq -r 4.2.0 --aligner cellrangerarc` runs `cellranger-arc count`
   2.0.2 in nf-core's published container against `refdata-cellranger-arc-GRCh38-2020-A-2.0.0`,
   from a samplesheet in the pipeline's ARC shape (`sample_type` and `fastq_barcode` columns). Run
   on the inputs the pipeline's own ARC test uses, then on the E59 GEX and ATAC libraries.
2. **Thresholds.** The `cell_qc` entry on the ARC filtered matrix plus `atac_fragments.tsv.gz`. With a
   fragments file it also computes nucleosome signal and TSS enrichment with Signac, current
   release, the metrics the lab's thresholds are on. It then applies all five filters and writes
   the same TSV as phase 1.
3. **Report.** MultiQC's Cell Ranger module does not parse ARC output. `summary.csv` is one wide
   row per library with the sample ID first, which MultiQC custom content can ingest as a table
   through `custom_data` and a search pattern in the config, with no script. If that parse turns
   out to need reshaping, a converter is the fallback and is recorded as new code.

Acceptance: on the E59 libraries, a report with ARC summary metrics and the threshold table.

snATAC-only libraries (no GEX) would use the same script over `cellranger-atac` output. No source
exercises that path, so it is not built.

### Phase 5: one report across assays

1. `multiqc/multiqc_config.yml`: title, sample-name cleaning rules, the ARC custom-content
   section, and section order (thresholds first, then per-assay tool sections). The `report`
   entry runs one `multiqc` over each run's MultiQC data from phases 1 to 4, the
   custom-content TSVs and the ARC `summary.csv`. MultiQC's
   own software-versions section records what was run; the threshold TSVs carry assay and
   cells in and out, so there is no separate metadata table.
2. Finish the coverage table.
3. **Optional stretch, after everything else is accepted:** doublet annotation on the scRNA-seq
   library with `nf-core/scdownstream`, pinned to a named dev commit, fed the Cell Ranger
   filtered h5 through a hand-written samplesheet with `ambient_correction` off, `doublet_detection
   scdblfinder`, `doublet_removal false` and the absolute per-sample filters at zero. The
   pipeline's own MAD-based QC stays on, so the doublet count is over the cells that QC keeps, not
   the ones `cell_qc` counted. The count joins the threshold TSV as one more column. Nothing else
   depends on it; if it does not run at the pinned commit, it stays *not covered*.

Acceptance: one report built from the full-data runs with every assay section present, plus a
complete coverage table.

## Decisions

All made by the maintainer. None open.

- **Everything runs on Sage's Seqera Platform**, in the `complementaire-project` workspace, under `-profile sage`.
- **The repository moves to a Sage GitHub organization** and follows the conventions of `Sage-Bionetworks-Workflows` repositories: Apache-2.0 `LICENSE`, `.github/CODEOWNERS`, a pull request template, pre-commit hygiene hooks, and a CI workflow.
- **The four nf-core pipelines run unforked** (`rnaseq` 3.26.0, `atacseq` 2.1.2, `scrnaseq` 4.2.0, and `scdownstream` at its pinned commit), launched with sage-seqera-harness.
- **Multiome counting is `nf-core/scrnaseq --aligner cellrangerarc`**, so Seqera runs it like the other nf-core pipelines.
- **The scripts become one small Nextflow pipeline in nf-namhub-processing**, hand-written in the style of `nf-synapse`: `main.nf` chooses a workflow by `params.entry`, each step is a process under `modules/local/`, and `nextflow_schema.json` gives Seqera a launch form.
- **Data on Seqera is nf-core test profiles and full data converted from SRA.** Each nf-core pipeline is smoke-tested with `-profile test,sage`. Real inputs are the lab's public deposits, converted by nf-sra2fastq onto the workspace bucket and indexed into Synapse, on the full GRCh38 references in `s3://sage-igenomes` and the 10x `2020-A` references. The first real input is GSE195688's two human BMP ATAC replicates, SRR17818474 and SRR17818473, whose FASTQs are indexed into Synapse folder `syn78578643`.
- **TempO-Seq aligns with hisat2 and counts alignments at MAPQ 60 or above**, as EPA's `CompTox-httrpl` does (`hisat2 --no-spliced-alignment`, `aln_qual=60`).
- **CI checks this repository against its pinned harness and catalog**, with the harness's `check-project.yml`, and runs the pre-commit checks. nf-namhub-processing's pipeline keeps its own stub runs and nf-test suite.
- **The evidence the repository is written from is held outside it**: the source memos, the Sage surveys and the annotated publications list.
- Unchanged: human data only; references are Sage's defaults (GRCh38, the 10x `2020-A` builds), not the lab's; bulk RNA-seq runs STAR+Salmon only; bulk ATAC takes two replicates so consensus peaks run; per-cell QC is one R script with one thresholds profile, writing a count table and no filtered object, with ATAC metrics from Signac; doublet annotation is optional; Cell Ranger runs as the lab ran it; TempO-Seq follows EPA's commands and thresholds and reports its QC flag without enforcing it.

### What follows from them

**Repository layout.**

```
namhub-seqera-runs/
  project.yml                              the project, its Results page and its catalog pin
  runs.yml                                 every run
  params/<run>.yml                         each run's science params
  samplesheets/<run>.csv                   samplesheets of bucket paths, nf-core formats unchanged
  samplesheets/sra2fastq_<accession>.csv   one per source accession, for the conversion runs
  conf/macs2_nolambda.config               the MACS2 override for nf-core/atacseq
  pyproject.toml                           the harness pin
  plan.md, README.md, running.md
  LICENSE, .github/, .pre-commit-config.yaml
```


**How each run is launched.**

- Conversion: one nf-sra2fastq launch per source accession, before anything that reads its FASTQs.
- The nf-core pipelines: `uv run harness launch`, with `params/<run>.yml` over the catalog's presets and the samplesheet uploaded to the bucket, after `uv run harness test` on the pipeline's test profile. The MACS2 override is the `atacseq` run's own Nextflow config.
- `scdownstream` addresses the `scrnaseq` run's outputs directly, by bucket path in its samplesheet.

## Out of scope, on purpose

- Comparisons against published numbers.
- Mouse data of any kind.
- Airflow and the `orca-recipes` DAG factory, Synapse webhooks or CurationTask triggers, and
  samplesheet generation from Synapse annotations.
- Pre-pipeline file checks (`py-dcqc`) and the GEO and ENA metadata cross-checks in
  `Sage-Bionetworks/namhub_qc_scripts`.
- IDR, which is not in `nf-core/atacseq`. The coverage table records the gap and this plan does not fill it.
- Mass spectrometry, Visium and spatial, long-read, WGS and WES. Spatial stays out until the
  centers say which platform they are on: sequencing-based and imaging-based spatial need different
  pipelines, and the imaging one needs a cell-segmentation step no other assay here has.
- Any new data type, format or standard. Samplesheets and outputs are nf-core's or 10x's, unchanged.
- A report format other than MultiQC.
- Differential expression, clustering, WNN, or any analysis past QC. `nf-core/differentialabundance`
  2.0.0 is the next hop and is named here so nobody builds one.
