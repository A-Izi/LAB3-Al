# M115 – Lab 3 : KNN, SVM et MLP pour la détection d'intrusions réseau (UNSW-NB15)

**Module :** M115 – AI & Intelligent Systems · **Enseignante :** Prof. Sara EL-ATEIF
**Formation :** Master Intelligent Systems and Cyber Defense — ENSIASD Taroudant, Université Ibn Zohr (2026–2027)
**Étudiant :** Ali · **Notebook :** `M115_Lab3_Ali.ipynb`

Réplication ciblée, inspirée de l'article *CyberShield Analytics* (Chowdhury & Imtihan, 2026) : trois familles de modèles
(KNN, SVM linéaire et RBF, MLP) sont réglées, évaluées et comparées sur la tâche binaire **Attack (1) vs Normal (0)**
d'UNSW-NB15, avec un protocole sans fuite de données (*leakage-free*).

---

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `M115_Lab3_Ali.ipynb` | Notebook complet et exécuté (Tâches 1 à 6 + bonus de stacking) |
| `M115_Lab3_Ali_reflection.pdf` | Rapport de réflexion (Tâche 7), à rendre à la professeure |
| `M115_Lab3_Ali_reflection.html` | Source du rapport (ouvrir dans un navigateur, puis imprimer en PDF si besoin) |
| `M115_Lab3_Ali_Rapport.pdf` | Compte rendu complet en français (8 pages, captures du notebook, mise en page ENSIASD) |
| `M115_Lab3_Ali_Rapport.html` + `rapport_assets/` | Source du compte rendu (logo et figures extraites du notebook) |
| `M115_Lab3_AssignmentSheet.pdf` | Énoncé du lab |
| `M115_Lab3_Template.ipynb` | Template fourni par l'enseignante |
| `UNSW_NB15_training-set.csv` | Partition officielle d'entraînement (175 341 lignes), **à ne pas mettre dans le ZIP** |
| `UNSW_NB15_testing-set.csv` | Partition officielle de test (82 332 lignes), **à ne pas mettre dans le ZIP** |

## Installation et exécution

Prérequis : Python 3.10 ou plus (testé avec Python 3.12, scikit-learn 1.9, pandas 3.1).

