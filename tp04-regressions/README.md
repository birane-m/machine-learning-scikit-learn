# TP 4 — Régression linéaire et régression logistique

📓 Notebook : [`04-Linear and logistic regressions.ipynb`](04-Linear%20and%20logistic%20regressions.ipynb)

## Objectif
Implémenter la régression linéaire soi-même, puis utiliser la régression logistique de scikit-learn sur un problème en grande dimension, en faisant attention à la **standardisation dans la validation croisée**.

## Données
- **Régression** : qualité des vins blancs (4 898 vins, 11 variables).
- **Classification** : 542 tumeurs (344 de sein, 198 d'ovaire) décrites par l'expression de **3 000 gènes** (`small_Breast_Ovary.csv`).

## Ce qui est fait
1. Régression linéaire scikit-learn évaluée en validation croisée à 10 plis.
2. Une classe **`MyLinearRegression`** écrite de zéro, avec deux méthodes de résolution :
   - **solution analytique** (équations normales, `np.linalg.solve`) ;
   - **descente de gradient**, avec sa courbe de convergence.
3. Régression logistique sur les tumeurs : données brutes, puis standardisées.
4. Mise en évidence d'une **fuite de données** : standardiser tout le jeu avant la validation croisée, comparé à une fonction `cross_validate_clf_with_scaling` qui réajuste le scaler sur chaque pli.

## Résultats
**Vins (régression linéaire, validation croisée 10 plis)** : MSE = 0,569, RMSE = 0,754, R² = 0,28. Ma solution analytique coïncide avec scikit-learn à 10⁻¹⁵ près, et la descente de gradient à 10⁻⁵ près.

| Tumeurs, régression logistique (validation croisée 10 plis) | Accuracy | AUC |
|---|---|---|
| Données brutes | 0,935 | 0,972 |
| Standardisation sur tout le jeu ⚠️ fuite | 0,965 | 0,989 |
| Standardisation dans chaque pli ✅ | 0,965 | **0,984** |

## À retenir
- Les trois façons de résoudre les moindres carrés donnent **le même modèle**. La solution analytique est exacte, la descente de gradient s'en approche itération après itération.
- Avec **p ≫ n** (3 000 gènes pour 542 tumeurs), les données sont séparables et la régression logistique non régularisée est très instable : c'est ce qui motive le [TP 5](../tp05-regularisation/).
- **Tout prétraitement doit être appris à l'intérieur de la validation croisée.** Sinon, l'évaluation est optimiste. Ici l'écart reste faible, mais il deviendrait énorme avec une sélection de variables.
