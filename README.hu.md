[English](README.md) · **Magyar**

# Gépi tanulás beadandó

Osztályozók összehasonlításáról szóló jegyzőkönyv a Programtervező informatikus MSc (levelező) szak *Gépi tanulás* kurzusára, a 2020/21. tanév II. félévében. A jegyzőkönyv 2021 áprilisában készült el. Az egyetem neve nem szerepel a tárolóban.

## A feladat

Adott osztályozók futtatása MATLAB-ban három, a UCI Machine Learning Repositoryból választott adatbázison és két saját készítésű adatbázison, majd minden futás dokumentálása a hibaszázalékot mutató képernyőképekkel.

## Adatbázisok

| # | Adatbázis | Sorok | Jellemzők | Osztályok | Előkészítés |
| :-- | :-- | --: | --: | --: | :-- |
| UCI 1 | Breast Cancer Wisconsin (Diagnostic) | 569 | 32 | 2 | Az M/B címkék cseréje 1/2-re (`wdbcmod.data`), betöltés `load` paranccsal |
| UCI 2 | Breast Cancer Coimbra | 116 | 10 | 2 | A `dataR2.csv` importálása numerikus mátrixként |
| UCI 3 | Abalone | 4177 | 8 | 3 | Az M/F/I címkék cseréje 1–3-ra (`abalone-mod.data`), betöltés `load` paranccsal |
| Saját 1 | Spirálszerű, bonyolultabb | | | | `sajat-1.mat` |
| Saját 2 | Egyszerűbb | | | | `sajat-2.mat` |

A táblázat adatai a jegyzőkönyvből származnak.

## Osztályozók

- UCI-adatbázisokon: ML, ML_diag, Nearest_neighbor, Parzen, PNN és C4_5.
- Saját adatbázisokon, mindegyikhez „előtte” és „utána” képernyőképpel: ML, ML_diag, EM, EM_diag, ML_II, Nearest_neighbor, Parzen, PNN, C4_5, SVM és Backpropagation_CGD.

A hibaszázalékok csak a képernyőképeken szerepelnek, itt nincsenek megismételve.

## Könyvtárszerkezet

```
Adatok/UCI/<1-3>/db/      UCI-adatfájlok (eredeti és módosított)
Adatok/UCI/<1-3>/         a futások képernyőképei
Adatok/Sajat/<1-2>/db/    saját adatbázisok (.mat)
Adatok/Sajat/<1-2>/       előtte/utána képernyőképek
Gepi_Tanulas_levelezo_jegyzokonyv_*.docx / .pdf   a jegyzőkönyv (magyar, 38 oldal)
```

## Használat

Olvassa el a PDF-jegyzőkönyvet. Egy futás megismétléséhez töltse be az adatfájlt MATLAB-ba (a `.data` és `.mat` fájlokat `load` paranccsal, a CSV-t az Import eszközzel), és futtassa a kurzuson használt osztályozó eszközökkel. Ezek az eszközök nincsenek a tárolóban.

## Állapot

Archivált beadandó. Referenciának megőrizve, nem karbantartott.

## Licenc

Licencfájl nincs mellékelve. A jegyzőkönyvre és a saját adatbázisokra minden jog fenntartva. A UCI-adatbázisok a UCI Machine Learning Repositoryból származnak, és annak feltételei vonatkoznak rájuk.

## Szerző

Bozsik Armand Viktor
