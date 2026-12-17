# Data Science II with Python — STAT 303-2, Section 20

Free coursebook by Lizhen Shi for Northwestern University's Department of Statistics and Data Science. It covers linear regression, logistic regression, cross-validation, regularization, and feature selection in Python.

**Read the book:** https://lizhen0909.github.io/stat303-2-sec20-coursebook/

## Repository contents

- `_quarto.yml`, `index.qmd`, and the chapter and appendix notebooks: editable book sources.
- `Datasets/`: only the data and figures the active chapters use.
- `Assignment_1.ipynb` … `Assignment_5.ipynb`: blank assignment sheets from Winter 2026. They are commented out in `_quarto.yml` and published one at a time as the course proceeds.
- `docs/`: the published HTML book. GitHub Pages serves this directory from `main`.
- `NU_Stat_logo.png`, `LICENSE.txt`, and `CONTRIBUTORS.md`: branding, license, and attribution.

Assignment and project datasets are distributed through the link in the Datasets appendix, not stored here.

## No solutions in this repository

This repository is public. Answer keys, solution notebooks, and project solutions stay in private storage. `.gitignore` blocks file names containing "solution" or "answer key" as a safety net, but check `git status` before every commit.

## Update the book

1. Install [Quarto](https://quarto.org/docs/get-started/).
2. Edit the relevant notebook or `index.qmd`. If changing code results, run the relevant cells in Jupyter and save their outputs.
3. From the repository root, run:

   ```sh
   quarto render --to html
   ```

4. Review `docs/index.html` and the changed pages. Commit and push the source changes together with the updated `docs/` files. GitHub Pages republishes automatically.

Rendering preserves saved notebook outputs (`execute.enabled: false`), so rebuilding the site does not require re-running any code.

## Known issues carried over from the original notes

- `potential_issue_3.ipynb` reads `Datasets/Housing.csv`, which was missing from the original repository. The chapter renders from its saved outputs, but its code cannot be re-run until the file is added.
- `Regularization.ipynb` saves three plots to `test.png`, `test1.png`, and `test2.png` when its code is re-run. `.gitignore` keeps them out of the repository.

## Provenance and license

Cleaned from [lizhen0909/STAT303-2-class-notes](https://github.com/lizhen0909/STAT303-2-class-notes), commit `0e26181`. That repository and its website remain unchanged. Changes made during cleanup:

- Kept only the chapters and appendices listed in the book, plus the data and figures they use.
- Left out superseded copies, old section variants, scratch files, and every answer key and solution file.
- Removed the old `requirements.txt`, which belonged to an unrelated TensorFlow environment.
- Grouped the chapters into three parts and set the Preface to Winter 2027.
- Corrected the folder name `datasets/` to `Datasets/` in two chapters, and renamed `Embeded.png` to `embeded.png` to match its reference. Both mismatches only worked on case-insensitive file systems and broke on GitHub Pages.

The notes build on the foundational materials of Professor Arvind Krishna. The original Creative Commons Attribution-ShareAlike 4.0 license is retained in `LICENSE.txt`.
