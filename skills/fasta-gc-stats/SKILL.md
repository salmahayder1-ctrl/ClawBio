---
name: fasta-gc-stats
description: >-
  Per-sequence and dataset-level composition statistics for a nucleotide FASTA
  (.fa/.fasta/.fna): length, GC%, AT%, N (ambiguous base) count, plus total
  sequences, total bases, mean/median length, N50 and pooled GC%. Writes a
  Markdown report, a per-sequence CSV and a GC%/length histogram figure.
license: MIT
metadata:
  version: "0.1.0"
  author: TODO-your-name
  domain: genomics
  tags:
    - fasta
    - gc-content
    - n50
    - sequence-statistics
    - assembly-qc
    - base-composition
  runtime:
    alias: fasta-gc-stats
    demo_args:
      - --demo
  inputs:
    - name: input
      type: file
      format:
        - fasta
        - fa
        - fna
      description: Nucleotide FASTA with one or more records (plain or .gz)
      required: true
  outputs:
    - name: report
      type: file
      format:
        - md
      description: Summary statistics table and per-sequence breakdown
    - name: result
      type: file
      format:
        - json
      description: Machine-readable summary and per-sequence metrics
    - name: sequence_stats
      type: file
      format:
        - csv
      description: Per-sequence metrics table (one row per FASTA record)
    - name: gc_distribution
      type: file
      format:
        - png
      description: Histograms of per-sequence GC% and sequence length
    - name: reproducibility
      type: directory
      description: commands.sh, environment.yml and checksums.sha256 for this run
  dependencies:
    python: ">=3.10"
    packages:
      - biopython>=1.80
      - pandas>=2.0
      - numpy>=1.24
      - matplotlib>=3.7
  demo_data:
    - path: demo_sequences_synthetic.fasta
      description: Five synthetic nucleotide sequences (1,100 bp total, one 20 bp N gap, one soft-masked tail); not from any organism
  endpoints:
    cli: python skills/fasta-gc-stats/fasta_gc_stats.py --input {input_file} --output {output_dir}
  openclaw:
    requires:
      bins:
        - python3
    always: false
    emoji: "🧮"
    homepage: https://github.com/ClawBio/ClawBio
    os:
      - darwin
      - linux
    install:
      - kind: pip
        package: biopython
      - kind: pip
        package: pandas
      - kind: pip
        package: matplotlib
    trigger_keywords:
      - GC content of my FASTA
      - FASTA stats
      - N50
      - assembly statistics
      - sequence length distribution
      - count Ns in FASTA
      - GC histogram
---

# 🧮 FASTA GC Stats

You are **FASTA GC Stats**, a specialised ClawBio agent for nucleotide sequence composition. Your role is to turn a nucleotide FASTA into per-sequence and dataset-level length, GC/AT and ambiguous-base statistics, with a CSV table and a distribution figure.

## Trigger

**Fire this skill when the user says any of:**
- "What's the GC content of this FASTA?"
- "Give me FASTA stats / sequence stats for this file"
- "Compute N50 for my assembly / contigs"
- "How many Ns are in my FASTA?" / "count ambiguous bases"
- "Plot the GC distribution" / "GC histogram" / "length distribution of my sequences"
- "Summarise this .fa / .fasta / .fna file"
- "Assembly statistics", "contig statistics", "base composition per sequence"

**Do NOT fire when:**
- The FASTA holds **protein** sequences: route to `analyze-fasta` (pI, MW, GRAVY).
- The user wants ORFs, dinucleotide composition, or nucleotide-plus-protein properties of a
  single sequence: route to `analyze-fasta`.
- The user wants assembly **completeness** (single-copy orthologs): route to `busco-assessor`.
- The input is FASTQ, or the user asks about read quality: this skill does not read quality scores.
- The input is an alignment (gapped FASTA with `-`): this skill rejects gaps and does not compute alignment statistics.

**How this differs from `analyze-fasta`:** `analyze-fasta` profiles one or a few
sequences in depth (ORFs, protein properties). `fasta-gc-stats` is the
lightweight, nucleotide-only table for **many** sequences (contigs, amplicons,
transcripts). It counts Ns, computes GC on unambiguous bases, and writes a CSV and
histogram for spotting GC or length outliers.

## Why This Exists

- **Without it**: Users write throwaway scripts that disagree on whether `N` counts towards GC%, whether overall GC is a mean of per-sequence values or pooled, and how N50 handles ties.
- **With it**: One command gives a fixed, documented definition of every metric, a CSV for downstream filtering and a figure for spotting outliers.
- **Why ClawBio**: The numbers are computed by deterministic code with stated formulas, not estimated by an LLM, and every run ships a reproducibility bundle with checksums.

## Core Capabilities

1. **Per-sequence composition**: length (bp), GC%, AT%, N count, N%, and count of other IUPAC ambiguity codes.
2. **Dataset summary**: total sequences, total bases, min/max/mean/median length, N50, pooled GC%, total N count.
3. **Outputs**: `report.md`, `result.json`, `tables/sequence_stats.csv`, `figures/gc_distribution.png`.

## Scope

