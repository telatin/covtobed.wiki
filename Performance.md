*covtobed* is a simple yet fast tool, several times faster than *bedtools*, and with comparable speed of *mosdepth*. In particular *covtobed* is faster when analysing small genomes, or large genomes having a very limited target (*e. g.* gene panels), while *mosdepth* is faster when analysing large genomes having larger targets (*e. g.* whole exome sequencing) or no target (*e. g.* whole genome sequencing).

We tested the speed using hyperfine:
 - [Benchmark results](https://github.com/telatin/covtobed/tree/master/benchmark#readme)