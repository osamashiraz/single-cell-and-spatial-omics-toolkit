# Single-cell and Spatial Omics Toolkit

Open tools for single-cell and spatial omics: finding gene programs on the GPU, putting H&E and IF images onto the cells of a
Xenium run, and cutting regions out of whole slides for figures. Each tool lives in its own repository, is MIT licensed and is
tested on public data.

**Web page:** https://osamashiraz.github.io/single-cell-and-spatial-omics-toolkit/

| Tool | What it does | Install |
|:--|:--|:--|
| **[cnmfgpu](https://github.com/osamashiraz/cnmfgpu)** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24639129.svg)](https://doi.org/10.5281/zenodo.24639129) | Consensus NMF (cNMF) with the NMF restarts run as one batch on the GPU (CUDA, Apple silicon or CPU); outputs match original cNMF. Adds checks for programs shared across samples or private to one. | `pip install git+https://github.com/osamashiraz/cnmfgpu.git` |
| **[histology_align](https://github.com/osamashiraz/histology_align)** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24663559.svg)](https://doi.org/10.5281/zenodo.24663559) | Aligns H&E and IF images (same or neighbouring section) to the DAPI image of a 10x Xenium run, with a QC grade per fit; transforms for Xenium Explorer and QuPath. | `pip install git+https://github.com/osamashiraz/histology_align.git` |
| **[qupath-roi-exporter](https://github.com/osamashiraz/qupath-roi-exporter)** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24663570.svg)](https://doi.org/10.5281/zenodo.24663570) | Command-line QuPath tool that exports annotated ROIs from whole-slide OME-TIFFs (H&E, other stains or IF; tested on H&E) at chosen magnifications, with outlines, scale bars and a manifest of pixel size and field of view, for figures. | `git clone` + QuPath (tested 0.7.0) |

## Where they fit

```
Xenium run + H&E / IF slides ──► histology_align ──► qupath-roi-exporter ──► figure panels
                                 (stains into the     (regions at chosen
                                  DAPI pixel grid)     magnifications)

cells × genes counts ──────────► cnmfgpu ──► gene programs, shared vs private across samples
```

## Principles

- **Public data, rerunnable.** Every number and figure in the repositories comes from public datasets.
- **Checked against a reference.** cnmfgpu against original cNMF; histology_align against the alignments 10x published. qupath-roi-exporter records every crop's pixel size, field of view and settings in a manifest.
- **Runs on a laptop.** Apple silicon, CPU or one GPU; CLI and Python entry points for batch runs.

## Citing

Please cite the tool you use; each repository has a `CITATION.cff` (GitHub's "Cite this repository" button) and a Zenodo DOI.

---

Osama Shiraz Shah · [portfolio](https://osamashiraz.github.io/) · MIT licence
