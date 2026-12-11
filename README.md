# Electropermanent Magnets: A Review of Physics, Modeling, Devices, and Applications

Mohamed Waiel Shikfa, Carnegie Mellon University in Qatar.

Manuscript source and compiled PDF of a review of electropermanent magnets:
the underlying physics, how they are modeled and simulated, the devices built
so far, and where they are used.

## Contents

- `main.pdf`: the compiled manuscript (47 pages).
- `main.tex`, `preamble.tex`, `sections/`: LaTeX source.
- `figures/`: figure sources. Most are TikZ; a few are PDFs generated from `data/`.
- `data/`: the tables behind the survey plots.
- `refs.bib`, `refs_ctl.bib`: references.
- `IEEEtran.cls`, `IEEEtran.bst`, `IEEEabrv.bib`: the IEEE template files, under their original notices.
- `LICENSE`: all rights reserved.

Figure 1 (the gallery of existing devices) shows placeholders instead of photographs.
Those photographs belong to their original publishers and are not included.

## Building

```sh
latexmk -pdf main.tex
```

## License

All rights reserved. This repository is for reading only. See `LICENSE`.
