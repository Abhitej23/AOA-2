# LaTeX Compilation Instructions

## Prerequisites

Install LaTeX distribution:
- **Linux**: `sudo apt-get install texlive-full`
- **Mac**: Install MacTeX from https://www.tug.org/mactex/
- **Windows**: Install MiKTeX from https://miktex.org/

## Compiling the Document

### Option 1: Using Overleaf (Recommended)

1. Go to https://www.overleaf.com
2. Create a new project
3. Upload all files from this directory:
   - main.tex
   - plot_problem1.png
   - plot_problem2.png
4. Select "ACM" as the template type
5. Click "Recompile"

### Option 2: Local Compilation

```bash
cd latex
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

The final PDF will be `main.pdf`.

## Required LaTeX Packages

The document uses the ACM template (`acmart.cls`) with the following packages:
- algorithm, algorithmic
- graphicx
- amsmath, amssymb
- listings
- xcolor

Most LaTeX distributions include these packages by default.

## Troubleshooting

If you get errors about missing ACM template:
1. Use Overleaf which has acmart pre-installed
2. Or download acmart from: https://www.acm.org/publications/proceedings-template
3. Place acmart.cls in the same directory as main.tex
