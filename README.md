# TDP Pumas Humanoids

Application papers for the RoboCup Humanoid Soccer League (HSL), Team Pumas, LIRA-UNAM.

## Layout

Each registration year has its own self-contained directory:

```
2026/   Team Description Paper (TDP) submitted for RoboCup 2026
2027/   Work in progress for RoboCup 2027 registration
```

Each directory contains:

- `main.tex` / `main.pdf`: the Team Description Paper (Springer LNCS format: `llncs.cls`, `splncs04.bst`)
- `uiobrev.cls`, `unam.png`, `LETRAS.png`: class and logos for the letter of commitment

Letters of commitment (`letter.tex`, `letter.pdf`) are signed documents and are git-ignored.

## Building

```
cd 2027
pdflatex main.tex
```

## Starting a new year

Copy the previous year's directory and edit from there:

```
cp -r 2027 2028
rm 2028/main.pdf
```
