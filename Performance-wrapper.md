Using a Python wrapper and a 11Mb test BAM file:

```
| Command | Mean [ms] | Min [ms] | Max [ms] | Relative |
|:---|---:|---:|---:|---:|
| `covtobed example_data/panel_01.bam` | 551.4 ± 15.8 | 538.6 | 583.7 | 1.00 |
| `./covtobed.py example_data/panel_01.bam` | 602.3 ± 10.7 | 589.6 | 614.5 | 1.09 ± 0.04 |
| `cat example_data/panel_01.bam \| covtobed` | 569.9 ± 10.1 | 555.2 | 584.5 | 1.03 ± 0.03 |
| `cat example_data/panel_01.bam \| ./covtobed.py` | 646.8 ± 9.8 | 632.4 | 661.5 | 1.17 ± 0.04 |
```