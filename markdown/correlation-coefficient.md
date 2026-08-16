# Coefficient de corrélation

## Objectif d'apprentissage

Calculer le coefficient de corrélation linéaire $r$ d'une série statistique à deux variables, puis l'interpréter pour quantifier la force et le sens du lien linéaire entre les deux variables.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Statistique à deux variables (base)](bivariate-statistics-base.md)
- [Variance et écart-type](variance-and-standard-deviation.md)

---

## En bref

Le coefficient de corrélation linéaire de Bravais-Pearson, noté $r$, mesure à quel point un nuage de points ressemble à une droite. Il vaut toujours entre $-1$ et $1$ : le signe donne le **sens** du lien, la valeur absolue sa **force**.

---

## Définition

### Définition précise

Soit une série de $n$ couples $(x_i, y_i)$, avec $\bar{x}$ et $\bar{y}$ les moyennes. Le coefficient de corrélation linéaire est :

$$ r = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2} \cdot \sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}}. $$

**Interprétation :**

| Valeur de $r$ | Signification |
|---|---|
| $r = 1$ | lien linéaire croissant parfait (points alignés en montant) |
| $0 < r < 1$ | lien linéaire croissant, plus fort si $r$ proche de $1$ |
| $r = 0$ | pas de lien linéaire |
| $-1 < r < 0$ | lien linéaire décroissant, plus fort si $r$ proche de $-1$ |
| $r = -1$ | lien linéaire décroissant parfait (points alignés en descendant) |

**Hypothèses :** aucune des deux séries n'est constante (sinon un dénominateur s'annule) ; $r$ ne mesure que le lien **linéaire**, pas un lien de forme quelconque.
**Conclusion :** $r \in [-1\,;\,1]$ est sans unité ; il dépend de l'alignement des points, pas de la pente de la droite ni de l'échelle des axes.

---

## Pourquoi cette notion est-elle utile ?

- Elle transforme un jugement visuel (« le nuage monte ») en un nombre comparable d'un exercice à l'autre : $r = 0{,}9$ est quantifiable, « une jolie montée » ne l'est pas.
- Elle est un outil de tri : un $|r|$ proche de 1 justifie de poursuivre par une régression linéaire ; un $|r|$ proche de 0 invite à chercher un autre modèle ou une autre variable.
- Elle intervient dans de nombreux domaines : économie, médecine, sciences sociales, où l'on veut savoir si deux mesures évoluent ensemble.
- Dans la progression FWB, elle se situe entre la statistique à deux variables (lecture du nuage) et la régression linéaire (construction du modèle).

---

## Méthode

1. **Vérifier** qu'aucune des deux variables n'est constante : si tous les $y_i$ sont égaux, la formule divise par zéro.
2. **Calculer** les moyennes $\bar{x}$ et $\bar{y}$.
3. **Construire le tableau des écarts** : pour chaque couple, noter $x_i - \bar{x}$, $y_i - \bar{y}$, leur produit et les deux carrés.
4. **Sommer** la colonne des produits (numérateur) et les deux colonnes de carrés (dénominateur).
5. **Appliquer** la formule et **interpréter** : signe d'abord, valeur absolue ensuite.

---

## Exemple 1 — Calcul complet sur un petit échantillon

**Énoncé :** Cinq élèves notent leurs heures de révision $x$ et leur score au test $y$ :

| $x_i$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $y_i$ | 2 | 3 | 5 | 4 | 6 |

Calculer $r$.

**Résolution :**
- Moyennes : $\bar{x} = 3$ ; $\bar{y} = (2+3+5+4+6)/5 = 4$.
- Tableau des écarts :

| $i$ | $x_i-\bar{x}$ | $y_i-\bar{y}$ | produit | $(x_i-\bar{x})^2$ | $(y_i-\bar{y})^2$ |
|---|---|---|---|---|---|
| 1 | $-2$ | $-2$ | $4$ | $4$ | $4$ |
| 2 | $-1$ | $-1$ | $1$ | $1$ | $1$ |
| 3 | $0$ | $1$ | $0$ | $0$ | $1$ |
| 4 | $1$ | $0$ | $0$ | $1$ | $0$ |
| 5 | $2$ | $2$ | $4$ | $4$ | $4$ |
| **sommes** | | | **$9$** | **$10$** | **$10$** |

