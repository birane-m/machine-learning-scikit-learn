# TP 1 — Analyse en composantes principales (ACP)

📓 Notebook : [`01-PCA.ipynb`](01-PCA.ipynb)

## Objectif
Réduire la dimension d'un jeu de données et **interpréter** les nouvelles variables obtenues (les composantes principales).

## Données
Performances de 41 décathloniens (JO d'Athènes 2004 et Décastar 2004) aux **10 épreuves** du décathlon, plus leur classement, leur total de points et leur compétition (`data/decathlon.txt`).

## Ce qui est fait
1. Prise en main de **pandas** : sélection de colonnes et de lignes, filtres, `loc`, visualisations (nuages de points, matrice de dispersion, `seaborn.jointplot`).
2. **Standardisation** des 10 épreuves, d'abord à la main, puis comparaison avec `StandardScaler`.
3. **ACP** avec `sklearn.decomposition.PCA` : projection des athlètes, variance expliquée (recalculée à la main pour vérifier `explained_variance_ratio_`), cercle des corrélations.
4. **Interprétation** des deux premières composantes, vérifiée avec le total de points (que l'ACP n'a pas utilisé).

## Résultats
| Composante | Variance expliquée | Cumul |
|---|---|---|
| PC1 | 32,7 % | 32,7 % |
| PC2 | 17,4 % | 50,1 % |
| PC3 | 14,0 % | 64,1 % |
| PC4 | 10,6 % | 74,7 % |

- **PC1 = niveau général de l'athlète.** Les courses (temps) s'opposent aux sauts et lancers (distances). PC1 est corrélée à **−0,96** avec le total de points.
- **PC2 = profil « puissance et endurance » face au profil « explosivité ».** Les lancers et le 400 m / 1500 m s'opposent au saut en longueur et à la perche. PC2 n'est **pas corrélée** au niveau global (r ≈ −0,02).

## À retenir
- On **standardise** avant une ACP quand les variables ont des unités différentes (secondes, mètres).
- La variance expliquée par une composante vaut `variance de la projection / variance totale`, soit λₖ / Σλ.
- Pas de « coude » net ici : les 10 épreuves portent des informations assez indépendantes, et 2 composantes ne résument que la moitié de la variance.