```powershell
pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

1. Ouvrir le dossier `LAB 3` dans VS Code (extension *Jupyter* installée).
2. Ouvrir `M115_Lab3_Ali.ipynb`, choisir un kernel Python, puis **Restart** et **Run All**.
3. Les deux fichiers CSV doivent se trouver dans le même dossier que le notebook. Sinon, modifier `DATA_DIR` dans la
   cellule de configuration.

Durée d'exécution complète : **environ 45 à 60 minutes** sur un portable 8 cœurs. Les étapes les plus longues sont la
prédiction KNN (environ 5 min), la recherche de grille RBF SVM (environ 6 min) et les t-tests par fold (environ 11 min).

## Protocole (résumé)

* **Split :** les partitions officielles sont conservées (entraînement 175 341 / test 82 332), comme le demande la
  section 3 de l'énoncé. Les fichiers ne sont jamais fusionnés puis re-découpés. Le jeu de test n'est utilisé
  **qu'une seule fois**, pour l'évaluation finale.
* **Colonnes supprimées :** `id` (identifiant) et `attack_cat` (dérivée de la cible).
* **Pipeline sans fuite :** `NetworkFeatureEngineer` → `ColumnTransformer`, avec deux branches :
  * numériques : imputation médiane → `log1p` sélectif (colonnes choisies **dans chaque fold**) → `StandardScaler` ;
  * nominales : `OneHotEncoder(handle_unknown="ignore")` sur `proto`, `service` et `state`.

  Tout le pipeline est réajusté dans chaque fold de `GridSearchCV`, ce qui est vérifié dans le notebook.
* **Variables construites :** `log_dbytes`, `mean_diff`, `bytes_per_source_packet`, `bytes_per_destination_packet`, plus
  une variable personnelle, **`byte_asymmetry` = (sbytes − dbytes)/(sbytes + dbytes)**.
* **Réglage :** `StratifiedKFold` à 5 folds, `scoring="f1"`, `random_state=42` partout.
  * KNN et MLP : grilles exécutées sur un sous-échantillon stratifié de 30 000 lignes d'entraînement, puis réajustement
    sur toute la partition d'entraînement.
  * SVM linéaire : réglé sur toute la partition d'entraînement.
  * SVM RBF : réglé sur 20 000 lignes au maximum, comme l'impose l'énoncé.

## Résultats principaux (jeu de test officiel, 82 332 lignes)

| Modèle | Meilleurs hyperparamètres | F1 CV | Accuracy | Precision | Recall | **F1** | **ROC-AUC** | Log-Loss |
|---|---|---|---|---|---|---|---|---|
| KNN | manhattan, k = 25, distance | 0.9617 | 0.8709 | 0.8258 | 0.9702 | 0.8922 | 0.9715 | 0.468 |
| SVM linéaire | C = 10 | 0.9565 | 0.8312 | 0.7728 | 0.9822 | 0.8650 | 0.9652 | n/a |
| SVM RBF (20k) | C = 10, γ = scale | 0.9597 | 0.8438 | 0.7822 | 0.9929 | 0.8750 | 0.9713 | n/a (0.318 après calibration) |
| **MLP** | (128, 64), relu, α = 1e-4, lr = 1e-3 | 0.9594 | 0.8702 | 0.8183 | 0.9824 | **0.8928** | **0.9805** | **0.255** |
| Stacking (bonus) | LR sur KNN + SVM + MLP | – | 0.8734 | 0.8268 | 0.9742 | 0.8945 | 0.9792 | 0.309 |

**À retenir :**

* Le **MLP** est le meilleur modèle simple (F1 et AUC les plus élevés, probabilités les mieux calibrées, prédiction en
  0,4 s). Le KNN obtient presque le même F1, mais il lui faut environ 290 s pour prédire le jeu de test.
* Les scores de validation croisée (environ 0,96) sont nettement plus optimistes que ceux du test (0,87 à 0,89), pour
  deux raisons :
  * 38,6 % de lignes dupliquées dans la partition d'entraînement ;
  * un décalage de distribution entre les partitions officielles : 68 % d'attaques à l'entraînement contre 55 % au test.
* Tous les modèles se trompent surtout par **faux positifs** (trafic normal du test signalé comme attaque).
* Le stacking ne gagne que +0,002 de F1 pour un coût d'inférence environ 800 fois plus élevé. Il ne vaut pas le coût ici.

## Rendu

L'énoncé demande un ZIP nommé `NOM_CyberShieldLab.zip` contenant `NOM_lab.ipynb` et `NOM_reflection.pdf`, **sans les
fichiers CSV**. Par exemple, en remplaçant `NOM` par ton nom de famille :

```powershell
Copy-Item "M115_Lab3_Ali.ipynb" "NOM_lab.ipynb"; Copy-Item "M115_Lab3_Ali_reflection.pdf" "NOM_reflection.pdf"; Compress-Archive -Path "NOM_lab.ipynb","NOM_reflection.pdf" -DestinationPath "NOM_CyberShieldLab.zip" -Force
```

## Références

* Chowdhury, S., & Imtihan, A. A. (2026). *CyberShield Analytics: SHAP-guided stacking ensembles for organizational risk resilience.* Frontiers in AI, 9:1878587.
* Moustafa, N., & Slay, J. (2015). *UNSW-NB15: A comprehensive data set for network intrusion detection systems.* MilCIS.
* Pedregosa, F., et al. (2011). *Scikit-learn: Machine learning in Python.* JMLR, 12, 2825–2830.
* Nadeau, C., & Bengio, Y. (2003). *Inference for the generalization error.* Machine Learning, 52, 239–281.
