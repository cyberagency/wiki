# Théorème des cosinus / Loi des cosinus

## Objectif d'apprentissage

Énoncer le théorème des cosinus (Pythagore généralisé), l'utiliser pour calculer un côté connaissant deux côtés et l'angle compris, et pour calculer un angle connaissant les trois côtés, en particulier pour les triangles non rectangles.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Définition du cosinus](cosine-definition.md)
- [Relation fondamentale trigonométrie](fundamental-trig-identity.md)

---

## En bref

Dans tout triangle $ABC$,
$$ a^2 = b^2 + c^2 - 2bc\cos A $$
où $a$ est le côté opposé à l'angle $A$. Quand l'angle $A$ est droit, $\cos 90° = 0$ et l'on retrouve exactement le théorème de Pythagore : la loi des cosinus est son extension aux triangles quelconques.

---

## Définition

### Définition précise

Soit un triangle $ABC$, de côtés $a = BC$ (opposé à $A$), $b = AC$, $c = AB$.

> **Théorème des cosinus :**
>
> $$ a^2 = b^2 + c^2 - 2bc\cos A $$
>
> et par permutation des lettres : $b^2 = a^2 + c^2 - 2ac\cos B$ ; $c^2 = a^2 + b^2 - 2ab\cos C$.

**Hypothèses :** $ABC$ est un triangle quelconque ; les longueurs sont dans la même unité.

**Conclusion :** connaissant deux côtés et l'angle compris, on calcule le troisième côté ; en isolant $\cos A$, on calcule un angle connaissant les trois côtés :
$$ \cos A = \frac{b^2 + c^2 - a^2}{2bc} $$

**Preuve (idée) :** on projette le point $C$ sur la droite $AB$ (pied de la hauteur). Le théorème de Pythagore dans les deux triangles rectangles formés donne $a^2 = (c - b\cos A)^2 + (b\sin A)^2$ ; en développant et en utilisant $\sin^2 A + \cos^2 A = 1$, on obtient la formule.

---

## Pourquoi cette notion est-elle utile ?

- **Troisième côté avec deux côtés et un angle** : la loi des sinus exigeait un angle opposé connu ; ici un seul angle (compris) suffit.
- **Angle avec trois côtés** : on peut mesurer les trois côtés d'un terrain et retrouver n'importe quel angle — la méthode des géomètres.
- **Pythagore généralisé** : quand le triangle est rectangle, la formule « retombe » sur Pythagore, ce qui donne un outil de vérification.
- **Applications réelles** : triangulation GPS, calcul de distances entre bâtiments, résolution de triangles en topographie.

---

## Méthode

**1. Repérer** le côté cherché $a$ et l'angle opposé $A$ qui lui correspond.

**2. Identifier les deux autres côtés** $b$ et $c$ (ceux qui entourent l'angle $A$).

**3. Appliquer** $a^2 = b^2 + c^2 - 2bc\cos A$, puis $a = \sqrt{b^2 + c^2 - 2bc\cos A}$.

**4. Pour un angle** : appliquer $\cos A = \dfrac{b^2 + c^2 - a^2}{2bc}$ puis $A = \arccos\left(\dfrac{b^2 + c^2 - a^2}{2bc}\right)$.

**5. Vérifier** : dans un triangle, le côté calculé doit être plus court que la somme des deux autres et plus long que leur différence ; pour un angle, la somme des trois angles doit valoir $180°$.

---

## Exemple 1 — Application directe

**Énoncé :** Dans le triangle $ABC$, on connaît $b = 7$ cm, $c = 8$ cm et l'angle compris $A = 60°$. Calculer le côté $a$.

**Résolution :**
1. $a^2 = b^2 + c^2 - 2bc\cos A$.
2. $a^2 = 7^2 + 8^2 - 2 \times 7 \times 8 \times \cos 60°$.
3. Avec $\cos 60° = \dfrac12$ : $a^2 = 49 + 64 - 2 \times 7 \times 8 \times \dfrac12 = 113 - 56 = 57$.
4. $a = \sqrt{57} \approx 7{,}55\ \text{cm}$.

**Vérification :** $|8-7| = 1 < a \approx 7{,}55 < 15 = 7+8$ ✓ : le côté vérifie l'inégalité triangulaire. Et si l'angle était droit, $a^2 = 49+64 = 113$, $a \approx 10{,}6$ ; avec un angle de $60°$ (plus petit), le côté opposé est plus court : 7,55 < 10,6, cohérent.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un terrain triangulaire a deux côtés de 150 m et 200 m qui forment un angle de $35°$. Quelle est la longueur du troisième côté ?

**Résolution :**
- Modélisation : $b = 150$ m, $c = 200$ m, angle compris $A = 35°$ ; on cherche le côté opposé $a$.
- Calculs :
  $$ a^2 = 150^2 + 200^2 - 2 \times 150 \times 200 \times \cos 35° $$
  $$ a^2 = 22\,500 + 40\,000 - 60\,000 \times 0{,}819 \approx 62\,500 - 49\,152 = 13\,348 $$
  $$ a \approx \sqrt{13\,348} \approx 115{,}5\ \text{m} $$
- Vérification : $|200-150| = 50 < a \approx 115{,}5 < 350 = 150+200$ ✓. Avec $\cos 35° \approx 0{,}819$ : $60\,000 \times 0{,}819 \approx 49\,152$ ; le calcul inverse redonne bien $115{,}5^2 + 49\,152 \approx 62\,500$, ce qui confirme la formule.

**Conclusion :** le troisième côté mesure environ 115,5 m.

---

## Erreurs fréquentes

- **Signe du terme $-2bc\cos A$** : la loi des cosinus soustrait $2bc\cos A$, elle ne l'ajoute jamais ; ajouter donnerait une longueur trop grande.
- **Confondre avec Pythagore** : oublier le terme $-2bc\cos A$ (en posant $a^2 = b^2 + c^2$) ne marche que si $A = 90°$.
- **Mettre la mauvaise paire de côtés autour de l'angle** : dans $a^2 = b^2 + c^2 - 2bc\cos A$, les côtés $b$ et $c$ sont ceux qui entourent l'angle $A$, pas n'importe quels côtés.
- **Utiliser un angle non compris** : la formule demande l'angle entre les deux côtés connus ; si l'angle donné est opposé à l'un des côtés connus, c'est la [loi des sinus](law-of-sines.md) qu'il faut.
- **Oublier la racine carrée** pour un côté, ou l'$\arccos$ pour un angle.

---

## À retenir

- $a^2 = b^2 + c^2 - 2bc\cos A$ ; si $A = 90°$, $\cos A = 0$ et on retrouve Pythagore.
- Angle : $\cos A = \dfrac{b^2 + c^2 - a^2}{2bc}$.
- Usage : deux côtés + angle compris $\to$ côté ; trois côtés $\to$ angle.
- Vérifier l'inégalité triangulaire sur le côté calculé.
- Avec la [loi des sinus](law-of-sines.md), elle permet de résoudre n'importe quel triangle.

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

* [Wikipédia — Loi des cosinus](https://fr.wikipedia.org/wiki/Loi_des_cosinus)
* [Khan Academy — Trigonométrie dans les triangles quelconques](https://fr.khanacademy.org/math/geometrie) (rechercher « loi des cosinus »)
* [Maths et tiques — Relations trigonométriques dans le triangle quelconque](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Définition du cosinus](cosine-definition.md)
- [Théorème des sinus / Loi des sinus](law-of-sines.md)
- [Distance entre deux points](distance-two-points.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
