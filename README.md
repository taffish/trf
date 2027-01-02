# Tandem Repeats Finder

Tandem Repeats Finder detects tandem repeats in DNA sequences and can return a masked FASTA file.

Tandem Repeats Finder is developed by the [Tandem Repeats Finder project](https://tandem.bu.edu/trf/trf.html). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `trf` · `4.09.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/trf/4.09.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/trf) and [GHCR](https://github.com/taffish/trf/pkgs/container/trf).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Tandem Repeats Finder 4.09.1 provides `trf` for DNA FASTA input. Its banner reports `4.09`, and file-output modes can return a nonzero status after writing valid results.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install trf 4.09.1-r1
```

## Quick Start

Use `input.fa` in a fresh writable directory. Ordinary TRF file mode can return a nonzero status after writing results.

```sh
taf-trf-v4.09.1-r1 trf input.fa 2 7 7 80 10 50 500
```

Check the actual HTML outputs before interpreting the exit status.

## Usage

### Additional examples

Show the TAFFISH package version:

```sh
taf-trf --version
```

Show the upstream TRF version banner. TRF uses `-v` for this, so pass it after
`--` or use command mode:

```sh
taf-trf -- -v
taf-trf trf -v
```

Run a standard tandem-repeat scan:

```sh
taf-trf trf input.fa 2 7 7 80 10 50 500
```

Write `.dat` and masked FASTA outputs while suppressing HTML:

```sh
taf-trf trf input.fa 2 7 7 80 10 50 500 -d -m -h
```

Write compact multi-sequence NGS-style output to stdout:

```sh
taf-trf trf input.fa 2 7 7 80 10 50 500 -ngs > repeats.dat
```

Pipe FASTA input through TRF in `-ngs` mode:

```sh
cat input.fa | taf-trf trf - 2 7 7 80 10 50 500 -ngs > repeats.dat
```

### TRF Arguments

The upstream positional form is:

```text
trf File Match Mismatch Delta PM PI Minscore MaxPeriod [options]
```

Common options:

```text
-m        write masked sequence file
-f        write flanking sequence
-d        write data file
-h        suppress HTML output
-r        disable redundancy elimination
-l N      maximum tandem-repeat length expected, in millions
-ngs      compact .dat output to stdout; supports File=- for stdin
```

### Wrapper Notes

The TAFFISH wrapper reserves `-h`, `--help`, `-v`, `--version`, `--compile`, and
`--` for wrapper-level behavior. With `command_mode=true`, a first non-option
argument is treated as an executable inside the container. Since TRF normally
starts with a FASTA filename, do not write `taf-trf input.fa ...` or
`taf-trf -- input.fa ...`; name the upstream executable explicitly:

```sh
taf-trf trf input.fa 2 7 7 80 10 50 500 -d -m -h
```

For upstream option-leading calls such as the version banner, use `--` or name
the executable explicitly:

```sh
taf-trf -- -v
taf-trf trf -v
```

TRF does not provide a conventional standalone `--help` command. Running it
without enough positional arguments prints the upstream usage text and exits
non-zero.

### TAFFISH help

```sh
taf-trf-v4.09.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/trf/4.09.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Outputs

By default, TRF writes HTML reports next to the input file. Depending on
options, it can also write:

```text
INPUT.PARAMS.dat       tabular repeat data when -d is used
INPUT.PARAMS.mask      masked FASTA when -m is used
INPUT.PARAMS.summary.html and per-sequence HTML reports by default
stdout compact .dat    when -ngs is used
```

In ordinary file-output modes, upstream TRF can return a non-zero status even
after writing valid output files. The `-ngs` mode is the upstream-documented
mode that returns 0 on success. For scripted file-output runs, check the
expected output files as well as the exit status.

## Technical Details

Release: [v4.09.1-r1](https://github.com/taffish/trf/tree/v4.09.1-r1) · [Package manifest](https://github.com/taffish/trf/blob/6735cd59e4c10c1d978dc22b3de86e7b8e70a188/taffish.toml) · Image: `ghcr.io/taffish/trf:4.09.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Tandem Repeats Finder](https://github.com/Benson-Genomics-Lab/TRF),
the TRF command-line program for detecting tandem repeats in DNA FASTA
sequences.

This app packages upstream TRF `v4.09.1` as `trf 4.09.1-r1`. The default
TAFFISH command runs the upstream `trf` executable directly, and command mode
remains enabled so the same image can also be inspected explicitly with
`taf-trf trf ...`. Because TRF's normal first argument is a FASTA filename, use
explicit command mode for ordinary analysis calls.

Package metadata:

```text
name: trf
command: taf-trf
version: 4.09.1-r1
kind: tool
image: ghcr.io/taffish/trf:4.09.1-r1
upstream release: v4.09.1
upstream runtime banner: Tandem Repeats Finder, Version 4.09
```

</details>

<details>
<summary>Container Contents</summary>

The image contains:

```text
trf
Debian glibc runtime
upstream README, INSTALL, history, and AGPL license text under /opt/trf
```

No external aligners, genome indexes, databases, plotting tools, or helper
executables are required by TRF at runtime. Prepare FASTA inputs outside this
app and pass them directly to `taf-trf`.

</details>

<details>
<summary>Build Notes</summary>

The Dockerfile builds from the upstream `v4.09.1` Git tag and verifies commit
`8c4af0f32ca1da631d7b8ac1da35486d7a122e23`. The binary is compiled from source
inside the image instead of copying an upstream prebuilt `trf409.linux64`
release asset, keeping the package native on both declared platforms:

```text
linux/amd64
linux/arm64
```

Upstream `v4.09.1` is the open-source licensed official release and is described
by upstream as otherwise identical to `v4.09`. The source tree's autotools
package metadata also contains `4.10.0-rc.2`, but the TRF runtime banner and
source `versionstring` report `Version 4.09`; the package version follows the
official release tag `v4.09.1`.

</details>

<details>
<summary>Smoke Coverage</summary>

The package smoke checks are self-contained and offline. They verify:

```text
trf command existence
runtime version banner: Tandem Repeats Finder, Version 4.09
upstream usage text on insufficient arguments
glibc linkage through ldd
compact -ngs output on a tiny multi-sequence FASTA
.dat and .mask file creation from -d -m -h
default HTML report creation
```

Smoke tests validate the container, command surface, and small functional paths.
They do not replace full biological validation on production genome datasets.

</details>

<details>
<summary>Maintainer Commands</summary>

```sh
taf check
taf build
docker build -t ghcr.io/taffish/trf:4.09.1-r1 -f docker/Dockerfile .
taf publish --release --dry-run
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: AGPL-3.0-or-later.

### Upstream

- Project: Tandem Repeats Finder
- Source: <https://github.com/Benson-Genomics-Lab/TRF>
- Homepage: <https://tandem.bu.edu/trf/trf.html>
- Packaged release: <https://github.com/Benson-Genomics-Lab/TRF/releases/tag/v4.09.1>
- Upstream license: AGPL-3.0-or-later
- Citation: Benson 1999, *Nucleic Acids Research*
- DOI: <https://doi.org/10.1093/nar/27.2.573>
- PMID: <https://pubmed.ncbi.nlm.nih.gov/9862982/>

### License

The TAFFISH packaging files are licensed under Apache-2.0. Upstream TRF is
distributed under the GNU Affero General Public License v3.0 or later.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
