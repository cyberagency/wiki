# Régression linéaire

## Objectif d'apprentissage

Déterminer la droite de régression des moindres carrés $\hat{y} = ax + b$ qui ajuste le mieux un nuage de points, vérifier la qualité de l'ajustement et utiliser cette droite pour prévoir une valeur.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Statistique à deux variables (base)](bivariate-statistics-base.md)
- [Coefficient de corrélation](correlation-coefficient.md)
- [Fonction du premier degré](linear-function.md)
- [Formule de la pente](slope-formula.md)

---

## En bref

Quand un nuage de points suit approximativement une direction, on cherche la droite qui le résume le mieux : la **droite de régression**. Elle minimise la somme des carrés des écarts verticaux entre les points et la droite (méthode des moindres carrés). Elle sert ensuite à **prévoir** la variable expliquée pour une nouvelle valeur de la variable explicative.

---

## Définition

### Définition précise

Soit une série de $n$ couples $(x_i, y_i)$ de moyennes $\bar{x}$ et $\bar{y}$. La droite de régression de $y$ en $x$ s'écrit :

$$ \hat{y} = ax + b, \qquad a = \frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}{\sum_{i=1}^{n}(x_i-\bar{x})^2}, \qquad b = \bar{y} - a\bar{x}. $$

La droite passe toujours par le point moyen $G(\bar{x}\,;\,\bar{y})$, d'où la formule de $b$.

**Lien avec la corrélation :** si $s_x$ et $s_y$ sont les écart-types et $r$ le coefficient de corrélation, alors $a = r \cdot \dfrac{s_y}{s_x}$ : plus la liaison est forte, plus la droite est « dressée » (en valeur absolue).

