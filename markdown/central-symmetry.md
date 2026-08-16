# Symétrie centrale

## Objectif d'apprentissage

Construire le symétrique d'un point, d'un segment et d'une figure par rapport à un point (centre de symétrie), et reconnaître les figures qui possèdent un centre de symétrie.

---

## Prérequis

- [Symétrie axiale](axial-symmetry.md)
- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)

---

## En bref

Deux figures sont symétriques par rapport à un point $O$ si on peut passer de l'une à l'autre par un demi-tour autour de $O$. Chaque point $M$ et son image $M'$ sont alignés avec $O$, de part et d'autre de $O$, à égale distance. C'est la symétrie du pivot de $180^\circ$.

---

## Définition

### Définition précise

**Symétrie centrale de centre $O$ :** à un point $M$, on associe le point $M'$, image de $M$, tel que :

- $O$ est le **milieu** du segment $[MM']$ ;
- si $M = O$, alors $M' = O$ (le centre est laissé fixe).

Le point $O$ s'appelle le **centre de symétrie**.

**Propriétés :** la symétrie centrale conserve les distances, les angles et les aires ; elle transforme une droite en une droite parallèle, un segment en un segment de même longueur, un cercle en un cercle de même rayon. Contrairement à la symétrie axiale, elle **conserve l'orientation** : un angle de $30^\circ$ garde son sens de rotation.

**Hypothèses :** $O$ est un point donné, $M$ un point quelconque du plan.
**Conclusion :** il existe un point unique $M'$ vérifiant les conditions ci-dessus.
**Preuve (idée) :** la construction à la règle (droite $OM$) et au compas (report de $OM$ de l'autre côté) garantit que $O$ est le milieu de $[MM']$.

---

## Pourquoi cette notion est-elle utile ?

- Elle modélise le demi-tour : une figure et son image se superposent après une rotation de $180^\circ$ autour du centre.
- Un parallélogramme possède un centre de symétrie : le point de rencontre de ses diagonales. C'est la propriété qui explique que ses diagonales se coupent en leur milieu.
- Elle sert à compléter des figures à demi-tour (rosaces, pavages, symboles) et à prouver qu'un quadrilatère est un parallélogramme.
- Elle prépare la translation et, plus tard, les rotations quelconques du plan.

---

## Méthode

1. **Tracer** la droite passant par le centre $O$ et le point $M$.
2. **Reporter** la distance $OM$ de l'autre côté de $O$ avec le compas : le point $M'$ obtenu vérifie $OM' = OM$ et $O$ est le milieu de $[MM']$.
3. **Répéter** pour chaque sommet de la figure à transformer.
4. **Relier** les images des sommets dans le même ordre : on obtient la figure symétrique.
5. **Vérifier** : chaque segment reliant un point à son image passe par $O$ et a $O$ pour milieu ; les longueurs des côtés sont conservées.

---

## Exemple 1 — Application directe

**Énoncé :** Un point $M$ est situé à $4\ \text{cm}$ du centre de symétrie $O$. Construire son image $M'$ et préciser la distance $MM'$.

**Résolution :**

On trace la droite $OM$ et on reporte $4\ \text{cm}$ de l'autre côté de $O$ : $M'$ est le point de la droite tel que $OM' = 4\ \text{cm}$.

$MM' = OM + OM' = 4 + 4 = 8\ \text{cm}$.

**Vérification :** $O$ est bien le milieu de $[MM']$ et $MM' = 2 \times OM = 8\ \text{cm}$ ; la construction au compas garantit l'égalité des distances.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un quadrilatère $PQRS$ a pour centre de symétrie le point de rencontre de ses diagonales. Le côté $PQ$ mesure $6\ \text{cm}$. Que peut-on dire de $RS$ ? Ce quadrilatère est-il nécessairement un parallélogramme ?

**Résolution :**
- Modélisation : par symétrie centrale, chaque point a pour image le point opposé dans la figure ; le côté $PQ$ a pour image le côté $RS$.
- La symétrie centrale conserve les longueurs : $RS = PQ = 6\ \text{cm}$.
- Les diagonales ayant pour milieu le centre de symétrie, elles se coupent en leur milieu : c'est exactement la propriété caractéristique du parallélogramme.
- Vérification : un parallélogramme $PQRS$ a bien ses côtés opposés égaux ($PQ = RS = 6\ \text{cm}$) et ses diagonales qui se coupent en leur milieu ; la réponse est cohérente avec les [propriétés des quadrilatères](quadrilateral-properties.md).

---

## Erreurs fréquentes

- **Confondre symétrie centrale et axiale** : la centrale se fait autour d'un point (demi-tour), l'axiale se fait autour d'une droite (pliage).
- **Placer $M'$ du même côté de $O$ que $M$** : l'image est toujours de l'autre côté, à égale distance.
- **Croire que la symétrie centrale inverse l'orientation** : elle la conserve ; seul le pliage (symétrie axiale) inverse le sens.
- **Oublier que le centre $O$ est invariant** : un point confondu avec $O$ a pour image lui-même.
- **Ne pas vérifier que $O$ est le milieu** : sur une figure, les segments $[MM']$ doivent tous passer par $O$ et y être coupés en deux.

---

## À retenir

- Image de $M$ par la symétrie de centre $O$ : $O$ milieu de $[MM']$.
- Le centre $O$ est le seul point invariant.
- La symétrie centrale conserve distances, angles, aires **et** l'orientation ; elle transforme une droite en une droite parallèle.
- Piège majeur : c'est un demi-tour autour d'un point, pas un pliage autour d'une droite.
- Notion suivante : la [translation](translation.md), qui glisse une figure sans la tourner.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Géométrie (Champ 1)
* **Type :** Transformation

FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — La symétrie centrale](https://fr.khanacademy.org) (rechercher « symétrie centrale »)
* [Wikipédia — Symétrie (transformation géométrique)](https://fr.wikipedia.org/wiki/Sym%C3%A9trie_%28transformation_g%C3%A9om%C3%A9trique%29)
* [maths-et-tiques — Symétrie centrale](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Symétrie axiale](axial-symmetry.md)
- [Translation](translation.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)
- [Aire du rectangle](rectangle-area.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
