## Synopsis
```
Usage: covtobed [options] [BAM]...

Computes coverage from alignments

Options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
  --physical-coverage   compute physical coverage (needs paired alignments in input)
  -q MINQ, --min-mapq=MINQ
                        skip alignments whose mapping quality is less than MINQ
                        (default: 0)
  -m MINCOV, --min-cov=MINCOV
                        print BED feature only if the coverage is bigger than
                        (or equal to) MINCOV (default: 0)
  -x MAXCOV, --max-cov=MAXCOV
                        print BED feature only if the coverage is lower than
                        MAXCOV (default: 100000)
  -l MINLEN, --min-len=MINLEN
                        print BED feature only if its length is bigger (or equal
                        to) than MINLELN (default: 1)
  -v                    prints program version
  --output-strands      outputs coverage and stats separately for each strand
  --format=CHOICE       output format
```

## Producing a BED file of uncovered regions

A common task in target enrichments experiments is to understand what regions have not been covered. Using *covtobed* and *bedtools* we can produce some useful output.

* Extract uncovered regions from a single BAM file:
```
covtobed -m 0 -x 1 sample1.bam | bedtools merge > sample1.0X.bed
```

* If we have multiple experiments we can use a loop to produce a _0X.bed_ file for each sample:
```
for FILE in *.bam; do
  covtobed -m 0 -x 1 $FILE | bedtools merge > ${FILE/bam/0X.bed}
done
```

* We can then intersect the 0x coverage file with the intended target:
```
bedtools intersect -a target.bed -b sample.0x.bed > sample.0X_target.bed
```

* To obtain a report of the uncovered regions and understand how many samples share the same regions:
```
multiIntersectBed -i *.0X_target.bed > report_0X_target.bed
```
