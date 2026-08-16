# Statistique à deux variables (base)

## Objectif d'apprentissage

Représenter une série statistique à deux variables sous forme de tableau de couples et de nuage de points, calculer les moyennes des deux variables et décrire la tendance du nuage (croissante, décroissante ou sans lien apparent).

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Variance et écart-type](variance-and-standard-deviation.md)
- [Fonction du premier degré](linear-function.md)

---

## En bref

En statistique, on mesure souvent **deux grandeurs sur chaque individu** : par exemple la taille et le poids, la température et les ventes. On obtient alors une liste de couples $(x_i, y_i)$ que l'on place dans un plan : c'est le **nuage de points**. La forme de ce nuage dit si les deux variables évoluent ensemble ou non.

---

## Définition

### Définition précise

**Série à deux variables :** on observe $n$ individus ; pour chaque individu $i$, on relève deux valeurs : la variable explicative $x_i$ et la variable expliquée $y_i$.

**Tableau de couples :** les données sont présentées en deux lignes ou deux colonnes :

$$ \begin{array}{c|ccccc} \text{individu} & 1 & 2 & 3 & \dots & n \\ \hline x_i & x_1 & x_2 & x_3 & \dots & x_n \\ y_i & y_1 & y_2 & y_3 & \dots & y_n \end{array} $$

**Nuage de points :** l'ensemble des points $M_i(x_i\,;\,y_i)$ placés dans un repère.

**Point moyen :** le point $G(\bar{x}\,;\,\bar{y})$ dont l'abscisse est la moyenne $\bar{x}$ des $x_i$ et l'ordonnée la moyenne $\bar{y}$ des $y_i$ :

$$ \bar{x} = \frac{x_1 + x_2 + \dots + x_n}{n}, \qquad \bar{y} = \frac{y_1 + y_2 + \dots + y_n}{n}. $$

**Lecture du nuage :** si les points s'alignent approximativement en montant, le lien est **croissant** ; en descendant, il est **décroissant** ; s'ils sont dispersés sans direction nette, il n'y a pas de lien apparent.

**Hypothèses :** les deux variables sont mesurées sur les mêmes individus et dans les mêmes unités de mesure respectives.
**Conclusion :** le nuage de points et le point moyen résument visuellement la liaison entre les deux variables avant tout calcul de corrélation ou de régression.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet de **voir** une liaison avant de la quantifier : un graphique bien construit vaut un long tableau.
- Elle introduit le vocabulaire nécessaire pour la suite (variable explicative, nuage, point moyen), utilisé par le coefficient de corrélation et la régression linéaire.
- Dans la vie courante, les « statistiques à deux variables » apparaissent partout : sondages, relevés météo, résultats scolaires, courbes d'évolution.
- Dans la progression FWB, elle complète la statistique descriptive à une variable (moyenne, variance, écart-type) en ajoutant la question : « ces deux mesures sont-elles liées ? ».

---

## Méthode

