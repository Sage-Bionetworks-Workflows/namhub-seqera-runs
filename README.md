# namhub-seqera-runs

NAMHub's runs on Sage's Seqera Platform: public GEO deposits from two Complement-ARIE Technology Development Centers, converted from SRA with nf-sra2fastq and processed with nf-core/rnaseq, nf-core/atacseq, nf-core/scrnaseq and nf-core/scdownstream, in the `complementaire-project` workspace. Runs and their QC metrics are recorded in the Synapse project [syn78863078](https://www.synapse.org/Synapse:syn78863078), whose Results page shows them.

The runs are launched and recorded with [sage-seqera-harness](https://github.com/Sage-Bionetworks-Workflows/sage-seqera-harness), at the version `pyproject.toml` pins, against the pipeline catalog [test-seqera-catalog](https://github.com/Sage-Bionetworks-Workflows/test-seqera-catalog) at the tag `project.yml` pins:

```bash
uv run harness check
uv run harness launch rnaseq
```

[running.md](running.md) has the runs, their inputs and every command; [plan.md](plan.md) is the spec behind them.
