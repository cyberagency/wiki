# Condition de perpendicularité

## Objectif d'apprentissage

Énoncer et utiliser la condition de perpendicularité de deux droites en géométrie analytique : deux droites non verticales sont perpendiculaires si et seulement si le produit de leurs pentes vaut $-1$, et déterminer ainsi des droites perpendiculaires à partir de points ou d'équations.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Formule de la pente](slope-formula.md)
- [Condition de parallélisme](parallelism-condition.md)

---

## En bref

Dans un repère orthonormé, deux droites non verticales de pentes $m_1$ et $m_2$ sont perpendiculaires si et seulement si
$$ d_1 \perp d_2 \iff m_1 \cdot m_2 = -1 $$
Autrement dit, leurs pentes sont des inverses opposés : $m_2 = -\dfrac{1}{m_1}$. Une droite horizontale ($m=0$) et une droite verticale sont toujours perpendiculaires. C'est la traduction analytique de l'angle droit.

---

## Définition

### Définition précise

Soient $d_1$ et $d_2$ deux droites non verticales du plan, d'équations réduites $y = m_1 x + p_1$ et $y = m_2 x + p_2$.

> **Condition de perpendicularité :**
>
> $$ d_1 \perp d_2 \iff m_1 \cdot m_2 = -1 $$

**Hypothèses :** repère orthonormé ; les deux droites ne sont pas verticales (cas particulier : une droite horizontale et une droite verticale sont perpendiculaires).

**Conclusion :** si $m_1 \cdot m_2 = -1$, les droites sont perpendiculaires (elles se coupent sous un angle de $90°$).

**Preuve (idée) :** on place l'intersection à l'origine et on note $\theta_1$, $\theta_2$ les angles que font les droites avec l'axe des abscisses : $m_1 = \tan\theta_1$, $m_2 = \tan\theta_2$. Les droites sont perpendiculaires ssi $\theta_2 = \theta_1 + 90°$, soit $\tan\theta_2 = -\dfrac{1}{\tan\theta_1}$ (relation entre tangentes d'angles complémentaires).

---

## Pourquoi cette notion est-elle utile ?

- **Prouver un angle droit sans équerre** : deux segments dont les pentes se multiplient en $-1$ sont perpendiculaires.
- **Écrire la perpendiculaire à une droite** : la perpendiculaire à $y = 3x + 1$ a pour pente $-\dfrac{1}{3}$ ; on n'a qu'à ajuster l'ordonnée à l'origine.
- **Constructions et figures** : hauteurs d'un triangle, médiatrices, rectangle, carré — se démontrent par perpendicularité.
- **Vie réelle** : vérifier qu'un mur est d'équerre par rapport au sol ou qu'une charpente est correcte.

---

## Méthode

**1. Mettre chaque droite sous forme réduite** $y = mx + p$ (isoler $y$).

**2. Lire les pentes** $m_1$ et $m_2$ ; vérifier qu'aucune droite n'est verticale.

**3. Calculer le produit** $m_1 \cdot m_2$.

**4. Conclure** : produit égal à $-1$ $\iff$ droites perpendiculaires.

**5. En pratique, pour tracer ou écrire la perpendiculaire** : remplacer $m_1$ par $m_2 = -\dfrac{1}{m_1}$.

---

## Exemple 1 — Application directe

**Énoncé :** Les droites $d_1$ passant par $A(1;1)$ et $B(3;5)$, et $d_2$ passant par $C(4;0)$ et $D(6;-1)$, sont-elles perpendiculaires ?

**Résolution :**
1. Pente de $d_1$ : $m_1 = \dfrac{5-1}{3-1} = \dfrac{4}{2} = 2$.
2. Pente de $d_2$ : $m_2 = \dfrac{-1-0}{6-4} = \dfrac{-1}{2} = -\dfrac{1}{2}$.
3. Produit : $m_1 \cdot m_2 = 2 \times \left(-\dfrac{1}{2}\right) = -1$.

**Vérification :** les pentes $2$ et $-\dfrac12$ sont bien des inverses opposés ($-\dfrac1{2} = -\dfrac{1}{m_1}$) ✓. En traçant, la droite de pente $-\frac12$ descend de 1 quand $x$ augmente de 2, exactement le profil opposé à une montée de 2 pour 1 : les deux droites forment un angle droit.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Sur le plan d'une maison, un mur va du point $P(2;1)$ au point $Q(6;3)$ (unités : mètres). Un second mur doit partir de $R(1;5)$ et arriver en $S(2;3)$. Les deux murs sont-ils perpendiculaires ?

**Résolution :**
- Modélisation : on calcule la pente de chaque mur ; les murs sont perpendiculaires si le produit des pentes vaut $-1$.
- Calculs :
  $$ m_{PQ} = \frac{3-1}{6-2} = \frac{2}{4} = \frac{1}{2} $$
  $$ m_{RS} = \frac{3-5}{2-1} = \frac{-2}{1} = -2 $$
  $$ m_{PQ} \cdot m_{RS} = \frac{1}{2} \times (-2) = -1 $$
- Vérification : $-2$ est bien l'inverse opposé de $\frac12$ ✓. Le produit est exactement $-1$, donc l'angle entre les deux murs est droit ; à l'échelle du plan, un mur qui monte d'un mètre tous les deux mètres et un mur qui descend de deux mètres par mètre ne peuvent se rencontrer qu'à angle droit.

**Conclusion :** les deux murs sont perpendiculaires.

---

## Erreurs fréquentes

- **Confondre perpendicularité et parallélisme** : perpendiculaires = produit $-1$, parallèles = pentes égales. Les deux conditions ne doivent pas être mélangées.
- **Oublier le signe de l'inverse** : la perpendiculaire à $m=2$ a pour pente $-\frac12$, pas $\frac12$. L'inverse seul ne suffit pas, il faut l'inverse opposé.
- **Croire que $-m$ est perpendiculaire** : $m=2$ et $m'=-2$ ont un produit de $-4 \neq -1$ ; elles sont symétriques par rapport à l'axe horizontal, pas perpendiculaires.
- **Appliquer la formule à une droite verticale** : la perpendiculaire à une droite verticale est horizontale ($m=0$) ; on ne peut pas écrire $-\frac1{\text{inexistant}}$.
- **Oublier le repère orthonormé** : dans un repère où les axes n'ont pas la même échelle, l'angle droit n'est pas préservé et la condition sur les pentes devient fausse.

---

## À retenir

- $d_1 \perp d_2 \iff m_1 \cdot m_2 = -1$, soit $m_2 = -\dfrac{1}{m_1}$.
- La perpendiculaire à $y = mx+p$ a pour pente $-\dfrac{1}{m}$.
- Cas particuliers : horizontale ⊥ verticale ; une droite verticale n'a pas de pente.
- Comparer avec [Condition de parallélisme](parallelism-condition.md) ($m_1 = m_2$) pour ne pas confondre les deux conditions.

---

## Référentiel officiel

* **UAA :** `4UAA6`
* **Année :** 4e
* **Domaine :** Géométrie analytique
* **Type :** Condition

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Fonction affine](https://fr.wikipedia.org/wiki/Fonction_affine)
* [Khan Academy — Droites et équations affines](https://fr.khanacademy.org/math/algebre) (rechercher « droites perpendiculaires »)
* [Maths et tiques — Droites perpendiculaires](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Formule de la pente](slope-formula.md)
- [Condition de parallélisme](parallelism-condition.md)
- [Théorème de Pythagore](pythagorean-theorem.md)
- [Relations métriques du triangle rectangle](metric-relations-right-triangle.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