1. **Repérer** les deux variables et le nombre $n$ d'individus ; décider laquelle est la variable explicative $x$ et laquelle est la variable expliquée $y$.
2. **Présenter** les couples dans un tableau.
3. **Calculer** $\bar{x}$ et $\bar{y}$ en divisant chaque somme par $n$.
4. **Placer** le nuage de points $M_i(x_i\,;\,y_i)$ et le point moyen $G(\bar{x}\,;\,\bar{y})$.
5. **Décrire** la tendance : direction générale (montée, descente, aucun alignement) et dispersion (points proches d'une ligne ou éparpillés).

---

## Exemple 1 — Température et ventes de glaces

**Énoncé :** Un glacier note la température maximale $x$ (en °C) et ses ventes $y$ (en nombre de cornets) pour 5 journées.

| Journée | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $x_i$ (°C) | 15 | 18 | 20 | 22 | 25 |
| $y_i$ (cornets) | 40 | 46 | 50 | 54 | 60 |

**Résolution :**
- Calcul des moyennes : $\bar{x} = \dfrac{15+18+20+22+25}{5} = \dfrac{100}{5} = 20$°C ; $\bar{y} = \dfrac{40+46+50+54+60}{5} = \dfrac{250}{5} = 50$ cornets.
- Le point moyen est $G(20\,;\,50)$.
- Nuage : quand la température monte, les ventes montent aussi : la tendance est **croissante**.
- Les points sont presque alignés : le lien semble fort et proche d'une droite.

**Vérification :** entre deux journées consécutives, la température monte de $2$ à $3$°C et les ventes de $4$ à $6$ cornets : chaque hausse de température s'accompagne bien d'une hausse des ventes, sans exception dans ce tableau.

---

## Exemple 2 — Taille et poids de six élèves

**Énoncé :** On mesure la taille $x$ (en cm) et le poids $y$ (en kg) de 6 élèves.

| Élève | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $x_i$ (cm) | 150 | 155 | 160 | 165 | 170 | 175 |
| $y_i$ (kg) | 45 | 52 | 56 | 59 | 66 | 70 |

**Résolution :**
- Modélisation : on choisit la taille comme variable explicative $x$ (elle précède logiquement le poids).
- Calculs : $\bar{x} = \dfrac{975}{6} = 162{,}5$ cm ; $\bar{y} = \dfrac{348}{6} = 58$ kg. Le point moyen est $G(162{,}5\,;\,58)$.
- Lecture du nuage : quand la taille augmente de 5 cm, le poids augmente d'environ 4 à 7 kg : tendance **croissante**, mais les points ne sont pas exactement alignés.

**Vérification :** la dernière élève (175 cm, 70 kg) se situe légèrement au-dessous de la ligne générale dessinée par les autres points : elle suit la tendance sans s'y trouver exactement. Un tel écart est normal dans un nuage « à peu près linéaire » ; on ne doit pas conclure à une relation exacte.

---

## Erreurs fréquentes

- **Confondre les deux variables** : inverser $x$ et $y$ change l'axe de lecture et le sens de l'interprétation.
- **Oublier de diviser par $n$** pour la moyenne : on additionne les 5 valeurs et on écrit la somme comme si c'était la moyenne.
- **Dessiner une droite exacte à travers le nuage** : dans une série réelle, les points s'approchent d'une tendance, ils ne s'y posent pas tous.
- **Conclure une cause à partir d'une tendance** : la hausse des ventes de glaces accompagne la chaleur, elle n'est pas nécessairement « causée » par elle dans un simple relevé.
- **Mélanger les unités** : on moyenne des tailles en cm et des poids en kg séparément, jamais ensemble.

---

## À retenir

- Série à deux variables : $n$ couples $(x_i, y_i)$ mesurés sur les mêmes individus.
- Nuage de points : ensemble des points $M_i(x_i\,;\,y_i)$ ; point moyen $G(\bar{x}\,;\,\bar{y})$.
- Lecture : nuage qui monte ⟶ lien croissant ; qui descend ⟶ lien décroissant ; dispersé ⟶ pas de lien apparent.
- La tendance doit être décrite avec prudence : « les deux variables évoluent dans le même sens », pas « l'une cause l'autre ».
- Suite logique : le coefficient de corrélation quantifie cette liaison, puis la régression linéaire la modélise.

---

## Référentiel officiel

* **UAA :** `5BUAA1` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Statistique
* **Type :** Concept

FWB : Programme de mathématiques (5e), orientations Math de base (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Statistique à deux variables (rechercher « statistique à deux variables »)](https://fr.khanacademy.org)
* [Wikipédia — Nuage de points](https://fr.wikipedia.org/wiki/Nuage_de_points)
* [Wikipédia — Corrélation (statistiques)](https://fr.wikipedia.org/wiki/Corrélation_(statistiques))
* [Maths-et-tiques — Statistiques à deux variables (rechercher « statistiques à deux variables »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Coefficient de corrélation](correlation-coefficient.md)
- [Régression linéaire](linear-regression.md)
- [Variance et écart-type](variance-and-standard-deviation.md)
- [Fonction du premier degré](linear-function.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
