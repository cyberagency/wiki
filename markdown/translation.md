# Translation

## Objectif d'apprentissage

Construire l'image d'un point, d'un segment et d'une figure par une translation donnée (sur quadrillage, dans un repère ou à l'aide d'un vecteur), reconnaître et exploiter les propriétés de conservation de la translation, et identifier une translation à partir d'une transformation donnée.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Symétrie axiale](axial-symmetry.md)
- [Symétrie centrale](central-symmetry.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)

---

## En bref

Une **translation** est un glissement : chaque point de la figure est déplacé de la même distance et dans la même direction. La figure d'arrivée a exactement les mêmes dimensions que la figure de départ, elle est juste « décalée ».

---

## Définition

### Définition précise

Une translation est déterminée par un **vecteur** $\vec{u}$ : elle associe à chaque point $A$ le point $A'$ tel que $\overrightarrow{AA'} = \vec{u}$.

**Hypothèses :** la direction et la distance du déplacement sont identiques pour tous les points de la figure.

**Conclusion :** $A'$ est l'image de $A$ par la translation de vecteur $\vec{u}$ ; on note $t_{\vec{u}}(A) = A'$.

**Propriétés conservées par une translation :**
- les longueurs : $A'B' = AB$ ;
- les angles : l'image d'un angle a la même amplitude ;
- le parallélisme et la perpendicularité : l'image d'une droite est une droite parallèle ;
- les aires : une figure et son image ont la même aire.

**Interprétation dans un repère :** dans un repère orthonormé, si $\vec{u}$ a pour coordonnées $\binom{a}{b}$ et si $A(x_A; y_A)$, alors $A'(x_A + a; y_A + b)$.

---

## Pourquoi cette notion est-elle utile ?

- **Modéliser des déplacements réels** : glisser un meuble, décaler un motif, suivre le mouvement d'un objet qui avance en ligne droite sans tourner.
- **Comprendre les autres transformations** : la symétrie axiale, la symétrie centrale et la rotation sont, comme la translation, des transformations qui conservent les distances ; elles se comparent naturellement entre elles.
- **Construire des frises et des pavages** : un motif répété par translation engendre une frise, omniprésente dans les arts et l'architecture.
- **Fonder la géométrie vectorielle** : le vecteur de translation est le premier « déplacement » formalisé, prélude aux vecteurs étudiés plus tard.

---

## Méthode

**1. Repérer le vecteur de translation** : sur quadrillage, compter les carreaux horizontalement et verticalement ; dans un repère, lire les coordonnées $\binom{a}{b}$ du vecteur.

**2. Déplacer chaque point** : pour construire l'image d'une figure, construire l'image de chacun de ses points remarquables (sommets, extrémités de segments), puis relier ces images dans le même ordre.

**3. Vérifier la conservation** : mesurer un côté de la figure de départ et le côté correspondant de l'image — ils doivent être égaux ; les droites correspondantes doivent rester parallèles.

**Cas particulier :** l'image d'une droite par une translation est une droite **parallèle** à la droite de départ.

---

## Exemple 1 — Application directe

**Énoncé :** Dans un repère orthonormé, placer $A(2;3)$ et $B(5;1)$. Construire l'image du segment $[AB]$ par la translation de vecteur $\vec{u}\binom{4}{2}$.

**Résolution :**
1. Image de $A$ : on ajoute les coordonnées du vecteur :
   $$A'(2+4;\,3+2) = A'(6;5)$$
2. Image de $B$ :
   $$B'(5+4;\,1+2) = B'(9;3)$$
3. On trace le segment $[A'B']$ : c'est l'image de $[AB]$.

**Vérification :** $A'B' = AB$ : le déplacement horizontal est de $5-2=3$ et vertical de $1-3=-2$ pour les deux segments ; de plus $[AB] \parallel [A'B']$ puisque les deux segments ont la même pente.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une frise est réalisée en répétant par translation un motif carré de 6 cm de côté. Le vecteur de translation déplace chaque motif de 8 cm vers la droite et de 2 cm vers le haut. Quelle est l'aire de la surface couverte par 5 motifs ?

**Résolution :**
- Modélisation : une translation conserve les longueurs et les aires : chaque motif a la même aire que le carré d'origine, soit $A = 6 \times 6 = 36\ \text{cm}^2$.
- Calcul : l'aire totale des 5 motifs est
  $$A_{totale} = 5 \times 36 = 180\ \text{cm}^2$$
- Vérification : l'aire ne dépend ni de la direction ni de la distance du glissement ; même si les motifs se recouvraient, il s'agirait d'une simple addition d'aires de carrés identiques. Avec 5 carrés de 6 cm de côté, un carré de 6 cm de côté et un nombre de motifs entiers, le résultat est cohérent.

**Conclusion :** les 5 motifs couvrent $180\ \text{cm}^2$.

---

## Erreurs fréquentes

- **Oublier la direction du glissement** : ajouter les coordonnées du vecteur aux mauvaises coordonnées (ex. ajouter $a$ à $y$ au lieu de $x$) — le point image est alors faux. Rappel : $x' = x + a$, $y' = y + b$.
- **Déplacer le point de départ au lieu de construire son image** : la translation déplace chaque point de la même façon ; on ne « déplace pas le repère ».
- **Croire que la translation déforme la figure** : les longueurs, les angles et les aires sont conservés ; une figure et son image sont superposables.
- **Confondre translation et symétrie** : une translation « glisse » sans retourner la figure ; une symétrie axiale la retourne. Les points de la figure d'arrivée sont ordonnés dans le même sens (pas en miroir).
- **Construire l'image d'un seul point puis relier au hasard** : il faut déplacer tous les points remarquables et relier les images dans le même ordre.

---

## À retenir

- Définition : $t_{\vec{u}}(A) = A'$ avec $\overrightarrow{AA'} = \vec{u}$.
- Dans un repère : si $A(x_A; y_A)$ et $\vec{u}\binom{a}{b}$, alors $A'(x_A + a; y_A + b)$.
- La translation conserve : longueurs, angles, parallélisme, perpendicularité, aires.
- L'image d'une droite est une droite parallèle.
- Construire : déplacer chaque point remarquable, relier les images dans le même ordre.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Géométrie (Champ 1)
* **Type :** Transformation

> FWB : Référentiel du tronc commun — Mathématiques (1re secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une transformation isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Translation](https://fr.wikipedia.org/wiki/Translation_(math%C3%A9matiques))
* [Khan Academy — Transformations géométriques](https://fr.khanacademy.org/math/geometrie) (rechercher « translation »)
* [Maths et tiques — Les transformations](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Symétrie axiale](axial-symmetry.md)
- [Symétrie centrale](central-symmetry.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
