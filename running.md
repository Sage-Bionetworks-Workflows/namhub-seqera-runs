# Running it

How each run is configured, launched and recorded. [README.md](README.md) says what the project is; [plan.md](plan.md) is the spec behind it.

Every command here is `uv run harness`, from the root of this repository, at the harness version `pyproject.toml` pins and against the catalog tag `project.yml` pins. `runs.yml` names each run's pipeline, revision, presets, outdir and the runs it follows; `params/<run>.yml` holds its science params only, and the harness supplies `input` and `outdir`. What is true of a pipeline at Sage for every project, such as the GRCh38 preset for nf-core/rnaseq and the Nextflow version each revision needs, is in the catalog, [test-seqera-catalog](https://github.com/Sage-Bionetworks-Workflows/test-seqera-catalog).

## What the workspace needs

| Item | Where it comes from |
|---|---|
| Launch rights in `complementaire-project` | The workflows team. Workspaces are provisioned by [nextflow-infra](https://github.com/Sage-Bionetworks-Workflows/nextflow-infra). |
| A `SYNAPSE_AUTH_TOKEN` workspace secret that can write to the project | The workflows team. `nf-synapse` reads it to stage samplesheets and to index outputs. |
| `refdata-gex-GRCh38-2020-A`, for the Cell Ranger run | NTAP's copy at `s3://ntap-add5-project-tower-bucket/reference/10x_references/`, read in place. It needs cross-account read from this workspace; `params/scrnaseq.yml` carries the fallback. |
| `refdata-cellranger-arc-GRCh38-2020-A-2.0.0`, for the Cell Ranger ARC run | Unpacked once under `s3://complementaire-project-tower-bucket/reference/10x_references/`, from [refdata-cellranger-arc-GRCh38-2020-A-2.0.0.tar.gz](https://cf.10xgenomics.com/supp/cell-arc/refdata-cellranger-arc-GRCh38-2020-A-2.0.0.tar.gz) (14.9 GB). No Sage workspace has one. |
| The workspace's `complementaire-project` AWS credentials in Seqera | Data Explorer writes samplesheets to the bucket with them. |
| An `aws s3` route into the bucket, or a job that runs inside AWS | To unpack the ARC reference without pulling 14.9 GB through a laptop. |
| [uv](https://docs.astral.sh/uv/), the [`tw` CLI](https://github.com/seqeralabs/tower-cli/releases), and a Seqera personal access token in `TOWER_ACCESS_TOKEN` | The token is created in the Seqera web UI. Never commit it. The workspace's ID and API endpoint come from the catalog's workspace file, not the environment. |
| Synapse credentials in `~/.synapseConfig` or `SYNAPSE_AUTH_TOKEN` | For recording runs and writing the Results page. |

The bulk GRCh38 references (fasta, GTF, STAR and Bowtie2 indexes) come from `s3://sage-igenomes`, which `-profile sage` sets as `igenomes_base`. Nothing needs uploading for them.

## Inputs

The lab deposits are public in SRA, and SRA hands a run over as a `.sra` object: a container holding every read in each spot. That container is a transport format. It is read where it sits, converted, and never copied, kept or indexed; the FASTQs that come out of it are the artifact. [nf-sra2fastq](https://github.com/Sage-Bionetworks-Workflows/nf-sra2fastq) does the conversion, checking each FASTQ's read count and base count against the `.sra`'s own totals before publishing it, and writes the results to the workspace bucket. synindex then registers them in the project, so Synapse holds the record of every FASTQ a run consumed.

The `.sra` objects are read from `s3://sra-pub-run-odp`, NCBI's Open Data bucket, which sits in `us-east-1` alongside the compute `-profile sage` uses. Reading them over `s3://` rather than `https://` lets Nextflow fetch one run in parallel ranged parts; the runs here reach 17 GB, so the scheme matters more than the bucket. ENA's prebuilt FASTQs would skip the conversion entirely, but ENA drops technical reads: it has no copy of GSE260926's 24 bp ATAC barcode read, without which Cell Ranger ARC cannot run. SRA's normalized objects keep every read, which is why they are the source.

One conversion run per accession, each with its own samplesheet:

| Conversion samplesheet | Covers | Feeds |
|---|---|---|
| `sra2fastq_gse195688.csv` | SRR17818474, SRR17818473, SRR17818510 to SRR17818513 | `atacseq.csv`, `rnaseq.csv` |
| `sra2fastq_gse267139.csv` | SRR28982099 | `scrnaseq.csv` |
| `sra2fastq_gse260926.csv` | SRR28237197 to SRR28237200 | `scrnaseq_arc.csv` |
| `sra2fastq_gse268877.csv` | SRR29262059, SRR29262060, SRR29262073, SRR29262074, SRR29262102, SRR29262101 | no run in this project; GSE268877 is TempO-Seq, which no catalog pipeline runs |

A conversion samplesheet's `sample` column is the run accession and its `sra` column is the object's S3 URI. The optional `library` and `lane` columns name the 10x library a run belongs to; given them, nf-sra2fastq publishes the run's FASTQs under 10x's `<library>_S1_L00<lane>_<read>_001.fastq.gz` convention instead of the read-index names. A single-read run publishes as `<sample>.fastq.gz`, with no read index.

The `reads` column declares which read is which. It is set only on `sra2fastq_gse267139.csv`, where it has to be: that run's barcode read was sequenced to 150 bp, so the SRA types it biological alongside the cDNA read and no length tells the two apart. Everywhere else nf-sra2fastq infers the labels from each read's length and type, and stops rather than guess when the layout does not resolve, which is the failure worth having: a mislabeled barcode read produces a plausible, wrong count matrix.

The layout a run records is what the inference reads, and it is worth checking before a launch rather than after one. `vdb-dump -R 1 -C READ_LEN,READ_TYPE <accession>` prints it, which is the call nf-sra2fastq's `SRA_STAT` makes.

What each pipeline samplesheet draws on:

| Samplesheet | Source | Runs, in samplesheet row order |
|---|---|---|
| `atacseq.csv` | GSE195688, human BMP-treated ATAC | `BMP` replicate 1 is SRR17818474 (GSM5848465), replicate 2 is SRR17818473 (GSM5848466) |
| `rnaseq.csv` | GSE195688, library H9_T_44_rep1 (GSM5848444) | SRR17818510 to SRR17818513, one row per NextSeq lane; the pipeline merges them |
| `scrnaseq.csv` | GSE267139, E59 distal femur epiphysis (GSM8260792) | SRR28982099. R1 is the barcode read, sequenced at 150 bp; Cell Ranger uses its first 28 bases |
| `scrnaseq_arc.csv` | GSE260926, E59 distal femur | GEX SRR28237197 and SRR28237198 (GSM8128136), ATAC SRR28237199 and SRR28237200 (GSM8128137), one row per lane |
| `scdownstream.csv` | the `scrnaseq` run's Cell Ranger output | E59_EP's `filtered_feature_bc_matrix.h5` |

**GSE195688 goes first.** Converting it fills both `atacseq.csv` and `rnaseq.csv`, and its ATAC pair is the first real input of the project. Its FASTQs are indexed into Synapse folder `syn78578643`.

**The Multiome reads need care.** GSE260926's spots hold four reads, which SRA writes in read-index order: R1, R2, I1, I2 for GEX, and R1, R2 barcode, I1, R3 for ATAC. The Cell Ranger ARC path reads each library's name and each file's read identity from the file name, which is what the `library` and `lane` columns of `sra2fastq_gse260926.csv` are for: they put GEX and ATAC under separate library names. In `scrnaseq_arc.csv`, `gex` rows take R1 and R2 and leave `fastq_barcode` empty; `atac` rows take R1 as `fastq_1`, R3 as `fastq_2` and the R2 barcode read as `fastq_barcode`.

`scdownstream.csv` points at the `scrnaseq` run's outputs on the workspace bucket, at the outdir `runs.yml` gives it. `harness check` confirms each such path exists before a launch.

## Launching

### Checking

```bash
uv run harness check
```

Checks every run, or the runs named: every file parses, every run's pipeline, revision and preset exist in the pinned catalog, and every `after` names a run; then every path on the workspace bucket that a samplesheet names exists, and each samplesheet passes its pipeline's own schema at the pinned revision. Paths on other buckets, such as `s3://sra-pub-run-odp`, are listed as unchecked, since Data Explorer browses only the workspace's own bucket. `--offline` does the first half only and calls nothing; it is what CI runs.

### Launching runs

```bash
uv run harness launch sra2fastq_gse267139
```

```bash
uv run harness launch --after <conversion run ID> scrnaseq
```

For each run named, the harness checks it as above, refuses a run whose name is already submitted or running, uploads `samplesheets/<run>.csv` to `s3://complementaire-project-tower-bucket/samplesheets/namhub-processing/<run>/` through Seqera Data Explorer, and launches the pipeline at its pinned revision under `-profile sage`, with the catalog's presets, then `params/<run>.yml`, then `input` and `outdir`. Every launch carries the harness's retry config, then the revision's own config from the catalog, then the run's (`conf/macs2_nolambda.config` for `atacseq`), and a pre-run script that sets the Nextflow version the catalog gives for the revision. It then prints each run's status changes and failed tasks until every run has ended, and when a run fails, the head job's error.

`--after <run ID>` waits for that Seqera run to succeed before checking the bucket or launching anything, which is how a pipeline follows the conversion that feeds it. `runs.yml`'s `after` lists the same order, and `--dry-run` shows it; the launch itself waits only on `--after`.

`--dry-run` runs the checks and prints each run's SeqeraKit launch file and its resolved params, each value with the file it came from, without launching anything.

The retry config keeps the `sage` profile's task sizes and its larger retries for a task that was killed or crashed (the exit codes in the profile's `exit_status_scaling`), and stops the run on any other failure rather than repeating it five times. A task whose spot instance is reclaimed is resubmitted by AWS Batch, up to five times.

The samplesheet goes up through Data Explorer, which writes with the workspace's own AWS credentials; a personal AWS role is refused by the bucket's KMS key.

If the harness exits while runs are going, they keep going; `uv run harness sync` records them later.

### Testing a pipeline first

```bash
uv run harness test rnaseq
```

Launches the run's pipeline, revision, config and Nextflow version under `-profile test,sage` with only `outdir` set, under `s3://complementaire-project-tower-bucket/test-outputs/<run>/`, named `test_<run>`. It is not recorded in Synapse. A new pipeline or revision proves its launch path this way before real data goes through it.

### Resuming a failed run

```bash
uv run harness resume <run ID> scrnaseq
```

Relaunches that ended run on the commit it ran, with the run's current params, config and Nextflow version, and reuses every task it finished. The harness refuses when `runs.yml` pins a different revision from the one the run ran, since a relaunch runs the old commit; launch the run anew instead. A run that ended before Nextflow started has nothing cached, and is relaunched from scratch. The relaunch is recorded as a new run.

### Without the harness

```bash
uv run harness seqerakit --out seqerakit rnaseq
```

Writes `seqerakit/rnaseq/launch.yml`, a SeqeraKit launch file, with `params.json`, `nextflow.config` and `pre-run.sh` beside it: exactly what `harness launch` runs. Anyone with [SeqeraKit](https://github.com/seqeralabs/seqera-kit) and a token reruns the run from that folder with `seqerakit launch.yml`, with no harness, against the samplesheet already on the bucket.

## Results in Synapse

Runs and their QC are recorded in the Synapse project [ADA processing test](https://www.synapse.org/Synapse:syn78863078), in two tables the harness writes as runs launch and end:

- `runs` (syn78863194): one row per Seqera run, added at launch with the time Seqera received it, and its status and completion time set when it ends.
- `metrics` (syn78863197): one row per run, sample and metric, for each run's latest succeeded launch, loaded when that launch succeeds, by the readers the catalog names for its revision: MultiQC's general statistics for the nf-core runs, each Cell Ranger ARC `summary.csv` for `scrnaseq_arc`, and nf-sra2fastq's FASTQ manifest for the conversions. When a run's MultiQC data cannot be found exactly once, nothing is loaded and what is recorded is kept. Loading a launch's metrics replaces those of the run's earlier launches, which stay in `runs`. `threshold`, `passes` and `lab_value` stay empty until a reader fills them.

A recording failure is printed and does not stop a launch.

```bash
uv run harness sync
```

Brings every run in the table that has not ended up to date with Seqera, recording each one that has ended; with `--wait` it repeats every ten minutes until every run has ended, so it can be left running in the background with `nohup`.

```bash
uv run harness refresh --dry-run
```

Reads the metrics of each run's latest succeeded launch as `refresh` would and prints where they differ from the `metrics` table (`+` new, `-` gone, `~` changed), writing nothing. `refresh` without `--dry-run` brings every run up to date, ended or not, so a change to a reader or a catalog entry reaches runs already recorded. `uv run harness ended <run ID>` records one run's end and metrics.

```bash
uv run harness wiki
```

Writes the project's Results page from `project.yml`'s `wiki` block: the introduction, the Runs table, a section per assay, and each run's metrics across its samples, all live queries of the two tables.

## The runs, in order

| Run | Needs first |
|---|---|
| `sra2fastq_gse195688` | nothing |
| `atacseq`, `rnaseq` | `sra2fastq_gse195688` |
| `sra2fastq_gse267139` | nothing |
| `scrnaseq` | `sra2fastq_gse267139` |
| `sra2fastq_gse260926` | nothing |
| `scrnaseq_arc` | `sra2fastq_gse260926`, and the Cell Ranger ARC reference unpacked on the bucket (see [What the workspace needs](#what-the-workspace-needs)) |
| `scdownstream` | `scrnaseq` |
| `sra2fastq_gse268877` | nothing |

Before a conversion, check the read layout of each 10x run with `vdb-dump`, as described under [Inputs](#inputs).

## Repository layout

```
project.yml                              the project: workspace, Synapse project, bucket prefixes, Results page, catalog pin
runs.yml                                 every run: pipeline and revision, presets, dataset, outdir, config, after
params/<run>.yml                         each run's science params
samplesheets/<run>.csv                   samplesheets of bucket paths, nf-core formats unchanged
samplesheets/sra2fastq_<accession>.csv   one per source accession, for the conversion runs
conf/macs2_nolambda.config               the MACS2 override for nf-core/atacseq
pyproject.toml                           pins sage-seqera-harness
plan.md, running.md                      the spec and the launch steps
```

CI runs the harness's `check-project.yml`, which is `harness check --offline` with the pinned harness and catalog, and the pre-commit hygiene hooks in `.pre-commit-config.yaml` (`pre-commit install` to run them on every commit). It needs no credential and calls neither Seqera nor Synapse.
