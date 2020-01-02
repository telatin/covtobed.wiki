# Split coverage by read strand

When the target enrichment is performed with highly-multiplexed PCRs (e.g. [MIPs](https://en.wikipedia.org/wiki/Molecular_Inversion_Probe)) one could be interested in checking if a region is only covered by *forward* or *reverse* reads. To allow this check, `covtobed --output-strands` will print two separate coverage columns:

```
covtobed  --output-strands test/mp.bam 
```
The output will print the coverage from *forward reads* in the 4th column, and coverage from *reverse reads* in the 5th column. The following example shows a strand bias at the beginning and the end of a chromosome:
```
NC_001416.1	0	2	0	0
NC_001416.1	2	13	0	1
NC_001416.1	13	14	0	2
NC_001416.1	14	18	0	3
NC_001416.1	18	21	0	4
NC_001416.1	21	31	0	5
[...]
NC_001416.1	2767	2772	5	0
NC_001416.1	2772	2774	4	0
NC_001416.1	2774	2778	3	0
NC_001416.1	2778	2796	1	0

```