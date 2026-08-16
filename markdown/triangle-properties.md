# Propriétés des triangles

## Objectif d'apprentissage

Classer un triangle selon ses côtés et ses angles, calculer ses angles à partir de la somme de $180^\circ$, et utiliser l'égalité des angles d'un triangle isocèle ou équilatéral dans des figures et des problèmes simples.

---

## Prérequis

- [Somme des angles d'un triangle](sum-of-triangle-angles.md)
- [Propriétés des angles et parallèles](angles-and-parallels.md)

---

## En bref

Un triangle se caractérise par trois côtés et trois angles. Selon ses côtés, il est scalène, isocèle ou équilatéral ; selon ses angles, il est rectangle, obtusangle ou acutangle. Deux familles de propriétés (côtés et angles) se renforcent mutuellement : côtés égaux $\Rightarrow$ angles égaux, et réciproquement.

---

## Définition

### Définition précise

**Définitions et propriétés :**

- **Triangle scalène :** trois côtés de longueurs deux à deux différentes ; trois angles deux à deux différents.
- **Triangle isocèle :** deux côtés égaux, appelés côtés égaux, le troisième étant la base ; les angles à la base sont égaux.
- **Triangle équilatéral :** trois côtés égaux ; chaque angle vaut $60^\circ$.
- **Triangle rectangle :** un angle droit ; les deux autres angles sont aigus et complémentaires (somme $90^\circ$).
- **Triangle obtusangle :** un angle obtus (entre $90^\circ$ et $180^\circ$) ; les deux autres angles sont aigus.
- **Triangle acutangle :** trois angles aigus.

Dans tout triangle, la somme des angles vaut $180^\circ$.

**Hypothèses :** $ABC$ est un triangle non aplati (les trois sommets ne sont pas alignés).
**Conclusion :** selon ses mesures, le triangle possède les propriétés angulaires listées ci-dessus.
**Preuve (idée) :** dans un triangle isocèle de sommet $A$, on trace la médiatrice de la base ; elle partage le triangle en deux triangles rectangles superposables, d'où l'égalité des angles à la base. Pour l'équilatéral, les trois angles sont égaux et leur somme vaut $180^\circ$, donc chacun vaut $60^\circ$.

---

## Pourquoi cette notion est-elle utile ?

- Elle donne un langage précis pour décrire les figures et communiquer en géométrie (on ne dit pas « un triangle avec un angle droit » mais « un triangle rectangle »).
- Elle permet de calculer des angles par simple raisonnement, sans instrument de mesure, dès qu'une égalité de côtés est connue.
- Elle est le socle de démonstrations plus tardives : cas d'isométrie, Pythagore, trigonométrie (qui concernent les triangles rectangles).
- Les charpentes, toitures et structures en treillis utilisent systématiquement des triangles, surtout isocèles, pour leur rigidité.

---

## Méthode

1. **Classer le triangle** par ses côtés (scalène, isocèle, équilatéral) et par ses angles (rectangle, obtusangle, acutangle).
2. **Utiliser la somme de $180^\circ$** pour relier les angles entre eux.
3. **Appliquer les propriétés particulières :** angles à la base égaux si isocèle ; chaque angle $= 60^\circ$ si équilatéral ; angles aigus complémentaires si rectangle.
4. **Vérifier** la cohérence : somme $= 180^\circ$, angles compris entre $0^\circ$ et $180^\circ$, et compatibilité avec la classification annoncée.

---

## Exemple 1 — Application directe

**Énoncé :** Un triangle est isocèle et son angle au sommet vaut $30^\circ$. Calculer les deux angles à la base.

**Résolution :**

Les deux angles à la base sont égaux ; on les note $b$.

$30^\circ + b + b = 180^\circ$

$2b = 150^\circ$

$b = 75^\circ$

**Vérification :** $75^\circ + 75^\circ + 30^\circ = 180^\circ$. Les angles à la base sont bien égaux, la classification isocèle est respectée.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un pignon de toit a la forme d'un triangle rectangle dont l'un des angles aigus vaut $35^\circ$. Calculer l'autre angle aigu.

**Résolution :**
- Modélisation : le triangle est rectangle, donc l'angle droit vaut $90^\circ$ et la somme des deux angles aigus vaut $180^\circ - 90^\circ = 90^\circ$.
- Les deux angles aigus sont complémentaires : l'angle cherché vaut $90^\circ - 35^\circ = 55^\circ$.
- Vérification : $90^\circ + 35^\circ + 55^\circ = 180^\circ$ ; un pignon dont la pente correspond à $35^\circ$ et $55^\circ$ est plausible et symétrique par rapport à la verticale.

---

## Erreurs fréquentes

- **Croire que « deux côtés égaux » implique un angle droit** : un triangle isocèle n'est rectangle que si l'angle au sommet vaut $90^\circ$.
- **Donner aux angles à la base la moitié de l'angle au sommet** : dans l'exemple ci-dessus, la base vaut $(180^\circ - 30^\circ) \div 2 = 75^\circ$, pas $15^\circ$.
- **Oublier que l'équilatéral est aussi isocèle** : ses trois angles valent $60^\circ$ ; on ne calcule pas un angle par soustraction.
- **Confondre triangle rectangle et triangle équilatéral** : un triangle équilatéral n'a jamais d'angle droit (chaque angle vaut $60^\circ$).
- **Classer un triangle uniquement par les côtés sans vérifier les angles** : la classification complète demande les deux points de vue.

---

## À retenir

- Somme des angles : $180^\circ$ dans tout triangle.
- Isocèle : angles à la base égaux ; équilatéral : trois angles de $60^\circ$ ; rectangle : deux angles aigus complémentaires.
- Classification croisée : côtés (scalène / isocèle / équilatéral) et angles (rectangle / obtusangle / acutangle).
- Piège majeur : le triangle isocèle ne contient un angle droit que si l'angle au sommet vaut $90^\circ$.
- Notion suivante : les [propriétés des quadrilatères](quadrilateral-properties.md) généralisent ces raisonnements à quatre côtés.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Géométrie (Champ 1)
* **Type :** Propriété

> FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Les propriétés des triangles](https://fr.khanacademy.org) (rechercher « triangles isocèles et équilatéraux »)
* [Wikipédia — Triangle](https://fr.wikipedia.org/wiki/Triangle)
* [maths-et-tiques — Triangles particuliers](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Somme des angles d'un triangle](sum-of-triangle-angles.md)
- [Aire du triangle](triangle-area.md)
- [Formule aire triangle avec sinus](triangle-area-sine-formula.md)
- [Théorème de Pythagore](pythagorean-theorem.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 19** — Le triangle $ABC$ est équilatéral ($|AB| = |AC| = |BC|$). La droite $CD$ est une hauteur du triangle équilatéral $ABC$. JUSTIFIE par une propriété que le point $D$ est le milieu du côté $[AB]$.

*Réponse :* Toute hauteur d'un triangle équilatéral est aussi médiane (ou médiatrice, ou axe de symétrie), donc $D$ est le milieu de $[AB]$.


### 2024

**Item 34a** — Un losange $ABCD$ a tous ses côtés de longueur $6$ ; sa diagonale $BD$ mesure aussi $6$ et $[BE]$ est une hauteur. DÉTERMINE, sans mesurer, la longueur du segment $[AE]$.

*Réponse :* $|AE| = 3$

**Item 34b** — JUSTIFIE ta réponse précédente : $|AE| = \_\_\_$ car ...

*Réponse :* Le triangle $ABD$ est équilatéral ($|AB| = |BD| = |DA| = 6$). Dans un triangle équilatéral, la hauteur issue d'un sommet est aussi médiane (ou médiatrice), donc $E$ est le milieu de $[AD]$ : $|AE| = \dfrac{|AD|}{2} = \dfrac{6}{2} = 3$.

**Item 34c** — JUSTIFIE, sans mesurer, que l'amplitude de l'angle $BDC$ vaut $60^\circ$.

*Réponse :* Le triangle $BDC$ est équilatéral car $|BD| = |BC| = |CD| = 6$ ; dans un triangle équilatéral, les trois angles mesurent $60^\circ$, donc $|BDC| = 60^\circ$.


### 2025

**Item 20** — Les trios suivants représentent des mesures de segments (en cm) : $6 - 5 - 10$ ; $4 - 6 - 4$ ; $4 - 5 - 6$ ; $10 - 5 - 22$ ; $4 - 6 - 10$ ; $22 - 10 - 10$. Louis veut construire des triangles scalènes avec ces segments. ENTOURE les deux trios qui permettent de construire un triangle scalène.

*Réponse :* $6 - 5 - 10$ et $4 - 5 - 6$ (côtés tous distincts et inégalité triangulaire vérifiée ; les autres trios sont isocèles ou ne vérifient pas l'inégalité triangulaire).


### 2026

**Item 35** — Émilien affirme que l'on peut construire un losange de 4 cm de côté dont la grande diagonale mesure 9 cm. JUSTIFIE que cette construction n'est pas possible.

*Réponse :* Construction impossible : la grande diagonale (9 cm) partage le losange en deux triangles de côtés 4, 4 et 9 ; l'inégalité triangulaire n'est pas vérifiée car $4 + 4 = 8 < 9$.

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
