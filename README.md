# cancer-classification-ml
Supervised binary classification of clinical cancer data comparing KNN, Decision Tree, and SVM using 5-Fold Stratified CV, GridSearchCV (F1-score), and Top-8 feature selection.
# Cancer Classification — ML Comparison (`ProgettoML.ipynb`)

Notebook Google Colab per la classificazione binaria supervisionata del target `CANCER` su dataset clinico, con confronto tra **KNN**, **Decision Tree** e **SVM** su tutte le **28 feature** e su un esperimento di selezione delle **Top 8 feature** più correlate.

## Dataset e struttura
- **Training set:** `Trainset_dataset3.csv` (65 campioni, target `CANCER` sbilanciato verso la classe `1` ~65% vs classe `0` ~35%)
- **Test set:** `Testset_feature_dataset3.csv` e `Testset_dataset3.csv` (44 campioni allineati per ID)
- **Nota sui file dati:** verifica i vincoli della traccia/corso prima di pubblicare i CSV in un repository pubblico; in alternativa caricali manualmente su Colab o tramite Drive.

## Metodologia
- **Pipeline:** `SimpleImputer(strategy='median')` + `StandardScaler` (per mantenere compatibilità con modelli basati su distanze/margini) + classificatore.
- **Validazione e tuning:** 5-Fold Stratified Cross-Validation con `GridSearchCV` ottimizzato su `F1-score`.
- **Esperimenti principali:**
  1. Pipeline completa su **28 feature**.
  2. Esperimento di riduzione dimensionale sulle **Top 8 feature** più correlate con `CANCER`, con ri-esecuzione di `GridSearchCV`, matrici di confusione e ispezione del Decision Tree (`plot_tree`, `export_text`, `feature_importances_`).

## Metriche valutate
- Accuracy
- Precision (classe `1`)
- Recall (classe `1`)
- F1-score (classe `1`) e F1-score (macro)
- Matrici di confusione

## Come eseguirlo
1. Apri `ProgettoML.ipynb` in Google Colab (oppure tramite il badge/link generato dal commit).
2. Carica i file CSV richiesti nell'ambiente di esecuzione.
3. Esegui le celle in ordine dall'inizio alla fine.

## Note e limiti
- Con un training set contenuto (65 pazienti), la riduzione alle Top 8 feature aiuta a limitare il rumore rispetto alle 28 variabili.
- Per un rigore metodologico ancora maggiore in studi futuri, l'eventuale feature selection andrebbe inserita all'interno dei fold di cross-validation.
