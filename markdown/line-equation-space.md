# Équation d'une droite de l'espace

## Objectif d'apprentissage

Établir la représentation paramétrique d'une droite de l'espace à partir d'un point et d'un vecteur directeur (ou de deux points), et déterminer si un point donné appartient à la droite.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Produit scalaire](dot-product.md)
- [Équation d'un plan](plane-equation.md)
- [Distance entre deux points](distance-two-points.md)
- [Propriétés des positions relatives dans l'espace](relative-positions-space.md)

---

## En bref

Une droite de l'espace est déterminée par un point $A$ et un vecteur directeur $\vec{d}\neq\vec{0}$. La représentation paramétrique donne les coordonnées d'un point courant de la droite en fonction d'un paramètre $t\in\mathbb R$ : c'est l'analogue 3D de la droite du plan, mais avec trois équations au lieu d'une.

---

## Définition

### Définition précise

Soit $A(x_A,y_A,z_A)$ un point et $\vec{d}=(d_1,d_2,d_3)$ un vecteur non nul de l'espace. La droite passant par $A$ et dirigée par $\vec{d}$ est l'ensemble des points $M(x,y,z)$ tels que $\overrightarrow{AM}=t\,\vec{d}$ pour un certain réel $t$.

> **Représentation paramétrique :**
>
> $$ \begin{cases} x = x_A + t\,d_1 \\ y = y_A + t\,d_2 \\ z = z_A + t\,d_3 \end{cases}, \qquad t\in\mathbb R $$

**Hypothèses :** $\vec{d}\neq\vec{0}$ (sinon l'ensemble serait réduit au point $A$) ; repère orthonormé.
**Conclusion :** chaque valeur de $t$ donne exactement un point de la droite, et tout point de la droite correspond à une valeur unique de $t$.
**Cas particulier :** si $d_1d_2d_3\neq 0$, on peut écrire la forme symétrique :

$$ \frac{x-x_A}{d_1} = \frac{y-y_A}{d_2} = \frac{z-z_A}{d_3} $$

---

## Pourquoi cette notion est-elle utile ?

- C'est l'outil de base de la géométrie analytique de l'espace : intersection droite-plan, positions relatives, calcul de distances.
- Le paramètre $t$ peut représenter le temps : une trajectoire rectiligne uniforme s'écrit naturellement $M(t)=A+t\vec{d}$.
- Avec [Équation d'un plan](plane-equation.md), elle permet de résoudre des systèmes pour localiser les intersections.
- En FWB, elle prolonge le travail de 4e (droite du plan, équations cartésiennes) vers l'espace de 6e.

---

## Méthode

1. **Identifier** un point $A$ de la droite et un vecteur directeur $\vec{d}$ (donné ou égal à $\overrightarrow{AB}$ si deux points $A,B$ sont connus).
2. **Écrire** les trois équations : $x=x_A+t d_1$, $y=y_A+t d_2$, $z=z_A+t d_3$.
3. **Vérifier l'appartenance** d'un point $M$ : isoler $t$ dans chacune des trois équations et contrôler que l'on trouve la même valeur.
4. **Passer** à la forme symétrique si $d_1d_2d_3\neq 0$, pour comparer des droites ou combiner avec un plan.

---

## Exemple 1 — Application directe

**Énoncé :** Donner une représentation paramétrique de la droite $d$ passant par $A(1,2,3)$ et de vecteur directeur $\vec{d}=(2,-1,4)$. Le point $B(5,0,11)$ appartient-il à $d$ ?

**Résolution :**

$\overrightarrow{AM}=(x-1,\ y-2,\ z-3)=t(2,-1,4)$, d'où

$$ \begin{cases} x = 1+2t \\ y = 2-t \\ z = 3+4t \end{cases}, \qquad t\in\mathbb R $$

Pour $B$ : $x=5 \Rightarrow 1+2t=5 \Rightarrow t=2$ ; $y=0 \Rightarrow 2-t=0 \Rightarrow t=2$ ; $z=11 \Rightarrow 3+4t=11 \Rightarrow t=2$. Les trois équations donnent la même valeur, donc $B\in d$.

**Vérification :** avec $t=2$, on retrouve $(1+4,\ 2-2,\ 3+8)=(5,0,11)=B$. Le résultat est cohérent.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un drone se déplace en ligne droite de $A(1,0,2)$ vers $B(3,4,5)$ (coordonnées en mètres). Donner la trajectoire sous forme paramétrique et vérifier que le point $M(5,8,8)$ se trouve sur cette trajectoire.

**Résolution :**

- Modélisation : $\vec{d}=\overrightarrow{AB}=B-A=(3-1,\ 4-0,\ 5-2)=(2,4,3)$.
- Calculs : $(x,y,z)=(1,0,2)+t(2,4,3)$, soit $x=1+2t$, $y=4t$, $z=2+3t$.
  Pour $M$ : $5=1+2t \Rightarrow t=2$ ; $8=4t \Rightarrow t=2$ ; $8=2+3t \Rightarrow t=2$.
- Vérification : la même valeur $t=2$ pour les trois coordonnées, donc $M$ est sur la trajectoire. Comme $B$ correspond à $t=1$, $M$ se trouve « après » $B$ (à $t=2$), toujours sur la même ligne droite.

---

## Erreurs fréquentes

- **Chercher une équation cartésienne unique** : contrairement au plan, une droite de l'espace exige deux équations cartésiennes (intersection de deux plans) ; la forme paramétrique évite ce piège.
- **Prendre un vecteur directeur nul** : $\vec{d}=\vec{0}$ décrit un point, pas une droite.
- **N'écrire que deux équations** : l'oubli d'une coordonnée rend la description incomplète.
- **Vérifier l'appartenance sur deux coordonnées seulement** : une droite de l'espace demande trois contrôles.
- **Utiliser la forme symétrique sans condition** : elle n'est valable que si $d_1d_2d_3\neq 0$ (aucune composante nulle).

---

## À retenir

- Représentation paramétrique : $\begin{cases} x = x_A+t d_1 \\ y = y_A+t d_2 \\ z = z_A+t d_3 \end{cases}$, avec $\vec{d}\neq\vec{0}$.
- Un point appartient à la droite si et seulement si les trois équations donnent la même valeur de $t$.
- Deux points suffisent : $\vec{d}=\overrightarrow{AB}$.
- L'outil se combine avec [Équation d'un plan](plane-equation.md) pour les intersections et les distances, comme [Distance point-plan](distance-point-to-plane.md).

---

## Référentiel officiel

* **UAA :** `6GUAA5`, `5SUAA7` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Géométrie dans l'espace
* **Type :** Équation

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Équation paramétrique](https://fr.wikipedia.org/wiki/Équation_paramétrique)
- [Khan Academy — Géométrie analytique dans l'espace](https://fr.khanacademy.org) (rechercher « représentation paramétrique d'une droite »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « représentation paramétrique d'une droite de l'espace »)

---

## Liens avec d'autres notions

- [Équation d'un plan](plane-equation.md)
- [Produit scalaire](dot-product.md)
- [Condition d'orthogonalité de vecteurs](orthogonality-condition-vectors.md)
- [Propriétés des positions relatives dans l'espace](relative-positions-space.md)
- [Distance point-plan](distance-point-to-plane.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
