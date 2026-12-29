# Transcript inclusion and the depletion of AUG-forming variants in yeast leaders

Robin Gounder and Samuel Schmidt · Preprint · 24 December 2026

[Read the paper](article.pdf) · [Download the immutable release](https://github.com/Kohze/yeast-aug-inclusion/releases/tag/preprint-2026-12-29-disclosure)

This repository contains the paper, its XeLaTeX source and the figures. The paper includes the affiliations, references and AI assistance disclosure. External datasets and the complete analysis workflow are outside this manuscript package.

## Building the paper

Compile article.tex twice with XeLaTeX. The main font is Times New Roman. TeX Gyre Termes is the fallback where Times New Roman is unavailable. References are included in the source. Keep the figures directory alongside article.tex.

## Verifying this edition

Check the PDF and source archive against SHA256SUMS.txt in the release. To verify GitHub's signed release attestation, run the following command with GitHub CLI.

    gh release verify preprint-2026-12-29-disclosure --repo Kohze/yeast-aug-inclusion

## AI disclosure

OpenAI Codex was used extensively to develop research questions, write and run analysis code, reanalyse published data, develop and test statistical comparisons, check references, prepare figures, interpret results, draft and revise the manuscript, and prepare the LaTeX files.

## Supporting materials

The source ZIP contains the manuscript and figures. The site ledgers, transfer tables and analysis scripts are outside this release.