**Hypothèses :** le nuage présente une tendance linéaire et $\sum(x_i-\bar{x})^2 \neq 0$ (la variable $x$ n'est pas constante).
**Conclusion :** $\hat{y} = ax + b$ est la droite qui rend minimale la somme $\sum_{i=1}^{n}\big(y_i - (ax_i + b)\big)^2$ des carrés des écarts verticaux.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet de **prévoir** : à partir des ventes passées, estimer les ventes futures ; à partir des heures de révision, estimer un score.
- Elle résume un nuage de points en deux nombres, $a$ (la pente) et $b$ (l'ordonnée à l'origine), faciles à comparer.
- Elle est utilisée dans toutes les sciences : économie, biologie, météo, contrôle qualité, où l'on ajuste des données expérimentales.
- Dans la progression FWB, elle est l'aboutissement de la statistique à deux variables : après la lecture du nuage et le coefficient de corrélation, on construit le modèle.

---

## Méthode

1. **Vérifier la tendance linéaire** : si le coefficient de corrélation $|r|$ est faible, une droite de régression est peu fiable.
2. **Calculer** les moyennes $\bar{x}$ et $\bar{y}$.
3. **Construire le tableau des écarts** : $x_i-\bar{x}$, $y_i-\bar{y}$, le produit et $(x_i-\bar{x})^2$ pour chaque couple.
4. **Calculer** $a$ (quotient des deux sommes) puis $b = \bar{y} - a\bar{x}$.
5. **Vérifier** la droite sur deux ou trois points du tableau, puis l'utiliser pour prévoir — avec prudence si la nouvelle valeur est loin de l'intervalle des données (extrapolation).

---

## Exemple 1 — Droite de régression sur un petit échantillon

**Énoncé :** Mêmes données que pour le coefficient de corrélation :

| $x_i$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $y_i$ | 2 | 3 | 5 | 4 | 6 |

Déterminer la droite de régression et prévoir $y$ pour $x = 6$.

**Résolution :**
- Moyennes : $\bar{x} = 3$ ; $\bar{y} = 4$.
- Somme des produits : $(x_i-\bar{x})(y_i-\bar{y})$ donne $4 + 1 + 0 + 0 + 4 = 9$.
- Somme des carrés : $\sum(x_i-\bar{x})^2 = 4 + 1 + 0 + 1 + 4 = 10$.
- $a = \dfrac{9}{10} = 0{,}9$ ; $b = \bar{y} - a\bar{x} = 4 - 0{,}9 \times 3 = 4 - 2{,}7 = 1{,}3$.
- Droite : $\hat{y} = 0{,}9x + 1{,}3$.

**Vérification :** on remet quelques valeurs dans la droite : $x=1$ donne $\hat{y}=2{,}2$ (réel $2$), $x=3$ donne $\hat{y}=4{,}0$ (réel $5$), $x=5$ donne $\hat{y}=5{,}8$ (réel $6$) : les prévisions frôlent les données. Prévision : pour $x=6$, $\hat{y}=0{,}9 \times 6 + 1{,}3 = 6{,}7$.

---

## Exemple 2 — Prévision du chiffre d'affaires

**Énoncé :** Une petite entreprise relève ses dépenses publicitaires $x$ (en centaines d'euros) et son chiffre d'affaires $y$ (en centaines d'euros) sur 6 mois :

| $x_i$ | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $y_i$ | 12 | 15 | 18 | 19 | 24 | 26 |

Prévoir le chiffre d'affaires pour des dépenses de $700$ €.

**Résolution :**
- Modélisation : $x$ est la variable explicative, $y$ la variable expliquée ; $x=7$ correspond à $700$ €.
- Moyennes : $\bar{x} = 3{,}5$ ; $\bar{y} = (12+15+18+19+24+26)/6 = 19$.
- Somme des produits : $(-2{,}5)(-7) + (-1{,}5)(-4) + (-0{,}5)(-1) + (0{,}5)(0) + (1{,}5)(5) + (2{,}5)(7) = 17{,}5 + 6 + 0{,}5 + 0 + 7{,}5 + 17{,}5 = 49$.
- Somme des carrés : $6{,}25 + 2{,}25 + 0{,}25 + 0{,}25 + 2{,}25 + 6{,}25 = 17{,}5$.
- $a = \dfrac{49}{17{,}5} = 2{,}8$ ; $b = 19 - 2{,}8 \times 3{,}5 = 19 - 9{,}8 = 9{,}2$.
- Droite : $\hat{y} = 2{,}8x + 9{,}2$. Prévision : $x=7$ donne $\hat{y} = 2{,}8 \times 7 + 9{,}2 = 28{,}8$, soit environ $2\,880$ €.

**Vérification :** la droite donne $\hat{y} = 12{,}0; 14{,}8; 17{,}6; 20{,}4; 23{,}2; 26{,}0$ pour les six mois : les écarts avec les valeurs réelles sont petits ($0$ ; $0{,}2$ ; $0{,}4$ ; $-1{,}4$ ; $0{,}8$ ; $0$), l'ajustement est bon. La prévision $2\,880$ € prolonge naturellement la tendance ; elle reste une estimation, pas une certitude.

---

## Erreurs fréquentes

- **Confondre $a$ et $r$** : $a$ est la pente (dépend des unités), $r$ est sans unité ; on ne peut pas lire l'un dans l'autre sans les écart-types.
- **Extrapoler trop loin** : prévoir pour $x = 100$ avec des données allant de 1 à 6 suppose que la tendance linéaire continue, ce qui n'est pas garanti.
- **Oublier que la droite passe par $G$** : remplacer $b$ par $\bar{y}$ tout seul, sans retrancher $a\bar{x}$, décale toute la droite.
- **Confondre les axes** : la régression de $y$ en $x$ et celle de $x$ en $y$ sont deux droites différentes ; il faut respecter le choix de la variable explicative.
- **Conclure une causalité** : une bonne droite d'ajustement ne prouve pas que $x$ fait varier $y$.

---

## À retenir

- Droite de régression : $\hat{y} = ax + b$ avec $a = \dfrac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sum (x_i-\bar{x})^2}$ et $b = \bar{y} - a\bar{x}$.
- La droite passe par le point moyen $G(\bar{x}\,;\,\bar{y})$.
- Elle minimise la somme des carrés des écarts verticaux (moindres carrés).
- Utilisation : prévoir $\hat{y}$ pour un $x$ donné ; prudence en dehors de l'intervalle des données.
- Un bon ajustement demande $|r|$ proche de 1 ; sinon, le modèle linéaire est à remettre en question.

---

## Référentiel officiel

* **UAA :** `5GUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Statistique
* **Type :** Méthode

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Régression linéaire (rechercher « régression linéaire »)](https://fr.khanacademy.org)
* [Wikipédia — Régression linéaire](https://fr.wikipedia.org/wiki/Régression_linéaire)
* [Wikipédia — Méthode des moindres carrés](https://fr.wikipedia.org/wiki/Méthode_des_moindres_carrés)
* [Maths-et-tiques — Statistiques à deux variables (rechercher « statistiques à deux variables »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Coefficient de corrélation](correlation-coefficient.md)
- [Statistique à deux variables (base)](bivariate-statistics-base.md)
- [Fonction du premier degré](linear-function.md)
- [Formule de la pente](slope-formula.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
