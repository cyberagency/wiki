# Produit scalaire

> **Statut curriculaire :** le programme G/TT 6GUAA5 précise que le produit scalaire n’y est pas envisagé. Cette page doit donc être traitée comme contenu d’enrichissement ou rattachée au programme scientifique approprié, après vérification du programme concerné.

## Objectif d'apprentissage

Calculer le produit scalaire de deux vecteurs par la formule des coordonnées et par la formule avec cosinus, en déduire la longueur d'un vecteur, l'angle entre deux vecteurs, et déterminer si deux vecteurs sont orthogonaux.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Distance entre deux points](distance-two-points.md) (norme d'un vecteur) ;
- [Théorème de Pythagore](pythagorean-theorem.md) (lien avec les longueurs) ;
- la trigonométrie de base (cosinus d'un angle) — voir [Cosinus d'un angle aigu](cosine-definition.md).

---

## En bref

Le produit scalaire associe à deux vecteurs un **nombre réel** qui mesure leur alignement : positif si les vecteurs pointent dans le même sens, nul s'ils sont perpendiculaires, négatif s'ils pointent en sens contraires. C'est l'outil qui transforme des questions géométriques (longueur, angle, orthogonalité) en calculs algébriques.

$$\vec{u}\cdot\vec{v} = x_u x_v + y_u y_v = |\vec{u}|\,|\vec{v}|\,\cos\theta$$

---

## Définition

### Définition précise

Soient $\vec{u}=(x_u,y_u)$ et $\vec{v}=(x_v,y_v)$ deux vecteurs du plan, et $\theta$ l'angle formé par leurs directions.

> **Produit scalaire (forme algébrique) :**
> $$\vec{u}\cdot\vec{v} = x_u x_v + y_u y_v$$
>
> **Produit scalaire (forme géométrique) :**
> $$\vec{u}\cdot\vec{v} = |\vec{u}|\,|\vec{v}|\,\cos\theta$$

**Hypothèses :** vecteurs non nuls pour la forme avec $\cos\theta$ ; la forme algébrique vaut aussi avec le vecteur nul.
**Conclusion :** le résultat est un nombre réel ; il vérifie $\vec{u}\cdot\vec{v} = \vec{v}\cdot\vec{u}$ (commutativité) et $\vec{u}\cdot\vec{u} = |\vec{u}|^2$.
**Preuve (idée) :** la forme algébrique et la forme géométrique coïncident, ce qui s'établit par la loi des cosinus appliquée au triangle formé par $\vec{u}$, $\vec{v}$ et $\vec{u}-\vec{v}$.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer une longueur** : $|\vec{u}| = \sqrt{\vec{u}\cdot\vec{u}}$.
- **Calculer un angle** : $\cos\theta = \dfrac{\vec{u}\cdot\vec{v}}{|\vec{u}|\,|\vec{v}|}$ donne l'angle entre deux directions.
- **Tester l'orthogonalité** : $\vec{u} \perp \vec{v} \iff \vec{u}\cdot\vec{v} = 0$ — voir [Condition d'orthogonalité de vecteurs](orthogonality-condition-vectors.md).
- **Outil de l'espace** : il sert à établir l'équation d'un plan et la distance d'un point à un plan ([Équation d'un plan](plane-equation.md), [Distance point-plan](distance-point-to-plane.md)).
- **Modéliser un travail mécanique** : le travail d'une force est $W = \vec{F}\cdot\vec{d}$.

---

## Méthode

**1. Repérer les coordonnées** de $\vec{u}$ et $\vec{v}$ (ou calculer le vecteur entre deux points).

**2. Appliquer la forme adaptée :**
- coordonnées connues : $x_u x_v + y_u y_v$ ;
- angle et longueurs connus : $|\vec{u}|\,|\vec{v}|\,\cos\theta$.

**3. Interpréter le signe** : positif, nul ou négatif donne directement l'allure de l'angle (aigu, droit, obtus).

**4. Pour un angle :** isoler $\cos\theta$ puis utiliser la fonction $\arccos$.

**5. Vérifier** : le produit scalaire de $\vec{u}$ par lui-même redonne $|\vec{u}|^2$ ; un produit scalaire nul correspond à un angle droit.

---

## Exemple 1 — Application directe

**Énoncé :** On donne $\vec{u}=(3,4)$ et $\vec{v}=(5,12)$. Calculer $\vec{u}\cdot\vec{v}$, $|\vec{u}|$, $|\vec{v}|$ et l'angle entre $\vec{u}$ et $\vec{v}$.

**Résolution :**
1. Produit scalaire : $\vec{u}\cdot\vec{v} = 3\times 5 + 4\times 12 = 15 + 48 = 63$.
2. Normes : $|\vec{u}| = \sqrt{3^2+4^2} = \sqrt{25} = 5$ et $|\vec{v}| = \sqrt{5^2+12^2} = \sqrt{169} = 13$.
3. Angle :
   $$\cos\theta = \frac{\vec{u}\cdot\vec{v}}{|\vec{u}|\,|\vec{v}|} = \frac{63}{5 \times 13} = \frac{63}{65} \approx 0{,}9692$$
   $$\theta = \arccos(0{,}9692) \approx 14{,}3°$$

**Vérification :** $\vec{u}\cdot\vec{u} = 3^2+4^2 = 25 = |\vec{u}|^2$ ✓ ; $\cos\theta \le 1$ ✓ ; l'angle est aigu car le produit scalaire est positif ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une grue tire une charge avec une force $\vec{F}=(200, 100)$ (en N) le long d'un déplacement horizontal $\vec{d}=(5, 0)$ (en m). Calculer le travail de la force.

**Résolution :**
- Modélisation : le travail est le produit scalaire $W = \vec{F}\cdot\vec{d}$.
- Calculs :
  $$W = 200 \times 5 + 100 \times 0 = 1000\ \text{J}$$
- Interprétation : seule la composante de la force **parallèle au déplacement** ($200$ N) produit un travail ; la composante verticale ($100$ N) ne travaille pas ici car le déplacement est horizontal.
- Vérification : le résultat est bien en joules (N·m) ; un travail de 1000 J pour 5 m à 200 N est cohérent avec la définition physique ✓.

**Conclusion :** le travail de la force est de 1000 J.

---

## Erreurs fréquentes

- **Sommer les produits en oubliant une coordonnée** : $x_u x_v + y_u y_v$, pas $x_u x_v + x_u y_v$...
- **Confondre produit scalaire et produit de normes** : $\vec{u}\cdot\vec{v} = |\vec{u}|\,|\vec{v}|\cos\theta$ et non $|\vec{u}|\,|\vec{v}|$.
- **Oublier le cosinus** dans la forme géométrique : sans $\cos\theta$, on calcule le produit des normes.
- **Croire que produit scalaire nul implique vecteur nul** : $\vec{u}\cdot\vec{v} = 0$ peut signifier vecteurs orthogonaux.
- **Utiliser la formule de l'angle sans vérifier $\cos\theta \le 1$** : une erreur de calcul donnerait un $\arccos$ sans solution.

---

## À retenir

- $\vec{u}\cdot\vec{v} = x_u x_v + y_u y_v = |\vec{u}|\,|\vec{v}|\,\cos\theta$.
- $|\vec{u}| = \sqrt{\vec{u}\cdot\vec{u}}$.
- $\vec{u} \perp \vec{v} \iff \vec{u}\cdot\vec{v} = 0$.
- Le signe du produit scalaire renseigne sur l'angle (aigu, droit, obtus).
- Le produit scalaire est commutatif : $\vec{u}\cdot\vec{v} = \vec{v}\cdot\vec{u}$.

---

## Référentiel officiel

* **UAA :** `6SUAA6`, `5SUAA6` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Géométrie vectorielle
* **Type :** Concept

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Produit scalaire](https://fr.wikipedia.org/wiki/Produit_scalaire)
* [Khan Academy — Vecteurs : produit scalaire](https://fr.khanacademy.org/math) (rechercher « produit scalaire »)
* [Maths et tiques — Produit scalaire](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Condition d'orthogonalité de vecteurs](orthogonality-condition-vectors.md)
- [Équation d'un plan](plane-equation.md)
- [Équation d'une droite de l'espace](line-equation-space.md)
- [Distance point-plan](distance-point-to-plane.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
