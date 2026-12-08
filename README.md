<p align="center">
  <a href="https://github.com/eizorerad/guides/releases/latest">
    <img src="https://img.shields.io/github/v/release/eizorerad/guides?style=for-the-badge&amp;label=release&amp;labelColor=303533&amp;color=438f83" alt="Latest release">
  </a>
  <a href="https://github.com/eizorerad/guides/actions/workflows/reproduce.yml?query=branch%3Amain">
    <img src="https://img.shields.io/github/actions/workflow/status/eizorerad/guides/reproduce.yml?branch=main&amp;style=for-the-badge&amp;label=Reproduce&amp;labelColor=303533" alt="Reproduce workflow status on main">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/code-MIT-c2783e?style=for-the-badge&amp;labelColor=303533" alt="Code license: MIT">
  </a>
  <a href="pixi.toml">
    <img src="https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Apple%20Silicon-626c68?style=for-the-badge&amp;labelColor=303533" alt="Supported platforms: Linux x86-64 and Apple Silicon">
  </a>
</p>

<p align="center">
  <img src="docs/assets/guides-banner.png" width="100%" alt="guides — Explore the context of CRISPRi guides. GRCh38 · K562. Decorative illustration of a genomic locus map.">
</p>

A terminal tool that maps published or custom CRISPRi guides to a gene and
compares their regulatory context in a Quarto report.

**Scope:** human GRCh38, K562, SpCas9/NGG. Guides come from Dolcetto Set A or
your own sequences. The report shows transcription start site (TSS) windows,
DNase, H3K4me3, H3K27ac and CTCF peaks, and ENCODE candidate promoter/enhancer
annotations.

**Question:** how does regulatory context differ between guides targeting the
same gene? This is descriptive annotation: it does not predict guide efficacy,
genome-wide specificity or enhancer-to-gene links. See [methods](docs/methods.md).

## Install and reproduce

Requires **Linux x86-64** or **macOS 26+ on Apple Silicon**, **4 GB RAM**,
**4 GB free disk** and [Pixi](https://pixi.sh/latest/installation/). With the environment installed,
`pixi run reproduce` downloads **6.73 MB** for COTL1 on its first run (8 MB limit).
The same command then works offline from `data/raw/`.

```bash
git clone https://github.com/eizorerad/guides.git
cd guides
pixi install --locked
pixi run reproduce
```

Open **`reports/COTL1-dolcetto.html`** in a browser. Quarto recomputes the
analysis, tables and figures during rendering.

## Usage

Run from the repository directory:

```bash
pixi run guides                      # interactive menu
pixi run guides help                 # also --help or -h
pixi run guides --gene COTL1          # Dolcetto Set A guides
pixi run guides --gene COTL1 --guides GGTACGCGCCGAGGGCGCAC CGGCGGTGGCGACGGCTACG
pixi run guides --gene COTL1 --guides-file spacers.txt
pixi run guides --gene COTL1 --json > report.json
```

Use an exact GENCODE v32 gene symbol or an unversioned Ensembl gene ID.
Custom spacers require a gene and **20 A/C/G/T bases, 5′–3′, without PAM**;
put one spacer per line in a file. Dolcetto Set A normally supplies three
guides per gene.

Commands with `--gene` run without prompts. Add `--json` for one JSON object
on stdout with absolute `report` and `results` paths; progress goes to stderr
and errors return a nonzero exit code. Check `guides.csv` for not-found or
ambiguous guides, which can appear in a successfully generated report.

Optional: run `bash scripts/install_command.sh` to install the `guides`
launcher in `~/.local/bin` (or `XDG_BIN_HOME`). With that directory on `PATH`,
use `guides` instead of `pixi run guides` from any directory. Keep the repository
at its installed location.

## Outputs

Reports are saved as `reports/GENE-mode.html`, where mode is `dolcetto` or
`custom`. Supporting files are in `results/GENE-mode/`:

| Files | Contents |
| --- | --- |
| `locus.png`, `locus.svg` | Locus map |
| `guides.csv`, `placements.csv`, `ccres.csv` | Guide status, local matches and regulatory annotations |
| `request.json`, `provenance.json` | Inputs, settings, source URLs and file hashes |
| `software.json`, `render.log` | Software versions and Quarto log |

The COTL1 demo should place all three Dolcetto guides uniquely in the local
search window. See [validation](docs/validation.md) for reference results.
Run one report at a time; rerunning the same gene and mode replaces its outputs.

## Data availability and licenses

All reference inputs are public: Dolcetto/Addgene, GENCODE v32, UCSC GRCh38 and
ENCODE K562 peaks/cCREs. No cluster account or private data are needed.
The library and four peak files have fixed MD5 checksums. Only the requested
locus is read for gene annotations, DNA and cCREs. The cache records each
query and SHA-256. See [sources and versions](metadata/sources.json).

Code: [MIT](LICENSE). Documentation and artwork:
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Third-party data retain their providers' terms, including Addgene's commercial-use
restrictions. Full citations and terms: [licenses and attribution](docs/licenses.md).

## Repository and capstone

| Location | Contents |
| --- | --- |
| `src/guides/` | CLI, downloads, analysis and plotting |
| `config/settings.toml` | Demo gene and analysis windows |
| `metadata/` | Source records and checksums |
| `reports/report.qmd` | Executable report |
| `pixi.toml`, `pixi.lock` | Tasks and locked environment |
| `tests/`, `scripts/`, `.github/workflows/` | Tests, launcher installer and reproduction CI |
| `docs/` | Methods, licenses, validation and capstone evidence |

See the [capstone checklist](docs/capstone.md) for rubric evidence and the
remaining independent partner reproduction. See
[pull requests](https://github.com/eizorerad/guides/pulls?q=is%3Apr) and
[releases](https://github.com/eizorerad/guides/releases) for the change history.

## Citation and contact

Klarov Leonid, A. Niranjani (2026). *guides: reproducible CRISPRi guide context in K562*,
version 0.2.2. [CITATION.cff](CITATION.cff).
No associated paper; dataset citations are included in each report.

Contact: Leonid Klarov <leonid.klarov@gmail.com>.
See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
