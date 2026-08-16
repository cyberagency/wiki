# Théorème des sinus / Loi des sinus

## Objectif d'apprentissage

Énoncer le théorème des sinus, l'utiliser pour calculer un côté ou un angle d'un triangle quelconque lorsque l'on connaît deux angles et un côté (ou deux côtés et un angle), et reconnaître le cas ambigu qui peut donner deux solutions.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Définition du sinus](sine-definition.md)
- [Formule aire triangle avec sinus](triangle-area-sine-formula.md)
- [Relation fondamentale trigonométrie](fundamental-trig-identity.md)

---

## En bref

Dans tout triangle, les longueurs des côtés sont proportionnelles aux sinus des angles opposés :
$$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} $$
avec $a$ opposé à $A$, $b$ opposé à $B$, $c$ opposé à $C$. C'est l'outil pour « trianguler » : avec deux angles et un côté, on retrouve tout le reste du triangle.

---

## Définition

### Définition précise

Soit un triangle $ABC$, de côtés $a = BC$ (opposé à $A$), $b = AC$ (opposé à $B$), $c = AB$ (opposé à $C$).

> **Théorème des sinus :**
>
> $$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} $$

**Hypothèses :** $ABC$ est un triangle quelconque (aucun angle droit requis). Les angles sont non nuls, donc tous les sinus sont non nuls et les quotients sont définis.

**Conclusion :** le rapport commun $\dfrac{a}{\sin A}$ vaut le diamètre $2R$ du cercle circonscrit au triangle.

**Preuve (idée) :** la hauteur issue de $C$ a pour longueur $h = b\sin A = a\sin B$ (application de la définition du sinus dans les deux triangles rectangles formés). En divisant par $\sin A\sin B$, on obtient $\dfrac{a}{\sin A} = \dfrac{b}{\sin B}$ ; le même raisonnement avec une autre hauteur donne le troisième rapport.

---

## Pourquoi cette notion est-elle utile ?

- **Résoudre un triangle quelconque** : avec les rapports trigonométriques du triangle rectangle, on ne pouvait traiter que les angles droits ; la loi des sinus ouvre tous les triangles.
- **Triangulation et navigation** : mesurer deux angles depuis deux points éloignés donne la distance à un objet inaccessible (bateau, sommet).
- **Applications topographiques** : calcul de distances entre points non directement mesurables (across a river, entre deux rives).
- **Prérequis de l'étude des fonctions trigonométriques** : la loi des sinus se généralise au cercle circonscrit et se relie à la périodicité.

---

## Méthode

**1. Repérer** dans le triangle les côtés et leurs angles opposés : $a$ face à $A$, etc.

**2. Écrire la chaîne d'égalités** $\dfrac{a}{\sin A} = \dfrac{b}{\sin B} = \dfrac{c}{\sin C}$.

**3. Sélectionner les deux rapports utiles** : ceux qui contiennent les trois quantités connues et l'inconnue (deux angles et un côté, ou deux côtés et un angle).

**4. Résoudre par produit en croix** : $b = a \cdot \dfrac{\sin B}{\sin A}$ ou $\sin B = \dfrac{b\sin A}{a}$.

**5. Attention au cas ambigu** : si l'inconnue est un angle et que l'on connaît deux côtés et l'angle opposé à l'un d'eux, deux angles peuvent convenir ($B$ ou $180° - B$) ; vérifier la somme des angles.

**6. Vérifier** : la somme des trois angles vaut $180°$ et le plus grand côté est opposé au plus grand angle.

---

## Exemple 1 — Application directe

**Énoncé :** Dans le triangle $ABC$, on connaît $A = 30°$, $B = 45°$ et le côté $a = 5$ cm (opposé à $A$). Calculer le côté $b$.

**Résolution :**
1. Troisième angle : $C = 180° - 30° - 45° = 105°$ (utile pour vérifier, pas nécessaire ici).
2. Chaîne des sinus : $\dfrac{a}{\sin A} = \dfrac{b}{\sin B}$.
3. Produit en croix : $b = a \cdot \dfrac{\sin B}{\sin A} = 5 \cdot \dfrac{\sin 45°}{\sin 30°}$.
4. Valeurs remarquables : $\sin 45° = \dfrac{\sqrt2}{2}$, $\sin 30° = \dfrac12$, donc
   $$ b = 5 \cdot \frac{\sqrt2/2}{1/2} = 5\sqrt2 \approx 7{,}07\ \text{cm} $$

