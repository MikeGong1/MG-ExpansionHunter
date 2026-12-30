# MGExpansionHunter

Streaming repeat genotyping from BAM and CRAM, based on NuExpansionHunter 1.1.0. Reuses read records and decodes fewer CRAM fields.

The comparison below separates the additional gain over NuExpansionHunter from the gain over Illumina ExpansionHunter. Neither comparison measures whole genomes.

This repository builds on [BioCode-Commons/NuExpansionHunter](https://github.com/BioCode-Commons/NuExpansionHunter). See the [baseline documentation](https://github.com/MikeGong1/MGExpansionHunter/blob/19a02eecb425f1aabd03163bbf28361e1fe6a9fc/README.md) and the [MG source revision](https://github.com/MikeGong1/MGExpansionHunter/tree/caa9f87464d47b0881f2b6478057e7301140f74c) for the two code snapshots.

## What changed

- [ehunter/sample/StreamingPairSource.cpp](ehunter/sample/StreamingPairSource.cpp) — Consumes a streaming record directly while looking for primary pairs. The record view expires at the next read, so only the data needed for a pending mate survive.
- [ehunter/sample/HtsFileStreamer.cpp](ehunter/sample/HtsFileStreamer.cpp) — Asks the CRAM reader for the fields needed for pairing, sequence and quality processing. Primary-alignment filtering still precedes the stop at unplaced reads.

## Performance and memory

Four 5 Mb CRAM windows, each with 257 catalog entries and retrieved mates. On Xeon Platinum 8358, each of three builds ran twice per window in reverse order, using one thread and no BAMlet output. Times sum the four per-window medians. RSS is the largest per-window median. The candidate includes a tuned HTSlib 1.25 build. The older Illumina comparison includes work already present in NuExpansionHunter.

These measurements come from development builds. Unless specified otherwise, elapsed time and peak RSS are medians across runs. A fresh build can differ with the compiler, linked libraries and input. Times are wall-clock seconds. Speedup is baseline time divided by MG time. Peak RSS is in MiB. Negative RSS changes indicate savings.

| Workload | Baseline (s) | MG (s) | Speedup | Baseline RSS | MG RSS | RSS change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| NuExpansionHunter 1.1.0 | 53.0807 | 22.1839 | 2.39× | 633.07 | 633.06 | -0.002% |
| Illumina ExpansionHunter 5.0.0 | 116.044 | 22.1839 | 5.23× | 573.20 | 633.06 | +10.4% |

## Result agreement and limits

All 24 runs matched the reference VCF and JSON byte for byte, including headers, row order and repeat counts. These checks exclude BAMlets and seeking mode. Memory stayed level against NuExpansionHunter and increased against Illumina. The upstream whole-genome results in BENCHMARK.md describe NuExpansionHunter only.

## Quick start

Run these commands in an environment with the [upstream prerequisites](https://github.com/MikeGong1/MGExpansionHunter/blob/19a02eecb425f1aabd03163bbf28361e1fe6a9fc/README.md). Replace example paths with your own.

```bash
git clone --branch mg-optimized https://github.com/MikeGong1/MGExpansionHunter.git
cd MGExpansionHunter
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
build/install/bin/ExpansionHunter --reads input.cram --reference reference.fa --variant-catalog catalog.json --output-prefix calls --analysis-mode streaming --threads 1 --disable-bamlet-output
```

[Build and usage notes](MG.md) · [Source changes](https://github.com/MikeGong1/MGExpansionHunter/compare/19a02eecb425f1aabd03163bbf28361e1fe6a9fc...caa9f87464d47b0881f2b6478057e7301140f74c)

## License

See the [upstream license](LICENSE.txt). MITNC applies only to separately licensable original MG contributions, including the new documentation and benchmark commentary. Upstream materials, third-party components, and rights already granted remain governed by their existing terms. Retain the Apache 2.0 [notice](NOTICE.txt) and [third-party attributions](COPYRIGHT.txt). See [MIT + NO CLAUDE (MITNC-1.0)](LICENSE-MG.txt) for the exclusion and its scope.

## Citation

Please cite the original method and identify the software revision used in your analysis. For this MG source snapshot, cite [MikeGong1, MGExpansionHunter (2026), caa9f87464d4](https://github.com/MikeGong1/MGExpansionHunter/tree/caa9f87464d47b0881f2b6478057e7301140f74c). [CITATION.cff](CITATION.cff) contains the software citation.

- [Dolzhenko et al. Detection of long repeat expansions from PCR-free whole-genome sequence data. Genome Research, 2017](https://doi.org/10.1101/gr.225672.117)
- [Dolzhenko et al. ExpansionHunter, a sequence-graph based tool to analyze variation in short tandem repeat regions. Bioinformatics, 2019](https://doi.org/10.1093/bioinformatics/btz431)
