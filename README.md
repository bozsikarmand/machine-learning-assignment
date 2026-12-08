**English** · [Magyar](README.hu.md)

# Machine learning assignment

A classifier comparison report for the *Gépi tanulás* (Machine Learning) course of the Computer Science MSc (*Programtervező informatikus MSc*, part-time) programme, second semester of 2020/21. The report was finished in April 2021. The university is not named in the repository.

## What the assignment was

Run a fixed set of classifiers in MATLAB on three data sets from the UCI Machine Learning Repository and on two self-made data sets, and document each run with screenshots that show the error rate.

## Data sets

| # | Data set | Rows | Features | Classes | Preparation |
| :-- | :-- | --: | --: | --: | :-- |
| UCI 1 | Breast Cancer Wisconsin (Diagnostic) | 569 | 32 | 2 | Class labels M/B replaced with 1/2 (`wdbcmod.data`), loaded with `load` |
| UCI 2 | Breast Cancer Coimbra | 116 | 10 | 2 | `dataR2.csv` imported as a numeric matrix |
| UCI 3 | Abalone | 4177 | 8 | 3 | Class labels M/F/I replaced with 1–3 (`abalone-mod.data`), loaded with `load` |
| Own 1 | Spiral-like, more complex | | | | `sajat-1.mat` |
| Own 2 | Simpler | | | | `sajat-2.mat` |

The figures in the table are those given in the report.

## Classifiers

- UCI data sets: ML, ML_diag, Nearest_neighbor, Parzen, PNN and C4_5.
- Own data sets, each with a "before" and "after" screenshot (*előtte* / *utána*): ML, ML_diag, EM, EM_diag, ML_II, Nearest_neighbor, Parzen, PNN, C4_5, SVM and Backpropagation_CGD.

The error rates appear only in the screenshots; they are not repeated here.

## Layout

```
Adatok/UCI/<1-3>/db/      UCI data files (original and modified)
Adatok/UCI/<1-3>/         screenshots of the runs
Adatok/Sajat/<1-2>/db/    own data sets (.mat)
Adatok/Sajat/<1-2>/       before/after screenshots
Gepi_Tanulas_levelezo_jegyzokonyv_SZE.docx / .pdf the report (Hungarian, 38 pages)
```

## How to use

Read the PDF report. To repeat a run, load a data file into MATLAB (`load` for the `.data` and `.mat` files, the Import tool for the CSV) and run it with the classifier tools used in the course. These tools are not included in the repository.

## Status

Archived coursework. Kept for reference and not maintained.

## Licence

No licence file is included. All rights reserved for the report and the own data sets. The UCI data sets come from the UCI Machine Learning Repository and remain under its terms.

## Author

Armand Viktor Bozsik
