# MGExpansionHunter

Four CRAM windows in single-thread streaming mode, without BAMlet output.

| Baseline | Speedup | Peak RSS vs. baseline |
| --- | ---: | ---: |
| NuExpansionHunter 1.1.0 | 2.39× | ~0% change |
| Illumina ExpansionHunter 5.0.0 | 5.23× | 10.4% higher |

VCF and JSON matched byte for byte. Peak RSS was essentially unchanged versus NuExpansionHunter (633.07 to 633.06 MiB).
