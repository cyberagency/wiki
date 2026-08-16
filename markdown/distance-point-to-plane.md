# Distance point-plan

## Objectif d'apprentissage

Calculer la distance d'un point à un plan connaissant l'équation cartésienne du plan et les coordonnées du point, et interpréter le résultat dans une situation géométrique ou concrète.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Équation d'un plan](plane-equation.md)
- [Produit scalaire](dot-product.md)
- [Distance entre deux points](distance-two-points.md)

---

## En bref

La distance d'un point $P$ à un plan $\alpha$ est la plus courte distance entre $P$ et un point du plan : c'est la longueur du segment perpendiculaire mené de $P$ au plan. Si le plan a pour équation $ax+by+cz+d=0$, une formule simple donne cette distance à partir du vecteur normal $(a,b,c)$.

---

## Définition

### Définition précise

Soit le plan $\alpha$ d'équation $ax+by+cz+d=0$, avec $(a,b,c)\neq(0,0,0)$, et le point $P(x_P,y_P,z_P)$.

> **Distance de $P$ au plan $\alpha$ :**
>
> $$ \text{dist}(P,\alpha)=\frac{\left|a\,x_P+b\,y_P+c\,z_P+d\right|}{\sqrt{a^2+b^2+c^2}} $$

**Hypothèses :** l'équation du plan est écrite sous la forme cartésienne $ax+by+cz+d=0$ ; $a^2+b^2+c^2\neq 0$.
**Conclusion :** le résultat est un réel positif ou nul ; il vaut $0$ si et seulement si $P$ appartient au plan.
**Preuve (idée) :** le projeté orthogonal $H$ de $P$ sur $\alpha$ vérifie $\overrightarrow{PH}=\lambda\,\vec{n}$ avec $\vec{n}=(a,b,c)$. En traduisant $H\in\alpha$, on obtient $\lambda=-\dfrac{a\,x_P+b\,y_P+c\,z_P+d}{a^2+b^2+c^2}$, puis $\text{dist}(P,\alpha)=|\lambda|\,\lVert\vec{n}\rVert$, ce qui donne la formule.

---

## Pourquoi cette notion est-elle utile ?

- Elle généralise à l'espace la distance d'un point à une droite du plan.
- Elle fournit la hauteur d'un tétraèdre (distance d'un sommet au plan de la base), donc un chemin vers les volumes.
- Elle modélise des situations concrètes : jeu entre une surface plane et un objet, contrôle d'épaisseur, architecture.
- En FWB, elle complète la géométrie analytique de l'espace entamée avec [Équation d'un plan](plane-equation.md) et [Équation d'une droite de l'espace](line-equation-space.md).

---

## Méthode

1. **Mettre** l'équation du plan sous la forme $ax+by+cz+d=0$ (tous les termes regroupés à gauche).
2. **Identifier** les coefficients $a$, $b$, $c$, $d$ et les coordonnées $(x_P,y_P,z_P)$.
3. **Calculer** le numérateur : remplacer $(x,y,z)$ par $(x_P,y_P,z_P)$, puis prendre la valeur absolue.
4. **Calculer** le dénominateur $\sqrt{a^2+b^2+c^2}$.
5. **Diviser** et interpréter : un résultat nul signifie que le point est dans le plan.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer la distance du point $P(1,2,-1)$ au plan $\alpha: 2x-y+2z+3=0$.

**Résolution :**

Valeur de l'équation en $P$ : $2(1)-(2)+2(-1)+3=2-2-2+3=1$, d'où $|1|=1$.

Dénominateur : $\sqrt{2^2+(-1)^2+2^2}=\sqrt{4+1+4}=\sqrt{9}=3$.

$$ \text{dist}(P,\alpha)=\frac{1}{3} $$

**Vérification :** la valeur de l'équation en $P$ est petite (1) et la norme du vecteur normal est 3, donc $\frac13$ est un ordre de grandeur cohérent. Si $P$ était dans le plan, le numérateur serait nul.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Dans un entrepôt (repère orthonormé en mètres), le toit est modélisé par le plan $3x-4y+12z-8=0$. Un capteur est placé en $P(4,-2,1)$. Quelle est la distance minimale entre le capteur et le toit ?

**Résolution :**

- Modélisation : on cherche $\text{dist}(P,\alpha)$.
- Calculs : $3(4)-4(-2)+12(1)-8=12+8+12-8=24$.
  $\sqrt{3^2+(-4)^2+12^2}=\sqrt{9+16+144}=\sqrt{169}=13$.
  $\text{dist}(P,\alpha)=\dfrac{24}{13}\approx 1{,}85$ m.
- Vérification : le projeté orthogonal de $P$ est $H\!\left(\frac{604}{169},-\frac{242}{169},-\frac{119}{169}\right)$, qui vérifie bien $3x-4y+12z-8=0$, et $PH=\frac{24}{13}$ m. Un résultat d'environ 1,85 m est plausible dans une pièce de quelques mètres.

---

## Erreurs fréquentes

- **Oublier la valeur absolue** : la distance est toujours positive ; sans elle, le numérateur peut être négatif.
- **Confondre vecteur normal et point** : les coefficients $a,b,c$ viennent de l'équation du plan, pas des coordonnées de $P$.
- **Diviser par autre chose que $\sqrt{a^2+b^2+c^2}$** : le dénominateur est la norme du vecteur normal.
- **Utiliser une équation non regroupée** : multiplier l'équation du plan par une constante ne change pas le plan mais change la valeur de $d$ ; il faut d'abord la forme $ax+by+cz+d=0$.
- **Confondre avec la distance d'un point à une droite** (qui utilise un point et un vecteur directeur de la droite, pas un vecteur normal).
- **Utiliser un repère non orthonormé** : la formule repose sur la norme euclidienne, donc sur un repère orthonormé.

---

## À retenir

- Formule : $\text{dist}(P,\alpha)=\dfrac{|a\,x_P+b\,y_P+c\,z_P+d|}{\sqrt{a^2+b^2+c^2}}$.
- La distance vaut $0$ si et seulement si $P\in\alpha$.
- Toujours prendre la valeur absolue du numérateur.
- La distance sert de hauteur dans les volumes et se combine avec [Équation d'une droite de l'espace](line-equation-space.md) pour les distances entre éléments de l'espace.
- Le résultat s'exprime dans l'unité du repère (m, cm, ...).

---

## Référentiel officiel

* **UAA :** `6GUAA5`, `5SUAA7` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Géométrie dans l'espace
* **Type :** Formule

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Distance d'un point à un plan](https://fr.wikipedia.org/wiki/Distance_d%27un_point_%C3%A0_un_plan)
- [Khan Academy — Géométrie analytique dans l'espace](https://fr.khanacademy.org) (rechercher « distance d'un point à un plan »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « distance d'un point à un plan »)

---

## Liens avec d'autres notions

- [Équation d'un plan](plane-equation.md)
- [Produit scalaire](dot-product.md)
- [Condition d'orthogonalité de vecteurs](orthogonality-condition-vectors.md)
- [Équation d'une droite de l'espace](line-equation-space.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
