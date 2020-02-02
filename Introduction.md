In bioinformatics, a common task is to align several (usually short) DNA sequences against a reference sequence (*e. g.* a complete genome of the organism).

![IGV Screenshot](https://miro.medium.com/max/2734/1*hao7JMLQloqbmhA-e5y1AQ.png)
<sub>The screenshot of  shows the alignment of several short DNA sequences (*reads*) against a reference genome. The program graphically displays the *coverage track*</sub>

[IGV](https://software.broadinstitute.org/software/igv/) itself displays a coverage track, but for computational reasons only if the zoom is below 50 [kbp](https://en.wikipedia.org/wiki/Base_pair). On the other hand, it is possible to visualize a [BED track](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) spanning the whole chromosome.

**covtobed** reads an alignment file in BAM format and prints a BED track with the nucleotide coverage and can be used to select the regions with a coverage of interest (*e. g.* uncovered regions with 0X coverage, low coverage regions <5X, etc.).

For a more detailed introduction to coverage analysis see: [Coverage Analysis from the Command Line](https://medium.com/ngs-sh/coverage-analysis-from-the-command-line-542ef3545e2c).