- Application : $r = \dfrac{9}{\sqrt{10 \times 10}} = \dfrac{9}{10} = 0{,}9$.

**Vérification :** $r = 0{,}9$ est proche de 1, cohérent avec un nuage qui monte presque régulièrement (le point $(3;5)$ est le seul qui s'écarte nettement de la tendance). On peut aussi remarquer qu'un lien parfait donnerait $r = 1$ : ici la plupart des points sont alignés.

---

## Exemple 2 — Lien négatif : heures d'entraînement et erreurs

**Énoncé :** Six musiciens notent leurs heures d'entraînement hebdomadaires $x$ et le nombre d'erreurs $y$ lors d'un morceau imposé :

| $x_i$ | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $y_i$ | 8 | 7 | 5 | 6 | 4 | 3 |

**Résolution :**
- Modélisation : on s'attend à ce que plus d'entraînement diminue les erreurs : lien décroissant.
- Moyennes : $\bar{x} = 3{,}5$ ; $\bar{y} = (8+7+5+6+4+3)/6 = 5{,}5$.
- Écarts en $x$ : $-2{,}5; -1{,}5; -0{,}5; 0{,}5; 1{,}5; 2{,}5$ (somme des carrés $= 17{,}5$). Écarts en $y$ : $2{,}5; 1{,}5; -0{,}5; 0{,}5; -1{,}5; -2{,}5$ (somme des carrés $= 17{,}5$).
- Produits : $-6{,}25; -2{,}25; 0{,}25; 0{,}25; -2{,}25; -6{,}25$, somme $= -16{,}5$.
- Application : $r = \dfrac{-16{,}5}{\sqrt{17{,}5 \times 17{,}5}} = \dfrac{-16{,}5}{17{,}5} = -0{,}94$.

**Vérification :** $r \approx -0{,}94$ : lien **décroissant fort** (plus d'entraînement, moins d'erreurs). De plus, $r^2 \approx 0{,}89$ : environ 89 % de la variation du nombre d'erreurs s'explique par le lien linéaire avec les heures d'entraînement ; le reste tient à d'autres facteurs.

---

## Erreurs fréquentes

- **Croire que $r = 0$ signifie « aucun lien »** : cela signifie seulement « aucun lien **linéaire** » ; un nuage en arc de parabole peut donner $r$ proche de 0.
- **Confondre corrélation et causalité** : deux variables corrélées ne se causent pas forcément l'une l'autre (ventes de glaces et noyades sont corrélées sans lien de cause direct).
- **Confondre force et signe** : $r = -0{,}9$ est aussi fort que $r = 0{,}9$ ; seul le sens change.
- **Diviser par zéro** : si l'une des séries est constante, la formule est indéfinie ; on ne doit pas inventer une valeur de $r$.
- **Attribuer une unité à $r$** : $r$ est sans dimension ; l'écrire « $r = 0{,}9$ kg » n'a pas de sens.

---

## À retenir

- Formule : $r = \dfrac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum (x_i-\bar{x})^2 \cdot \sum (y_i-\bar{y})^2}}$.
- $r \in [-1\,;\,1]$, sans unité ; signe = sens, valeur absolue = force.
- $r = 1$ ou $-1$ : points parfaitement alignés ; $r = 0$ : pas de lien linéaire.
- $r$ ne mesure que le lien **linéaire** et n'implique aucune causalité.
- Suite logique : si $|r|$ est proche de 1, on peut modéliser le nuage par la droite de régression.

---

## Référentiel officiel

* **UAA :** `5GUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Statistique
* **Type :** Mesure

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Coefficient de corrélation (rechercher « coefficient de corrélation »)](https://fr.khanacademy.org)
* [Wikipédia — Coefficient de corrélation](https://fr.wikipedia.org/wiki/Coefficient_de_corrélation)
* [Wikipédia — Corrélation (statistiques)](https://fr.wikipedia.org/wiki/Corrélation_(statistiques))
* [Maths-et-tiques — Corrélation (rechercher « corrélation »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Régression linéaire](linear-regression.md)
- [Statistique à deux variables (base)](bivariate-statistics-base.md)
- [Variance et écart-type](variance-and-standard-deviation.md)
- [Fonction du premier degré](linear-function.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
