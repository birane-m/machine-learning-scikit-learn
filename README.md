# Machine learning avec scikit-learn

Travaux pratiques complets d'introduction au machine learning en Python : de l'ACP aux SVM, en passant par la validation croisée, la régularisation et les méthodes d'ensemble, plus un **projet de régression** sur données réelles.

Chaque TP a son dossier, avec un **notebook exécuté** (code, graphiques et réponses commentées) et un **README** qui résume l'objectif, la démarche, les résultats chiffrés et ce qu'il faut en retenir.

**Outils** : Python · NumPy · pandas · scikit-learn · matplotlib · seaborn · Jupyter

## Sommaire

| TP | Sujet | Données | Résultat clé |
|---|---|---|---|
| [01](tp01-acp/) | Analyse en composantes principales | Décathlon (41 athlètes) | PC1 = niveau global (r = −0,96 avec les points) |
| [02](tp02-pretraitement/) | Standardisation, encodage one-hot | Vins blancs, champignons | Standardiser fait passer la RMSE du k-NN de 0,81 à 0,70 |
| [03](tp03-validation-croisee/) | Validation croisée codée à la main, Naive Bayes, ROC | Articles en ligne | Mes plis donnent exactement les mêmes prédictions que scikit-learn |
| [04](tp04-regressions/) | Régression linéaire (analytique + descente de gradient), logistique | Vins, 3 000 gènes | Fuite de données mise en évidence (AUC 0,989 contre 0,984) |
| [05](tp05-regularisation/) | Régularisation L1 / L2, choix de C | 3 000 gènes, 183 tumeurs | L2 : AUC 0,86 ; L1 : 105 gènes sur 3 000 |
| [06](tp06-knn/) | k plus proches voisins, choix de k et de la distance | 3 000 gènes | Distance de corrélation : AUC 0,80 (euclidienne : 0,74) |
| [07](tp07-arbres-forets/) | Arbres, bagging, forêts aléatoires | Jeu jouet 2D, 3 000 gènes | Arbre 0,56 → forêt 0,79 ; forêt 30× plus rapide que le bagging |
| [08](tp08-svm/) | SVM linéaire et à noyau, rôle de C et γ | Iris | Versicolour / virginica : 0,73 (2 variables) → 0,96 (4 variables) |
| [09](tp09-projet-kaggle/) | **Projet** : prédire le nombre de partages d'un article | 5 000 articles | RMSLE 0,845 (constante : 0,938), soit une moyenne de 3 modèles |

## Notions couvertes
- **Préparation des données** : standardisation, encodage one-hot, transformation log, `Pipeline`.
- **Évaluation** : découpage train/test, K-fold codé à la main, validation croisée stratifiée, répétée et **imbriquée**, courbes ROC et AUC, RMSE, RMSLE, fuites de données.
- **Modèles** : ACP, Naive Bayes, régressions linéaire et logistique, Ridge et Lasso, k-NN, arbres, bagging, forêts aléatoires, gradient boosting, SVM et SVR.
- **Sélection de modèle** : `GridSearchCV`, compromis biais-variance, sur-apprentissage, combinaison de modèles.

## Organisation du dépôt
```
machine-learning-scikit-learn/
├── data/                      # jeux de données utilisés par les TP
├── tp01-acp/                  # un dossier par TP : notebook + README
├── ...
├── tp09-projet-kaggle/        # projet + submission.csv
├── requirements.txt
└── LICENSE
```

## Installation
```bash
git clone https://github.com/birane-m/machine-learning-scikit-learn.git
cd machine-learning-scikit-learn

# environnement virtuel commun à tous les TP
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

# rendre ce venv disponible comme noyau dans Jupyter / VS Code
python -m ipykernel install --user --name ml-labs --display-name "Python (ml-labs)"

jupyter notebook
```
Dans Jupyter, choisir le noyau **Python (ml-labs)**. Les notebooks lisent leurs données dans `../data/`, il faut donc les ouvrir depuis leur dossier `tpXX-…`.

Les notebooks ont été exécutés avec scikit-learn 1.9.1, pandas 3.0.5 et numpy 2.5.3 (versions détaillées dans `requirements.txt`). Avec scikit-learn ≥ 1.8, des `FutureWarning` peuvent s'afficher au sujet du paramètre `penalty` de `LogisticRegression`. Ils n'ont pas d'effet sur les résultats.

## Crédits
Les énoncés et le squelette des TP 1 à 8 proviennent du cours *Introduction to Machine Learning* du MSc HPC-AI (MINES ParisTech, 2019-2020) de Chloé-Agathe Azencott ([chagaz/hpc-ai-ml-2019](https://github.com/chagaz/hpc-ai-ml-2019), licence MIT, voir `LICENSE`). Les notebooks ont été mis à jour pour les versions actuelles des bibliothèques, puis complétés : code des exercices, réponses, analyses complémentaires et projet.