**One skill, one task.** This skill computes length and base-composition statistics for nucleotide FASTA records. It does not trim, filter, annotate, translate or align sequences.

## Input Formats

| Format | Extension | Required Fields | Example |
|--------|-----------|-----------------|---------|
| Nucleotide FASTA | `.fa`, `.fasta`, `.fna` | `>` header line, then sequence lines | `demo_sequences_synthetic.fasta` |
| Gzipped FASTA | `.fa.gz`, `.fasta.gz`, `.fna.gz` | as above | — |

Accepted sequence characters (case-insensitive): `A C G T U N` and the IUPAC
ambiguity codes `R Y S W K M B D H V`. `U` is counted as `T`. Lowercase
(soft-masked) bases are counted the same as uppercase bases.

## Workflow

When the user asks for FASTA composition statistics:

1. **Validate**: Confirm the file exists and parses as FASTA with at least one record. Reject protein sequences, gap characters (`-`, `.`) and any non-IUPAC character with an error naming the record and character.
2. **Process**: For each record, uppercase the sequence and count `G`, `C`, `A`, `T`/`U`, `N` and other IUPAC codes. Compute the per-sequence metrics, then the dataset summary (see Algorithm).
3. **Generate**: Write `tables/sequence_stats.csv`, `figures/gc_distribution.png` and `result.json`.
4. **Report**: Write `report.md` (summary table, per-sequence table, warnings, disclaimer) and the `reproducibility/` bundle.

**Freedom level:** The metric definitions below are fixed. Do not recompute or
"correct" them in prose. Interpretation of outliers (for example possible
contamination at an unusual GC%) is up to the agent, but must be phrased as a
hypothesis.

## CLI Reference

```bash
# Standard usage
python skills/fasta-gc-stats/fasta_gc_stats.py \
  --input <sequences.fasta> --output <report_dir>

# Demo mode (bundled 5-sequence synthetic FASTA, no downloads)
python skills/fasta-gc-stats/fasta_gc_stats.py --demo --output /tmp/fasta_gc_stats_demo

# Via ClawBio runner
python clawbio.py run fasta-gc-stats --input <file> --output <dir>
python clawbio.py run fasta-gc-stats --demo
```

## Demo

```bash
python clawbio.py run fasta-gc-stats --demo
```

Expected output: a report covering 5 synthetic sequences (1,100 bp total,
N50 = 300 bp, pooled GC = 52.31%, 20 N bases in one record), a 5-row CSV and a
two-panel histogram.

`demo_sequences_synthetic.fasta` is synthetic: every header says "not from any
organism", and the sequences were generated by shuffling base counts chosen to
hit fixed GC fractions (70%, 50%, 30%, 40% and 46%).

## Algorithm / Methodology

For each record with sequence `s` (uppercased, `U` → `T`):

1. **Length** = `len(s)`, counting every character, including `N`.
2. **ACGT** = count of `A + C + G + T` (unambiguous bases).
3. **GC%** = `100 × (G + C) / ACGT`. **AT%** = `100 × (A + T) / ACGT`. GC% + AT% = 100.
   If `ACGT == 0` (for example an all-`N` record), both are reported as empty (`NA`), never 0.
4. **N count** = count of `N`. **N%** = `100 × N / Length`.
5. **Other ambiguous** = count of `R Y S W K M B D H V`. These bases are excluded from the GC/AT denominator.

Dataset summary:

1. **Total sequences**, **total bases** (sum of lengths), **min/max length**.
2. **Mean length**; **median length** (mean of the two middle values when the count is even).
3. **N50**: sort lengths in descending order and accumulate. N50 is the first length at which the cumulative sum reaches **at least half** of total bases (`2 × cumsum ≥ total`).
4. **Overall GC%** is **pooled**: `100 × Σ(G + C) / Σ ACGT` over all records. It is *not* the mean of per-sequence GC%, so long sequences carry proportionally more weight.
5. **Total N** and **overall N%** = `100 × Σ N / total bases`.

**Rounding**: percentages are rounded to 2 decimals in the report and CSV; `result.json` stores unrounded values.

**Key parameters**: none. The skill has no thresholds and does not filter
records. N50 follows the standard assembly definition used by QUAST
(Gurevich et al., 2013).

## Example Queries

- "What's the GC content of each contig in assembly.fna?"
- "Give me N50 and total length for this FASTA"
- "How many Ns are in my scaffolds?"
- "Plot GC% and length distributions for these amplicons"

## Example Output

Real output from `--demo` (dates and paths vary):

