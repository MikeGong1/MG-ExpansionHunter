# MG-ExpansionHunter

Four CRAM windows in single-thread streaming mode, without BAMlet output.

| Baseline | Speedup | Peak RSS vs. baseline |
| --- | ---: | ---: |
| NuExpansionHunter 1.1.0 | 2.39× | ~0% change |
| Illumina ExpansionHunter 5.0.0 | 5.23× | 10.4% higher |

VCF and JSON matched byte for byte. Peak RSS was essentially unchanged versus NuExpansionHunter (633.07 to 633.06 MiB).

## Quick start

Download the Linux x86-64 archive and its SHA-256 file from [v1.0.0](https://github.com/MikeGong1/MG-ExpansionHunter/releases/tag/v1.0.0). Run these commands in the download directory, replacing the example inputs with your own.

```bash
sha256sum -c MG-ExpansionHunter-v1.0.0-linux-x86_64.tar.gz.sha256
tar -xzf MG-ExpansionHunter-v1.0.0-linux-x86_64.tar.gz
export PATH="$PWD/MG-ExpansionHunter-v1.0.0-linux-x86_64/bin:$PATH"
ExpansionHunter --reads input.bam --reference ref.fa --variant-catalog catalog.json --output-prefix calls --analysis-mode streaming --threads 1
```

Use indexed reads and an indexed FASTA. The portable build requires x86-64-v2 or newer. [Upstream documentation](https://github.com/BioCode-Commons/NuExpansionHunter).

## Citation and license

Cite [MikeGong1, MG-ExpansionHunter v1.0.0](https://github.com/MikeGong1/MG-ExpansionHunter/releases/tag/v1.0.0) and the original research listed in [CITATION.cff](CITATION.cff).

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE-MG.txt) covers separately licensable original MG contributions. Upstream and third-party licenses remain in effect.
