# Aire du parallélogramme

## Objectif d'apprentissage

Calculer l'aire d'un parallélogramme à partir d'une base et de la hauteur correspondante, et distinguer la hauteur (distance perpendiculaire) du côté oblique.

---

## Prérequis

- [Aire du rectangle](rectangle-area.md)
- [Proportionnalité directe](direct-proportionality.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)

---

## En bref

Un parallélogramme « penché » a la même aire qu'un rectangle de même base et de même hauteur : en coupant le triangle d'un côté et en le déplaçant de l'autre côté, on obtient un rectangle. Donc $A = base \times hauteur$, où la hauteur est la distance perpendiculaire entre les côtés parallèles.

---

## Définition

### Définition précise

**Aire du parallélogramme :** soit un parallélogramme de base $b$ et de hauteur $h$ relative à cette base (la hauteur est la distance perpendiculaire entre les deux côtés parallèles) :

$$ A = b \times h $$

**Hypothèses :** $b > 0$, $h > 0$, mesurés dans la même unité ; $h$ est la distance perpendiculaire entre les côtés parallèles de longueur $b$, pas la longueur du côté oblique.
**Conclusion :** l'aire est le produit base $×$ hauteur, comme pour un rectangle de mêmes mesures.
**Preuve (idée) :** on coupe le parallélogramme par une hauteur issue d'un sommet ; le triangle obtenu se déplace et se recolle à l'autre extrémité pour former un rectangle de base $b$ et de hauteur $h$.

---

## Pourquoi cette notion est-elle utile ?

- Elle montre qu'un déplacement « en biais » ne change pas la surface : le parallélogramme et le rectangle de même base et hauteur recouvrent autant de surface.
- Elle permet de calculer l'aire des terrains, dallages et panneaux de forme décalée.
- Elle est une étape vers l'aire du triangle, qui est la moitié d'un parallélogramme de même base et hauteur.
- En FWB, le découpage-recollement (technique du cisaillement) est un raisonnement géométrique fondamental réutilisé dans les aires et volumes.
- Elle explique pourquoi une porte ou une lame parallélogramme, glissée « en biais » dans son cadre, ne couvre pas plus de surface qu'un rectangle de même base et hauteur.

---

## Méthode

1. **Choisir** une base : un des côtés du parallélogramme.
2. **Tracer et mesurer la hauteur** : segment perpendiculaire joignant cette base au côté opposé ; mesurer cette distance avec la règle sur la perpendiculaire.
3. **Multiplier** base et hauteur.
4. **Exprimer** le résultat en unité carrée.
5. **Vérifier** : la hauteur est plus courte que le côté oblique (dans un parallélogramme non rectangle) ; l'aire doit être inférieure au produit base $×$ côté oblique.

---

## Exemple 1 — Application directe

**Énoncé :** Un parallélogramme a une base de $10\ \text{cm}$ et une hauteur de $4\ \text{cm}$. Calculer son aire.

**Résolution :**

$A = b \times h = 10 \times 4 = 40\ \text{cm}^2$

**Vérification :** le rectangle de $10\ \text{cm}$ sur $4\ \text{cm}$ a la même aire $40\ \text{cm}^2$ ; en déplaçant le triangle de côté, on superpose exactement les deux figures.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un panneau parallélogramme a une base de $8\ \text{cm}$, un côté oblique de $5\ \text{cm}$ et une hauteur de $3\ \text{cm}$. Quelle est son aire ? Pourquoi ne peut-on pas utiliser le côté oblique ?

**Résolution :**
- Modélisation : la hauteur vaut $3\ \text{cm}$, la base $8\ \text{cm}$.
- Calcul : $A = 8 \times 3 = 24\ \text{cm}^2$.
- Le produit $8 \times 5 = 40\ \text{cm}^2$ serait faux : $5\ \text{cm}$ est la longueur du côté oblique, pas la distance perpendiculaire entre les bases.
- Vérification : l'aire $24\ \text{cm}^2$ est bien inférieure à $40\ \text{cm}^2$, car dans un parallélogramme non rectangle la hauteur ($3\ \text{cm}$) est toujours plus petite que le côté oblique ($5\ \text{cm}$).

---

## Erreurs fréquentes

- **Multiplier base par côté oblique** : seul le produit base $×$ hauteur donne l'aire ; le côté oblique ne sert qu'aux périmètres.
- **Mesurer la hauteur « en biais »** : la hauteur se mesure sur la perpendiculaire aux côtés parallèles, pas le long du côté.
- **Oublier que rectangle et carré sont des parallélogrammes** : leurs hauteurs sont simplement leurs largeurs, la formule $b \times h$ les couvre.
- **Utiliser les diagonales comme base et hauteur** : les diagonales d'un parallélogramme ne donnent pas l'aire par simple produit.
- **Confondre l'aire avec le périmètre** : l'aire est une surface (unité carrée), le périmètre une longueur (unité simple).
- **Prolonger la base sans mesurer la distance perpendiculaire** : si la hauteur tombe hors du parallélogramme, on prolonge la base pour la mesurer, mais la formule $b \times h$ reste inchangée.
- **Mesurer la hauteur depuis un sommet du côté oblique** : la hauteur doit partir de la base et atteindre le côté opposé à angle droit, pas suivre une diagonale du sommet.

---

## À retenir

- Formule : $A_{parallélogramme} = b \times h$.
- La hauteur est la distance perpendiculaire entre les côtés parallèles.
- Un parallélogramme et un rectangle de même base et hauteur ont la même aire.
- Piège majeur : ne jamais multiplier base par côté oblique.
- Côtés correspondants : chaque paire de côtés parallèles donne une base et une hauteur possibles ; le produit est le même quel que soit le choix.
- Unités : base en mètres et hauteur en mètres donnent une aire en $\text{m}^2$ ; convertir d'abord si les unités diffèrent.
- Contrôle visuel : l'aire du parallélogramme égale celle du rectangle de mêmes base et hauteur ; dessiner le rectangle de référence aide à vérifier le résultat.
- Notion suivante : l'[aire du triangle](triangle-area.md), moitié de celle du parallélogramme.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Grandeurs (Champ 2)
* **Type :** Formule

> FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.


---

## Ressources complémentaires

* [Khan Academy — Aire d'un parallélogramme](https://fr.khanacademy.org) (rechercher « aire du parallélogramme »)
* [Wikipédia — Aire (géométrie)](https://fr.wikipedia.org/wiki/Aire_%28g%C3%A9om%C3%A9trie%29)
* [Wikipédia — Parallélogramme](https://fr.wikipedia.org/wiki/Parall%C3%A9logramme)
* [maths-et-tiques — Aire du parallélogramme](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Aire du rectangle](rectangle-area.md)
- [Aire du triangle](triangle-area.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)
- [Volume du parallélépipède rectangle](rectangular-prism-volume.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