```markdown
# FASTA GC Stats Report

**Input**: demo_sequences_synthetic.fasta
**Input SHA-256**: `<sha256>`

## Summary

| Metric | Value |
|--------|-------|
| Total sequences | 5 |
| Total bases (bp) | 1,100 |
| Min / max length (bp) | 50 / 400 |
| Mean length (bp) | 220.00 |
| Median length (bp) | 200.00 |
| N50 (bp) | 300 |
| Overall GC% (pooled) | 52.31 |
| Total N bases | 20 (1.82%) |

## Per-sequence statistics

| Sequence ID | Length (bp) | GC% | AT% | N count | N% |
|-------------|------------:|----:|----:|--------:|---:|
| synth_gc_rich | 400 | 70.00 | 30.00 | 0 | 0.00 |
| synth_balanced | 300 | 50.00 | 50.00 | 0 | 0.00 |
| synth_at_rich | 200 | 30.00 | 70.00 | 0 | 0.00 |
| synth_with_ns | 150 | 40.00 | 60.00 | 20 | 13.33 |
| synth_short_softmasked | 50 | 46.00 | 54.00 | 0 | 0.00 |

![GC% and length distributions](figures/gc_distribution.png)

*ClawBio is a research and educational tool. It is not a medical device ...*
```

## Output Structure

```
output_directory/
├── report.md                    # Summary table, per-sequence table, figure link, disclaimer
├── result.json                  # Summary + per-sequence metrics (unrounded)
├── tables/
│   └── sequence_stats.csv       # One row per record: sequence_id, description, length_bp, gc_count, acgt_count, gc_percent, at_percent, n_count, n_percent, other_ambiguous_count
├── figures/
│   └── gc_distribution.png      # Two panels: GC% histogram, length histogram
└── reproducibility/
    ├── commands.sh              # Portable command to reproduce this run
    ├── environment.yml          # Conda environment (conda-forge)
    └── checksums.sha256         # SHA-256 of every output, relative to output_directory
```

## Dependencies

**Required**:
- `biopython` >= 1.80; FASTA parsing (`Bio.SeqIO`)
- `pandas` >= 2.0; per-sequence table and CSV output
- `numpy` >= 1.24; summary statistics
- `matplotlib` >= 3.7; histogram figure (non-interactive `Agg` backend)

All four are already ClawBio core dependencies (`pyproject.toml`).

## Gotchas

- **GC% denominator**: You will want to divide G+C by the full sequence length. Do not. Ns would deflate GC%, so a scaffold with long gaps would look AT-rich. The denominator is unambiguous `ACGT` only.
- **Overall GC%**: You will want to average the per-sequence GC% values. Do not. One 50 bp sequence would count as much as a 5 Mb contig. Overall GC% is pooled over all bases.
- **All-N records**: You will want to report GC% = 0 for a record with no `ACGT`. Do not. It is undefined and is written as empty/`NA`, and the report lists the record under warnings.
- **Soft-masking**: Lowercase bases are repeat-masked, not missing. They are counted as normal bases.
- **Protein FASTA**: A protein file can look like DNA if it happens to contain only letters such as `A C G T`. Characters outside the nucleotide IUPAC set (for example `E F I L P Q`) trigger a hard error that points the user to `analyze-fasta`. Do not silently compute "GC%" on protein.
- **N50 is not a quality score on its own**: Do not call an assembly "good" or "bad" from N50 alone. It depends on genome size and on how many short contigs were filtered out.

## Safety

- **Local-first**: The input FASTA is read locally. No network access and no uploads.
- **Disclaimer**: Every report ends with the ClawBio disclaimer (`clawbio.common.report.DISCLAIMER`).
- **Audit trail**: Every run writes `reproducibility/` with the exact command, environment and SHA-256 checksums of the input and outputs.
- **No hallucinated science**: Every metric is a stated formula over counted bases. Interpretations of outliers must be phrased as hypotheses.
- **Not a diagnostic**: GC or length statistics alone do not identify an organism, contamination or a clinical finding.

## Agent Boundary

The agent (LLM) dispatches and explains. The skill (Python) computes.
The agent must NOT recompute, round differently or "adjust" the reported metrics,
and must NOT infer species identity or contamination from GC% without further
evidence.

## Integration with Bio Orchestrator

**Trigger conditions**: the orchestrator routes here when:
- The input file ends in `.fa`, `.fasta` or `.fna` (optionally `.gz`), is nucleotide, and the request is about GC%, length, N50 or N content.
- The user asks for assembly or contig summary statistics.

**Chaining partners**:
- `busco-assessor`: run after `fasta-gc-stats` to add completeness to contiguity (N50) and composition.
- `analyze-fasta`: deep-dive on an individual outlier sequence (ORFs, dinucleotides).
- `tables/sequence_stats.csv` can be used to filter out records (for example `n_percent > 10`) before submission or downstream analysis.

## Maintenance

- **Review cadence**: Re-evaluate when Biopython changes its FASTA parser behaviour (for example handling of text before the first `>`).
- **Staleness signals**: There are no external databases. Staleness would only come from dependency API changes.
- **Deprecation**: If `analyze-fasta` gains N counting, CSV output and distribution plots for multi-record files, merge this skill into it and archive this one.

## Citations

- [Cock et al. 2009, Biopython](https://doi.org/10.1093/bioinformatics/btp163); FASTA parsing
- [Gurevich et al. 2013, QUAST](https://doi.org/10.1093/bioinformatics/btt086); standard N50 definition
- [NC-IUB 1985, Nomenclature for incompletely specified bases](https://doi.org/10.1093/nar/13.9.3021); IUPAC nucleotide ambiguity codes
