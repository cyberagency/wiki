# Condition d'orthogonalité de vecteurs

## Objectif d'apprentissage

Établir que deux vecteurs sont orthogonaux à partir de leurs coordonnées via l'annulation du produit scalaire, et utiliser cette condition pour déterminer un paramètre, une droite perpendiculaire ou un vecteur normal.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Produit scalaire](dot-product.md) (définition et calcul) ;
- la norme d'un vecteur — voir [Distance entre deux points](distance-two-points.md) ;
- le parallélisme et la perpendicularité dans le plan — voir [Condition de parallélisme](parallelism-condition.md).

---

## En bref

Deux vecteurs sont orthogonaux (leurs directions sont perpendiculaires) si et seulement si leur produit scalaire est nul. Ce critère algébrique simple remplace toute construction géométrique : il suffit de calculer $x_u x_v + y_u y_v$ et de tester si le résultat vaut 0.

$$\vec{u} \perp \vec{v} \iff \vec{u}\cdot\vec{v} = 0$$

---

## Définition

### Définition précise

Soient $\vec{u}=(x_u,y_u)$ et $\vec{v}=(x_v,y_v)$ deux vecteurs non nuls du plan.

> **Condition d'orthogonalité :**
> $$\vec{u} \perp \vec{v} \iff x_u x_v + y_u y_v = 0$$

Dans l'espace, avec $\vec{u}=(x_u,y_u,z_u)$ et $\vec{v}=(x_v,y_v,z_v)$ :
$$\vec{u} \perp \vec{v} \iff x_u x_v + y_u y_v + z_u z_v = 0$$

**Hypothèses :** vecteurs non nuls (le vecteur nul est orthogonal à tout vecteur par convention, mais on écarte ce cas dégénéré) ; formule de l'angle : $\cos 90° = 0$.
**Conclusion :** l'annulation du produit scalaire est une condition nécessaire et suffisante d'orthogonalité.
**Preuve (idée) :** $\vec{u}\cdot\vec{v} = |\vec{u}|\,|\vec{v}|\,\cos\theta$ ; les normes sont non nulles, donc $\vec{u}\cdot\vec{v} = 0 \iff \cos\theta = 0 \iff \theta = 90°$.

---

## Pourquoi cette notion est-elle utile ?

- **Tester une perpendicularité par le calcul** : sans mesurer d'angle, on vérifie l'orthogonalité de deux vecteurs, de deux droites, ou d'une droite et d'un plan.
- **Trouver un vecteur normal** : le vecteur normal à une droite (ou un plan) est orthogonal à tout vecteur directeur — c'est la clé des équations cartésiennes (voir [Équation d'un plan](plane-equation.md)).
- **Déterminer un paramètre** : la condition d'orthogonalité devient une équation en $m$, résolue en une ligne.
- **Outil de l'espace** : la même condition à trois coordonnées sert pour l'orthogonalité de droites et de plans dans l'espace.

---

## Méthode

**1. Repérer les coordonnées** de $\vec{u}$ et $\vec{v}$ (ou calculer les vecteurs directeurs à partir de deux points).

**2. Calculer le produit scalaire** : somme des produits des coordonnées correspondantes.

**3. Écrire la condition** $\vec{u}\cdot\vec{v} = 0$ et résoudre l'équation si un paramètre est inconnu.

**4. Vérifier la nature du résultat** : un produit scalaire nul confirme l'orthogonalité ; un produit non nul (même petit) l'infirme — il n'y a pas de « presque orthogonal ».

---

## Exemple 1 — Application directe

**Énoncé :** Vérifier si $\vec{u}=(2,3)$ et $\vec{v}=(6,-4)$ sont orthogonaux.

**Résolution :**
1. Produit scalaire : $\vec{u}\cdot\vec{v} = 2\times 6 + 3\times (-4) = 12 - 12 = 0$.
2. La condition $\vec{u}\cdot\vec{v} = 0$ est satisfaite : les vecteurs sont orthogonaux.

**Vérification :** les directions ont pour pentes $\frac{3}{2}$ et $\frac{-4}{6} = -\frac{2}{3}$ ; le produit des pentes vaut $\frac{3}{2}\times\left(-\frac{2}{3}\right) = -1$, ce qui est bien la condition de perpendicularité de deux droites ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Déterminer le réel $m$ pour que $\vec{u}=(m,4)$ soit orthogonal à $\vec{v}=(2,-1)$. Interpréter géométriquement.

**Résolution :**
- Modélisation : la condition d'orthogonalité donne une équation en $m$.
- Calculs :
  $$\vec{u}\cdot\vec{v} = 0 \iff m\times 2 + 4\times(-1) = 0 \iff 2m - 4 = 0 \iff m = 2$$
- Vérification : avec $m = 2$, $\vec{u}=(2,4)$ et $\vec{u}\cdot\vec{v} = 2\times 2 + 4\times(-1) = 4 - 4 = 0$ ✓. Géométriquement, $(2,4)$ est bien perpendiculaire à $(2,-1)$.

**Conclusion :** pour $m = 2$, les vecteurs sont orthogonaux.

---

## Erreurs fréquentes

- **Confondre orthogonal et parallèle** : le parallélisme se teste par la proportionnalité des coordonnées, l'orthogonalité par l'annulation du produit scalaire.
- **Oublier le signe** : $2m - 4 = 0$ donne $m = 2$, pas $m = -2$.
- **Diviser par un paramètre nul** : si $m$ peut valoir 0, on factorise plutôt qu'on divise.
- **Utiliser la formule à deux coordonnées dans l'espace** : en 3D, le produit scalaire comporte trois termes.
- **Conclure à tort que des vecteurs de normes différentes ne peuvent pas être orthogonaux** : l'orthogonalité ne dépend que des directions.

---

## À retenir

- $\vec{u} \perp \vec{v} \iff \vec{u}\cdot\vec{v} = 0$.
- Dans le plan : $x_u x_v + y_u y_v = 0$ ; dans l'espace : $x_u x_v + y_u y_v + z_u z_v = 0$.
- Un vecteur normal est orthogonal à tout vecteur directeur.
- Une condition d'orthogonalité se résout comme une équation en $m$.
- Le produit scalaire d'un vecteur non nul avec lui-même est strictement positif : un vecteur non nul n'est jamais orthogonal à lui-même.

---

## Référentiel officiel

* **UAA :** `6GUAA5`, `5SUAA6`, `5SUAA7` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Géométrie vectorielle
* **Type :** Condition

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Orthogonalité](https://fr.wikipedia.org/wiki/Orthogonalit%C3%A9)
* [Khan Academy — Vecteurs : produit scalaire](https://fr.khanacademy.org/math) (rechercher « vecteurs orthogonaux »)
* [Maths et tiques — Produit scalaire](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Produit scalaire](dot-product.md)
- [Équation d'un plan](plane-equation.md)
- [Équation d'une droite de l'espace](line-equation-space.md)
- [Condition de parallélisme](parallelism-condition.md)
- [Condition de perpendicularité](perpendicularity-condition.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
