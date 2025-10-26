# CAFA 5 Protein Function Prediction

Semester project for the course NI-MVI on the topic CAFA 5 Protein Function Prediction. The project assignment is based on the Kaggle competition [CAFA 5 Protein Function Prediction](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction).

## Project Assignment and Goal

The goal of this project is to predict the function of a set of proteins. The following table contains the training data provided:

| EntryID    | term      | aspect |
| :--------: | :-------: | :----: |
| A0A009IHW8 | GO:0008152 | BPO    |
| A0A009IHW8 | GO:0034655 | BPO    |
| A0A009IHW8 | GO:0072523 | BPO    |
| ...        | ...       | ...    |

- `EntryID`: Protein ID
- `term`: Protein function (the column we aim to predict)
- `aspect`: Category of the `term`; one of three: Molecular Function (MF), Biological Process (BP), Cellular Component (CC)

Additional information from Kaggle includes the amino acid sequences for each protein (`EntryID`) and a file describing each `term` in detail.

Since one protein can have multiple functions, this is a multi-label classification problem.

## Solution Approach

The project uses two models, an MLP and a 1D CNN, both utilizing pretrained protein embeddings. Kaggle provides various protein embeddings specific to this task, which are used as input data for the models to predict the `terms`.

## Repository Contents

Due to the large size of input data, the data is NOT included in this repository, making the notebook `cafa-5-protein-function-multiple-embedds.ipynb` non-executable here.

- `cafa-5-protein-function-multiple-embedds.ipynb`: Jupyter notebook containing the project solution with output cells. The number of epochs and trained models is reduced to accommodate presentation and memory constraints.
- `report.pdf`: Semester project report in English.


---------------CZE------------------

# CAFA 5 Protein Function Prediction
Semestrální práce do předmětu NI-MVI na téma CAFA 5 Protein Function Prediction. Zadání semestrální práce vyplývá ze soutěže na Kagglu s názvem [CAFA 5 Protein Function Prediction](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction).

## Zadání a cíl semestrální práce
Cílem semestrální práce je predikovat funkci sady proteinů. Máme zadanou následující tabulku obsahující trénovací data.

| EntryID | term | aspect |
| :---:   | :---: | :---: |
| A0A009IHW8 | GO:0008152 | BPO |
| A0A009IHW8 | GO:0034655 | BPO |
| A0A009IHW8 | GO:0072523 | BPO |
| ... | ... | ... |

- `EntryID`: Značí ID daného proteinu
- `term`: Značí funkci daného proteinu (sloupec který se snažíme predikovat)
- `aspect`: Znači kategorii do které daný `term` spadá. Kategorie jsou pouze 3 (Molecular Function (MF), Biological Process (BP) a Cellular Component (CC)).

Zároveň máme k dispozici ze zadání z Kagglu dalsí informace/data. Máme k dispozici z jaké sekvence aminokyselin se každý protein (`EntryID`) skladá. Nebo také soubor, který blíže popisuje každý `term`.

Jelikož jeden protein (`EntryID`) může mít více funkcí (`termů`) jedná se o multi-label klasifikační úlohu.

## Styl řešení
Práce je řešena pomocí dvou modelů a to MLP a 1D CNN s využitím předtrénovaného protein embeddingu. Na Kagglu je dostupných více různých protein embeddingů přesně pro naši úlohu. My vuyžijeme tyto embeddingy jakožto vstupní data do dašich modelů, abychom se pokusily predikovat dané `termy`.

## Obsah Repozitáře
Z důvodu velikosti vstupních dat nejsou data nahrána na tento repozitář a tudíž není ani `cafa-5-protein-function-multiple-embedds.ipynb` notebook spustitelný.
- `cafa-5-protein-function-multiple-embedds.ipynb`: Jupyter notebook s řešením semestrální práce. Notebook by měl být včetně outputů buněk. Počet epoch a počet natrénovanách modelů v rámci optimalizace hyperparametů je snížen pro účely prezentace notebooku. Jinak by nebylo možné spustit všechny buňky noteboku z důvodu náročnosti na pamět.
- `report.pdf`: Report semestrální práce.
