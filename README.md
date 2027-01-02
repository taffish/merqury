# Merqury

Merqury evaluates genome assembly quality, completeness and phasing from k-mer counts without a reference genome.

Merqury is developed by the [Merqury project](https://github.com/marbl/merqury). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `merqury` · `1.4.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/merqury/1.4.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/merqury) and [GHCR](https://github.com/taffish/merqury/pkgs/container/merqury).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Merqury 1.4.1 defaults to `merqury.sh`. Its alias is `merqury`.

- Meryl 1.4.1 supplies `meryl` and `meryl-lookup` for k-mer databases. `best_k.sh` estimates a suitable k-mer length.
- `qv.sh` and `merqury-mash.sh` estimate assembly quality. `spectra-cn.sh` and `plot_spectra_cn.R` produce copy-number spectra and plots.

Supply your own read database. Optional Slurm submission scripts require external `sbatch` and BigWig conversion scripts require external `wigToBigWig`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install merqury 1.4.1-r1
```

## Quick Start

Use `asm1.fasta` and a matching read database directory `read-db.meryl/` in a fresh writable workspace. Reserve `out_prefix` and avoid an existing `asm1.meryl/`.

```sh
taf-merqury-v1.4.1-r1 merqury.sh read-db.meryl asm1.fasta out_prefix
```

Read `out_prefix.qv` for quality estimates and `out_prefix.completeness.stats` for completeness.

## Usage

Show TAFFISH app help:

```sh
taf-merqury --help
```

Show the TAFFISH package version:

```sh
taf-merqury --version
```

Show upstream Merqury usage:

```sh
taf-merqury merqury.sh
taf-merqury --
```

Run the standard single-machine Merqury workflow:

```sh
taf-merqury merqury.sh read-db.meryl asm1.fasta out_prefix
```

Run with homopolymer-compressed input Meryl databases:

```sh
taf-merqury merqury.sh -c read-db.hpc.meryl asm1.fasta out_prefix
```

Run a two-assembly evaluation:

```sh
taf-merqury merqury.sh read-db.meryl asm1.fasta asm2.fasta out_prefix
```

Run trio/hap-mer mode:

```sh
taf-merqury merqury.sh read-db.meryl mat.hapmer.meryl pat.hapmer.meryl asm1.fasta out_prefix
```

Run a two-assembly trio/hap-mer evaluation:

```sh
taf-merqury merqury.sh read-db.meryl mat.hapmer.meryl pat.hapmer.meryl asm1.fasta asm2.fasta out_prefix
```

Build a read k-mer database with bundled Meryl:

```sh
taf-merqury meryl k=21 memory=64 count reads.fastq.gz output read-db.meryl
```

Estimate a good k size:

```sh
taf-merqury best_k.sh 3100000000
```

Run a focused QV-only helper:

```sh
taf-merqury qv.sh read-db.meryl asm1.fasta out_prefix
```

Run the Mash-based fast QV estimate helper:

```sh
taf-merqury merqury-mash.sh 21 asm1.fasta reads.fofn 8
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
treated as a command available inside the container. The clearest form is:

```sh
taf-merqury merqury.sh ...
taf-merqury meryl ...
taf-merqury merqury-mash.sh ...
taf-merqury spectra-cn.sh ...
taf-merqury plot_spectra_cn.R --help
```

Option-leading calls can use the default command with `--`:

```sh
taf-merqury -- read-db.meryl asm1.fasta out_prefix
```

### TAFFISH help

```sh
taf-merqury-v1.4.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/merqury/1.4.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Merqury assumes Meryl databases are directories named with the `.meryl` suffix.
The main workflow accepts:

```text
merqury.sh [-c] <read-db.meryl> [<mat.meryl> <pat.meryl>] <asm1.fasta> [asm2.fasta] <out>
```

Use `-c` when the input Meryl databases are homopolymer-compressed and the
assembly FASTA is not. Merqury `v1.4.1` also supports gzipped assembly FASTA
files for the standard workflow.

Typical outputs include:

```text
<out>.qv
<out>.completeness.stats
<out>.<asm>.spectra-cn.*.png
<out>.spectra-asm.*.png
<asm>_only.bed
<asm>_only.wig
logs/
```

When the read k-mer database and assembly are identical, the assembly-only BED
and WIG files can legitimately be empty.

Merqury creates assembly Meryl databases such as `asm1.meryl` in the current
working directory if they do not already exist. Avoid naming assemblies or
hap-mer databases in a way that collides with generated `.meryl` directories.

Meryl uses OpenMP and may use all available CPUs by default. Set
`OMP_NUM_THREADS` through your container backend or shell when you need a fixed
thread count.

## Technical Details

Release: [v1.4.1-r1](https://github.com/taffish/merqury/tree/v1.4.1-r1) · [Package manifest](https://github.com/taffish/merqury/blob/fe51efa55a3440dfc442dbc1d6709a66783b1136/taffish.toml) · Image: `ghcr.io/taffish/merqury:1.4.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Merqury](https://github.com/marbl/merqury), a k-mer based
toolkit for reference-free genome assembly evaluation, QV estimation,
completeness analysis, spectra plots, and trio hap-mer phasing assessment.

This package tracks the latest tagged upstream release, Merqury `v1.4.1`, and
packages it with upstream-recommended Meryl `v1.4.1`, Mash, R plotting
dependencies, Java, BEDTools, SAMtools, and common compression helpers in one
container.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install merqury
```

Install the exact release:

```sh
taf install merqury 1.4.1-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

This app is `linux/amd64` only. The Docker and Podman wrapper declares
`--platform linux/amd64`, so arm64 hosts such as Apple Silicon Macs can run it
through container emulation. Native `linux/arm64` is not claimed because Meryl
`v1.4.1` builds x86 SSE code in its utility library.

</details>

<details>
<summary>Packaged Commands</summary>

The image puts these Merqury directories on `PATH`:

```text
/opt/merqury
/opt/merqury/build
/opt/merqury/eval
/opt/merqury/plot
/opt/merqury/trio
/opt/merqury/util
```

Important bundled commands and scripts include:

```text
merqury.sh
merqury
merqury-mash.sh
best_k.sh
meryl
meryl-lookup
mash
qv.sh
spectra-cn.sh
per_seq_qv.sh
hapmers.sh
spectra-hap.sh
hap_blob.sh
phase_block.sh
block_n_stats.sh
switch_error.sh
plot_spectra_cn.R
plot_blob.R
plot_block_N.R
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It downloads and verifies:

```text
Merqury v1.4.1 source archive
Meryl v1.4.1 source archive
Meryl utility submodule source at its v1.4.1 gitlink
```

It builds Meryl from source and installs Merqury's shell, Java, and R scripts.
Runtime dependencies include:

```text
bash, meryl, meryl-lookup, mash, Rscript, argparse, ggplot2, scales,
Java runtime, bedtools, samtools, pigz, gzip, bzip2, xz
```

The image is built and validated for:

```text
linux/amd64
```

Meryl `v1.4.1` is distributed upstream with a Linux amd64 binary, and its source
build currently uses x86 SSE headers. For that reason this TAFFISH image is
published as `linux/amd64` only.

</details>

<details>
<summary>Boundaries</summary>

This package tracks Merqury `v1.4.1`, which upstream describes as compatible
and tested with Meryl `v1.4.1`. The `-c` Merqury workflow for
homopolymer-compressed Meryl databases is included from the tagged release and
is no longer treated as unreleased `master` behavior.

The Mash-based fast QV helper `merqury-mash.sh` is included and `mash` is
bundled in the image. This helper is a quick estimate path and is not a
replacement for the full Merqury workflow.

The Slurm `_submit_*.sh` wrappers are included as upstream files, but the image
does not bundle or configure Slurm `sbatch`; adapt those scripts to your site
environment if you use them.

The core Merqury workflow writes `.wig` files. The optional BigWig helper
scripts that call UCSC `wigToBigWig` are included, but `wigToBigWig` is not
bundled in this image. Convert `.wig` files with a separate UCSC tools app or
local site installation when needed.

The image does not download large example data or public pre-built Meryl
databases. Fetch those explicitly in your workflow if you want to reproduce the
upstream Arabidopsis or human examples.

</details>

<details>
<summary>Smoke Test</summary>

The TAFFISH smoke metadata checks:

```text
exist: merqury.sh, merqury, merqury-mash.sh, best_k.sh, qv.sh,
       spectra-cn.sh, plot_spectra_cn.R, meryl, meryl-lookup,
       mash, Rscript, java, bedtools, samtools, pigz, bash
test:  packaged Merqury version marker reports 1.4.1
test:  packaged Meryl version marker reports 1.4.1
test:  MERQURY is set to /opt/merqury
test:  Merqury usage including -c, merqury-mash.sh usage, best_k.sh,
       Meryl help, meryl-lookup help, and Mash version
test:  R packages argparse, ggplot2, scales are loadable
test:  Java, BEDTools, SAMtools, and pigz are callable
test:  a tiny offline FASTA can be counted with Meryl and analyzed by
       merqury.sh, producing QV, completeness, spectra plots, and wig output
```

This validates container wiring and a minimal non-trio Merqury path. It does
not validate large-genome performance, biological accuracy, trio switch-error
interpretation, Slurm submission, BigWig conversion, or external database
download workflows.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Public Domain.

### License Boundary

The TAFFISH app packaging files are licensed under Apache-2.0. The packaged
upstream Merqury software is covered by: Public Domain. Bundled Meryl, Mash,
Debian packages, third-party components, datasets, models, and external
resources keep their own license terms.

### Upstream

- Project: Merqury
- Source: <https://github.com/marbl/merqury>
- Release: <https://github.com/marbl/merqury/releases/tag/v1.4.1>
- Bundled Meryl: <https://github.com/marbl/meryl/releases/tag/v1.4.1>
- Upstream license: Public Domain / United States Government Work notice
- Citation: Rhie et al. 2020, doi:10.1186/s13059-020-02134-9, PMID:32928274

The repository wrapper, Dockerfile, README/help, smoke metadata, and release
notes are TAFFISH packaging files under Apache-2.0. Upstream Merqury, bundled
Meryl, Mash, and Debian packages are distributed under their own upstream terms.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
