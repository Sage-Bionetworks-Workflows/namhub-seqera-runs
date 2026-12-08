# ada-seqera-runs

The Advanced Data Analytics team's runs on Sage's Seqera Platform, launched and recorded with [sage-seqera-harness](https://github.com/Sage-Bionetworks-Workflows/sage-seqera-harness). Run every command from this folder, with your Seqera token in `TOWER_ACCESS_TOKEN` and a Synapse login in `~/.synapseConfig`.

## Running a pipeline

### 1. Free checks

```bash
uv run harness check
```

Confirms every input file the samplesheets point to is on the workspace's bucket. It ends with `ok`.

```bash
uv run harness launch --dry-run sra2fastq_gse268877
```

Shows exactly what it would send to Seqera, without launching anything.

### 2. A cheap practice launch

```bash
uv run harness test sra2fastq_gse268877
```

Runs the pipeline on its own small test data, under `test-outputs/` on the bucket, and records nothing in Synapse.

### 3. A real run

```bash
uv run harness launch sra2fastq_gse268877
```

Prints a Seqera link, then status updates until the run ends. If you close the terminal, the run keeps going; record it later with `uv run harness sync`.

It worked when the [runs table](https://www.synapse.org/Synapse:syn78863194) has the run with status `SUCCEEDED` and the [metrics table](https://www.synapse.org/Synapse:syn78863197) has its rows.

### 4. Update the Results page

```bash
uv run harness wiki
```

Prints the page's address.

## More

[running.md](running.md) has every run, its inputs and every command; [plan.md](plan.md) is the spec behind them. The pipelines are described in [test-seqera-catalog](https://github.com/Sage-Bionetworks-Workflows/test-seqera-catalog), and the results live in the Synapse project [syn78863078](https://www.synapse.org/Synapse:syn78863078).
