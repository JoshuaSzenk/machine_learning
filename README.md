 # Intro to Machine Learning (Kaggle)

Dieses Repository dokumentiert meine lokalen Jupyter-Notebooks und Übungen zum Kaggle-Kurs *Intro to Machine Learning*. Die Notebooks wurden lokal auf macOS ausgeführt (Code-Checking-Aufrufe von `learntools` sind entsprechend auskommentiert).

## Inhaltsverzeichnis & Fortschritt

| Notebook | Inhalt / Kapitel | Datensatz |
| :--- | :--- | :--- |
| `machine_learning_k2.ipynb` | **Kapitel 2 & 3:** Datenexploration (`describe`, Durchschnittswerte, Baujahr) und erstes `DecisionTreeRegressor`-Modell | Iowa Housing (`train.csv`) |
| `machine_learning_k3.ipynb` | **Kapitel 3 (Übung):** Modellaufbau mit `dropna`, Feature-Auswahl und Vorhersagen auf den ersten 5 Häusern | Melbourne (`melb_data.csv`) |
| `machine_learning_k4_k5_k6.ipynb` | **Kapitel 4–6:** Modellvalidierung mit `train_test_split` und MAE, Under-/Overfitting-Optimierung (`max_leaf_nodes`) sowie `RandomForestRegressor` | Iowa Housing (`train.csv`) |
| `machine_learning_k7.ipynb` | **Kapitel 7:** Finales Random-Forest-Modell mit erweiterten Features auf dem gesamten Trainingsdatensatz trainieren und `submission.csv` erzeugen | Iowa Housing (`train.csv`, `test.csv`) |

## Zentrale Ergebnisse (Iowa Housing)

* **Decision Tree (unoptimiert, Validierung):** MAE $\approx 29{,}653$
* **Decision Tree (optimiert, `max_leaf_nodes=100`):** MAE $\approx 27{,}282$
* **Random Forest (Standard-Features):** MAE $\approx 21{,}857$
* **Random Forest (erweiterte Features inkl. `OverallQual`, `GarageCars`, `Fireplaces`):** MAE $\approx 18{,}881$

## Setup & Ausführung

Das Projekt nutzt **uv** zur Paketverwaltung (Python-Version in `.python-version`, Abhängigkeiten in `pyproject.toml` und `uv.lock`).

1. Abhängigkeiten installieren:
   ```bash
   uv sync
