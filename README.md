# Medical Instruments and Surgical Tools

*When and How They Are Used*

A LaTeX book for medical and health-care students and trainees learning to identify instruments, understand when they are selected, and recognize common handling and processing hazards. Chapters group instruments by function and compare related designs. The book includes study questions, quick-reference tables, a glossary, selected references, and an instrument index.

## What the book covers

| Area | Topics |
| --- | --- |
| Core surgical instruments | Cutting and dissection, grasping and holding, hemostasis, retraction, suction and irrigation, and wound closure |
| Diagnostic and bedside equipment | Examination instruments and equipment used for emergency care and monitoring |
| Specialty and minimally invasive instruments | Orthopedic, neurosurgical, cardiovascular, obstetric and gynecologic, urologic, ENT, and ophthalmic instruments, plus laparoscopic, endoscopic, and robotic tools |
| Instrument care and operating-room practice | Cleaning, sterilization, instrument counts, troubleshooting, and human factors |

## Build the PDF

Install [TeX Live](https://tug.org/texlive/) or [MacTeX](https://tug.org/mactex/) with `latexmk`, pdfLaTeX, and MakeIndex. From the repository root, run:

```sh
latexmk -pdf -outdir=build -interaction=nonstopmode -halt-on-error med_instrument.tex
```

Open `build/med_instrument.pdf` after the build finishes. The build generates the table of contents and instrument index automatically.

## Source files

| File | Purpose |
| --- | --- |
| [`med_instrument.tex`](med_instrument.tex) | Main document with foundational chapters, reference tables, glossary, bibliography, and index setup |
| [`expanded_surgical_chapters.tex`](expanded_surgical_chapters.tex) | Supplementary chapters on instrument identification and specialty surgical instruments, included by the main document |

## Educational use

Use this book alongside supervised skills training. In clinical settings, follow the device manufacturer's instructions for use and institutional policies.
