# TP 5 — Régularisation L1 et L2

📓 Notebook : [`05-Regularization.ipynb`](05-Regularization.ipynb)

## Objectif
Comprendre l'effet des régularisations **L2 (ridge)** et **L1 (lasso)** sur une régression logistique en grande dimension : performance, valeur des coefficients, sélection de variables, choix du paramètre C.

## Données
183 tumeurs (61 de l'endomètre, 122 de l'utérus) décrites par **3 000 gènes** (`small_Endometrium_Uterus.csv`). Le découpage est de 70 % pour le train et 30 % pour le test (55 tumeurs).

## Ce qui est fait
1. Régression logistique **non régularisée**, sur données brutes puis standardisées.
2. **L2** avec C = 0,01, comparaison des coefficients, puis **choix de C** par `GridSearchCV` (avec la courbe AUC en fonction de C).
3. **L1** avec C = 10 : nombre de gènes conservés, coefficients, puis choix de C.
4. Comparaison des gènes sélectionnés selon C.
5. Pour une comparaison fiable, une **validation croisée répétée** (5 plis × 5 répétitions) de toutes les configurations.

## Résultats
| Modèle | AUC test (55 ex.) | AUC CV répétée | Gènes utilisés |
|---|---|---|---|
| Sans régularisation, brut | 0,566 | — | 3 000 |
| Sans régularisation, standardisé | 0,859 | 0,842 | 3 000 |
| L2, C = 0,01 | 0,820 | **0,861** | 3 000 |
| L2, C optimal (1,6·10⁻³) | 0,841 | 0,854 | 3 000 |
| L1, C = 10 | 0,741 | 0,775 | 105 |
| L1, C optimal (≈ 546) | 0,791 | 0,822 | 528 |

- **L2** rétrécit tous les coefficients (norme divisée par environ 5) sans en annuler aucun.
- **L1** annule la plupart des coefficients : avec C = 10, **2 895 gènes sur 3 000** sont écartés. Les sélections sont **emboîtées** quand C augmente (104 des 105 gènes sont conservés).

## À retenir
- Dans scikit-learn, **C = 1/λ** : un petit C correspond à une forte régularisation.
- L2 sert à **stabiliser** et à mieux généraliser, L1 à **sélectionner des variables** et à rendre le modèle interprétable.
- Ici, le signal est réparti sur beaucoup de gènes corrélés : **L2 l'emporte**. L1 est plus interprétable mais moins performant.
- Un jeu de test de 55 exemples **ne permet pas de classer des modèles proches** : sur ce test, le modèle non régularisé paraissait le meilleur, alors que la validation croisée répétée montre le contraire.
