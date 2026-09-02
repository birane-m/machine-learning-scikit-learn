# ml-labs — TP d'introduction au Machine Learning

Mes travaux pratiques de machine learning en Python (scikit-learn, pandas, matplotlib) :
réduction de dimension, préparation des données, validation croisée, modèles linéaires,
régularisation, k plus proches voisins, arbres et forêts, SVM — ainsi qu'un projet de
régression sur données réelles (prédiction du nombre de partages d'articles en ligne).

## Contenu

| Notebook | Sujet | Données |
|---|---|---|
| `01-PCA` | Analyse en composantes principales | Décathlon (athlètes olympiques) |
| `02-FeatureProcessing` | Standardisation, encodage one-hot, régression k-NN | Vins blancs, champignons |
| `03-ProjectIntro` | Validation croisée (implémentée à la main puis avec sklearn), Naive Bayes, courbes ROC | « How Many Shares? » |
| `04-Linear and logistic regressions` | Régressions linéaire et logistique, effet de la standardisation | Vins, expression de gènes (sein/ovaire) |
| `05-Regularization` | Régularisation L1 / L2, sélection de C par GridSearch | Expression de gènes (endomètre/utérus) |
| `06-NearestNeighbors` | k-NN : choix de k, métriques de distance | Expression de gènes |
| `07-TreesAndForests` | Arbres de décision, bagging, forêts aléatoires | Expression de gènes |
| `08-SVM` | SVM linéaire et à noyau, rôle de C et gamma | Iris |

## Installation

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Les notebooks d'origine visaient scikit-learn 0.19 / pandas 0.22 ; ils ont été mis à jour pour
les versions actuelles (remplacement de `%pylab`, `sklearn.cross_validation` et
`sklearn.grid_search` par `sklearn.model_selection`, appels seaborn en arguments nommés,
`solver='liblinear'` pour la pénalité L1, etc.).

## Crédits

Les énoncés et le squelette des notebooks proviennent du cours *Introduction to Machine Learning*
du MSc HPC-AI (MINES ParisTech, 2019-2020) de Chloé-Agathe Azencott —
[chagaz/hpc-ai-ml-2019](https://github.com/chagaz/hpc-ai-ml-2019), sous licence MIT (voir `LICENSE`).
Les réponses, le code des exercices et les analyses sont les miens.
