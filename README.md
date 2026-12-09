# Seminario MEVPS — Frazioni Continue

Materiali e slide LaTeX per il seminario *Frazioni Continue ed Equazioni Diofantee* (C. D. Olds, Cap. 2).

## Contenuto del repository

- `seminario_frazioni_continue.tex` — versione completa delle slide (compilazione con **XeLaTeX**, font locali in `fonts/` e immagini in `estratti_olds/`).
- `seminario_frazioni_continue_light.tex` — versione leggera senza immagini (compilazione con **pdfLaTeX**).
- `estratti_olds/` — estratti originali dal testo di C. D. Olds inclusi nelle slide.
- `fonts/` — font OpenType (`FiraSans`, `FiraMath`, `Nunito`) caricati tramite `Path = fonts/`.
- `testi_slides_verificati.md` — testi verificati delle slide.
- `.github/workflows/compile-pdf.yml` — GitHub Action che compila automaticamente entrambi i PDF (XeLaTeX + pdfLaTeX) a ogni `push` e li carica come artifact della run.

## Compilazione locale

```bash
# Versione completa (XeLaTeX, almeno 2 passaggi per gli overlay TikZ)
latexmk -xelatex seminario_frazioni_continue.tex

# Versione light (pdfLaTeX)
latexmk -pdf seminario_frazioni_continue_light.tex
```
