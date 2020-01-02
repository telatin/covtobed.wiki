# Producing a BED file of uncovered regions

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