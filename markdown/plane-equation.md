# Équation d'un plan

## Objectif d'apprentissage

Établir l'équation cartésienne d'un plan à partir d'un point et d'un vecteur normal (ou de trois points), vérifier si un point appartient à un plan, et relier l'équation au vecteur normal.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Produit scalaire](dot-product.md) (condition d'orthogonalité) ;
- [Condition d'orthogonalité de vecteurs](orthogonality-condition-vectors.md) ;
- [Équation d'une droite de l'espace](line-equation-space.md) (repère, coordonnées, paramétrage).

---

## En bref

Dans le plan, une droite a une équation cartésienne $ax+by+c=0$. Dans l'espace, l'analogue d'une droite est un **plan**, dont l'équation cartésienne est $ax+by+cz+d=0$ : les coefficients $(a,b,c)$ forment un vecteur normal au plan, c'est-à-dire un vecteur orthogonal à toute droite du plan.

$$ax + by + cz + d = 0 \quad \text{avec } \vec{n} = (a,b,c) \text{ normal au plan}$$

---

## Définition

### Définition précise

Soit $A(x_A,y_A,z_A)$ un point de l'espace et $\vec{n}=(a,b,c)$ un vecteur non nul. Le plan passant par $A$ et admettant $\vec{n}$ pour vecteur normal est l'ensemble des points $M(x,y,z)$ tels que $\overrightarrow{AM} \cdot \vec{n} = 0$.

> **Équation cartésienne du plan :**
> $$a(x - x_A) + b(y - y_A) + c(z - z_A) = 0$$
> soit, en développant : $ax + by + cz + d = 0$ avec $d = -a x_A - b y_A - c z_A$.

**Hypothèses :** $\vec{n} \neq \vec{0}$ ; les coefficients $a,b,c$ ne sont pas tous nuls.
**Conclusion :** l'équation d'un plan est déterminée à un facteur multiplicatif près (multiplier toute l'équation par un nombre non nul donne le même plan).
**Preuve (idée) :** $M$ appartient au plan ssi le vecteur $\overrightarrow{AM}$ est orthogonal au vecteur normal, ce que traduit l'annulation du produit scalaire ; réciproquement, tout point vérifiant l'équation est dans le plan.

---

## Pourquoi cette notion est-elle utile ?

- **Décrire un plan par un objet algébrique** : l'équation cartésienne permet de tester l'appartenance d'un point en une substitution.
- **Lire le vecteur normal directement** : $(a,b,c)$ donne la perpendicularité, utile pour la distance point-plan (voir [Distance point-plan](distance-point-to-plane.md)).
- **Étudier les positions relatives** : parallélisme et perpendicularité de plans se ramènent à des relations entre vecteurs normaux.
- **Modéliser l'espace** : murs, plans de coupe, trajectoires — l'équation d'un plan est l'outil de base de la géométrie analytique dans l'espace.

---

## Méthode

**1. Identifier les données** : un point $A$ et un vecteur normal $\vec{n}=(a,b,c)$ (ou trois points $A$, $B$, $C$ non alignés).

**2. Si on a trois points :** calculer un vecteur normal en utilisant deux vecteurs $\overrightarrow{AB}$ et $\overrightarrow{AC}$, puis chercher $(a,b,c)$ orthogonal aux deux (produit scalaire nul avec chacun).

**3. Écrire l'équation** : $a(x-x_A)+b(y-y_A)+c(z-z_A)=0$ puis développer en $ax+by+cz+d=0$.

**4. Vérifier** : substituer le point $A$ dans l'équation — on doit obtenir $0$ ; pour un plan défini par trois points, substituer les trois points.

---

## Exemple 1 — Application directe

**Énoncé :** Déterminer l'équation du plan passant par $A(1,2,-1)$ et de vecteur normal $\vec{n}=(2,-1,3)$.

**Résolution :**
1. Équation de départ : $2(x-1) + (-1)(y-2) + 3(z+1) = 0$.
2. Développement : $2x - 2 - y + 2 + 3z + 3 = 0$.
3. Simplification : $2x - y + 3z + 3 = 0$.

**Vérification :** substitution de $A$ : $2(1) - 2 + 3(-1) + 3 = 2 - 2 - 3 + 3 = 0$ ✓. Le vecteur $(2,-1,3)$ apparaît bien comme coefficients de l'équation ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Le plan $\alpha$ passe par les points $A(1,0,0)$, $B(0,1,0)$ et $C(0,0,1)$. Déterminer son équation cartésienne.

**Résolution :**
- Modélisation : on cherche un vecteur normal $\vec{n}=(a,b,c)$ orthogonal à $\overrightarrow{AB}$ et $\overrightarrow{AC}$.
- Calculs des vecteurs : $\overrightarrow{AB} = (-1,1,0)$ et $\overrightarrow{AC} = (-1,0,1)$.
- Conditions d'orthogonalité :
  $$\overrightarrow{AB}\cdot\vec{n} = 0 \iff -a + b = 0 \iff b = a$$
  $$\overrightarrow{AC}\cdot\vec{n} = 0 \iff -a + c = 0 \iff c = a$$
  En choisissant $a=1$ : $\vec{n} = (1,1,1)$.
- Équation : $1(x-1) + 1(y-0) + 1(z-0) = 0$, soit $x + y + z - 1 = 0$.
- Vérification : substitution des trois points : $A$ : $1+0+0-1=0$ ✓ ; $B$ : $0+1+0-1=0$ ✓ ; $C$ : $0+0+1-1=0$ ✓.

**Conclusion :** l'équation du plan est $x + y + z = 1$.

---

## Erreurs fréquentes

- **Oublier le point dans l'équation** : $a(x-x_A)+b(y-y_A)+c(z-z_A)=0$, pas $ax+by+cz=0$.
- **Confondre vecteur normal et vecteur directeur** : $\vec{n}=(a,b,c)$ est orthogonal au plan, il n'est pas dans le plan.
- **Utiliser un point qui n'appartient pas au plan** dans la vérification : seuls les points de départ doivent donner 0.
- **Choisir un vecteur normal nul** : le produit vectoriel ou les conditions d'orthogonalité avec deux vecteurs non colinéaires évitent ce cas.
- **Croire que multiplier l'équation change le plan** : $2x+2y+2z=2$ décrit le même plan que $x+y+z=1$.

---

## À retenir

- Équation cartésienne : $ax+by+cz+d=0$ ; le plan est unique à un facteur près.
- $\vec{n} = (a,b,c)$ est un vecteur normal au plan.
- $M \in$ plan $\iff$ substitution de $(x_M,y_M,z_M)$ donne 0.
- Trois points non alignés déterminent un plan : on trouve le normal par deux conditions d'orthogonalité.
- Un plan et une droite de l'espace ne sont pas les mêmes objets : la droite a une représentation paramétrique, le plan une équation.

---

## Référentiel officiel

* **UAA :** `6GUAA5`, `5SUAA7` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Géométrie dans l'espace
* **Type :** Équation

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Plan (mathématiques)](https://fr.wikipedia.org/wiki/Plan_(math%C3%A9matiques))
* [Khan Academy — Géométrie analytique dans l'espace](https://fr.khanacademy.org/math) (rechercher « équation d'un plan »)
* [Maths et tiques — Géométrie dans l'espace](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Équation d'une droite de l'espace](line-equation-space.md)
- [Produit scalaire](dot-product.md)
- [Condition d'orthogonalité de vecteurs](orthogonality-condition-vectors.md)
- [Distance point-plan](distance-point-to-plane.md)
- [Propriétés des positions relatives dans l'espace](relative-positions-space.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
