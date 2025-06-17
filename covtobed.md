
## What does covtobed do

*covtobed* reads a sorted BAM file (index is not required, and indeed the BAM can be streamed) and outputs the coverage intended as *sequence coverage*. The goal is to detect covered and uncovered regions, and thus the CIGAR is not parsed: deletions from the sequences implies that the deleted bases are not covered in the specific sample, but are covered by the specific sequencing. The importance of the deletion is the goal of variant callers, while for the purpose of detecting uncaptured regions, it's better to consider deletions as covered.

For example: if a target enrichment kit aims at capturing a gene, we are interested in understanding if the capture step is effective and we want to detect uncovered regions, not biological deletions.

### Implementation

The code is object-oriented, including an _Input_ class handling the reading, parsing and filtering of alignments and an _Output_ class handling coverage filtering and writing in different formats. 
The main algorithm is based on a priority queue from the standard library and is both fast and memory efficient. _covtobed_ relies on _libbamtools_  for BAM file parsing, and "cpp-optparse" for command-line option parsing.

*covtobed* does **not** parse the CIGAR to evaluate, and thus deletions are not counted as lack of coverage.

When parsing overlappig **paired-ends** the coverage is counted twice in the overlap using the default settings, but - as expected - will be only counted once in [physical coverage](Check-physical-coverage) mode. This is because the standard mode will count how many times a base has been read.

#### Details on coverage calculation

Each _mapped_ read will increment the coverage on the covered region (_i. e._ deletions are counted as covered). The program supports a _mapping quality filter_ and as of version 1.4.0, **invalid alignments are discarded by default** (duplicates, failed QC, non-primary alignments). This behavior can be controlled with:

- `--keep-invalid-alignments`: Use legacy behavior (keep all alignments)
- `-d, --discard-invalid-alignments`: Explicitly discard invalid alignments (now default)

For custom filtering on other SAM flags, the filter should be placed upstream as a `samtools view -f FLAG | covtobed`. *mosdepth* performs similar filtering by default.

When calculating the `physical coverage` the whole region between the two pairs, including the two mapped reads, is counted once. If an overlap between the two reads exists, it's still counted once.

If a reference chromosome has no alignments at all, it will be printed as being uncovered. The reference chromosomes are printed in the same order as they appear in the SAM header (as it happens with _mosdepth_, while _bedtools_ will print the empty chromosome(s) at the end).

### Features

* Stream from and to pipes, like:
```
bwa mem genome.fa reads.fq | samtools view -bS | \
  covtobed --max-cov 1 | bedtools merge > low_coverage.bed
```
* Can split the coverage [per-strand](Check-coverage-strandness):
```
covtobed --output-strands  panel.bam > coverage.bed
covtobed --output-strands  tradis.bam  | \
  find_peaks.py --forward > upregulated_regions.bed
```
* Can calculate the [physical coverage](Check-physical-coverage), to evaluate contiguity of assemblies:
```
covtobed --physical-coverage contigs.bam > contigs_physcov.bed
```