**Vérification :** le rapport commun $\dfrac{5}{\sin 30°} = 10$ et $\dfrac{7{,}07}{\sin 45°} \approx \dfrac{7{,}07}{0{,}707} = 10$ ✓. Côté $b$ opposé à un angle de $45°$ plus grand que $A = 30°$, donc $b > a$ : 7,07 > 5 ✓, conforme à la règle « grand angle → grand côté ».

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Pour mesurer la distance d'un point $C$ de la côte à un bateau, on place deux observateurs $A$ et $B$ sur la rive, distants de 200 m. Ils mesurent $\widehat{A} = 70°$ et $\widehat{B} = 50°$. À quelle distance du point $A$ se trouve le bateau $C$ ?

**Résolution :**
- Modélisation : $A$, $B$, $C$ forment un triangle ; $c = AB = 200$ m est opposé à l'angle $C$, et $b = AC$ (cherché) est opposé à $B$.
- Calculs :
  $$ C = 180° - 70° - 50° = 60° $$
  $$ \frac{b}{\sin 50°} = \frac{c}{\sin C} \iff b = 200 \cdot \frac{\sin 50°}{\sin 60°} $$
  Avec $\sin 50° \approx 0{,}766$ et $\sin 60° \approx 0{,}866$ :
  $$ b \approx 200 \times \frac{0{,}766}{0{,}866} \approx 200 \times 0{,}884 \approx 177\ \text{m} $$
- Vérification : $A = 70°$ est le plus grand angle, donc $a = BC$ (opposé à $A$) doit être le plus long côté : $a = 200 \cdot \dfrac{\sin 70°}{\sin 60°} \approx 200 \times 1{,}085 \approx 217$ m, et $AC \approx 177$ m < 217 m ✓. La distance entre le point d'observation et le bateau est cohérente avec les angles mesurés.

**Conclusion :** le bateau est à environ 177 m de l'observateur $A$.

---

## Erreurs fréquentes

- **Associer côté et angle dans le désordre** : $a$ est le côté opposé à $A$ ; mettre $b$ face à $A$ fausse tout le calcul.
- **Confondre loi des sinus et loi des cosinus** : la loi des sinus met chaque côté en rapport avec le sinus de l'angle opposé ; la [loi des cosinus](law-of-cosines.md) met en jeu des carrés et un cosinus.
- **Oublier que $\sin x = \sin(180° - x)$** : deux angles peuvent partager le même sinus ; sans vérification, on peut choisir le mauvais angle (cas ambigu).
- **Ne pas vérifier la somme des angles** : un triangle dont les angles donnent plus ou moins de $180°$ est impossible.
- **Utiliser des degrés et des radians mélangés** : $\sin 50$ en mode radian ≈ $-0{,}26$, pas $0{,}766$ ; vérifier le mode.

---

## À retenir

- $\dfrac{a}{\sin A} = \dfrac{b}{\sin B} = \dfrac{c}{\sin C}$ dans tout triangle.
- Utilisation : deux angles + un côté $\to$ côté ; deux côtés + angle opposé $\to$ angle (avec le cas ambigu à vérifier).
- Le rapport commun vaut $2R$ (diamètre du cercle circonscrit).
- Vérifier toujours : somme des angles $= 180°$, grand angle $\to$ grand côté.
- La [formule d'aire avec sinus](triangle-area-sine-formula.md) en est une application directe.

---

## Référentiel officiel

* **UAA :** `4UAA3`
* **Année :** 4e
* **Domaine :** Trigonométrie
* **Type :** Théorème

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Loi des sinus](https://fr.wikipedia.org/wiki/Loi_des_sinus)
* [Khan Academy — Trigonométrie dans les triangles quelconques](https://fr.khanacademy.org/math/geometrie) (rechercher « loi des sinus »)
* [Maths et tiques — Relations trigonométriques dans le triangle quelconque](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Définition du sinus](sine-definition.md)
- [Théorème des cosinus / Loi des cosinus](law-of-cosines.md)
- [Formule aire triangle avec sinus](triangle-area-sine-formula.md)
- [Identités trigonométriques](trigonometric-identities.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
