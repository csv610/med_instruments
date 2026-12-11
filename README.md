# Medical Instruments and Surgical Tools

This LaTeX book describes medical and surgical instruments, their uses, and how they are handled. Build from `med_instrument.tex`, which includes `expanded_surgical_chapters.tex`.

## Build the PDF

Install a TeX distribution with `latexmk`, pdfLaTeX, and MakeIndex. Run this command from the repository root.

```sh
latexmk -pdf -outdir=build -interaction=nonstopmode -halt-on-error med_instrument.tex
```

The PDF is generated at `build/med_instrument.pdf`.
