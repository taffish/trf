taf-trf 4.09.1-r1

TAFFISH wrapper for Tandem Repeats Finder, the TRF command-line program for
detecting tandem repeats in DNA FASTA sequences.

Usage:
  taf-trf [-h | --help]
  taf-trf [-v | --version]
  taf-trf trf FILE MATCH MISMATCH DELTA PM PI MINSCORE MAXPERIOD [OPTIONS...]
  taf-trf -- [TRF_ARGS...]
  taf-trf COMMAND [ARGS...]
  taf-trf --compile [TRF_ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream version:
  taf-trf -- -v
  taf-trf trf -v

Examples:
  taf-trf trf input.fa 2 7 7 80 10 50 500
  taf-trf trf input.fa 2 7 7 80 10 50 500 -d -m -h
  taf-trf trf input.fa 2 7 7 80 10 50 500 -f
  taf-trf trf input.fa 2 7 7 80 10 50 500 -ngs > repeats.dat
  cat input.fa | taf-trf trf - 2 7 7 80 10 50 500 -ngs > repeats.dat

TRF positional arguments:
  File          FASTA input file, or - for stdin in -ngs mode
  Match         matching weight
  Mismatch      mismatching penalty
  Delta         indel penalty
  PM            match probability, whole number
  PI            indel probability, whole number
  Minscore      minimum alignment score to report
  MaxPeriod     maximum period size to report

Common TRF options:
  -m            write masked sequence file
  -f            write flanking sequence
  -d            write data file
  -h            suppress HTML output
  -r            disable redundancy elimination
  -l N          maximum tandem-repeat length expected, in millions
  -ngs          compact .dat output to stdout; supports File=- for stdin

Outputs:
  By default, TRF writes HTML reports next to the input FASTA.
  -d writes INPUT.PARAMS.dat.
  -m writes INPUT.PARAMS.mask.
  -ngs writes compact repeat data to stdout.

Notes:
  Because command mode is enabled, a first non-option argument is treated as an
  executable inside the container. Since TRF's normal first argument is a FASTA
  filename, use taf-trf trf input.fa ... for normal analysis. Direct calls such
  as taf-trf input.fa ... or taf-trf -- input.fa ... may be interpreted as
  command mode and try to execute input.fa.
  TRF does not provide a conventional standalone --help command. Running it
  without enough positional arguments prints upstream usage and exits non-zero.
  The official packaged release is v4.09.1, while the upstream runtime banner
  reports Tandem Repeats Finder, Version 4.09 because v4.09.1 is a licensed
  open-source release otherwise identical to v4.09.
  In ordinary file-output modes, upstream TRF can return a non-zero status even
  after writing valid output files. For scripts, check expected output files;
  use -ngs when a stdout-oriented success path is preferred.

Container:
  image: ghcr.io/taffish/trf:4.09.1-r1
  platforms: linux/amd64, linux/arm64

Upstream:
  source:  https://github.com/Benson-Genomics-Lab/TRF
  homepage: https://tandem.bu.edu/trf/trf.html
  release: v4.09.1
  runtime banner: Version 4.09
  license: AGPL-3.0-or-later
  citation: Benson 1999, doi:10.1093/nar/27.2.573
