# Définition du sinus

## Objectif d'apprentissage

Définir le sinus d'un angle aigu dans un triangle rectangle et l'étendre à tout angle par le cercle trigonométrique, calculer des longueurs ou des angles en résolvant $\sin \alpha = \dfrac{\text{côté opposé}}{\text{hypoténuse}}$, et connaître les valeurs remarquables.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## En bref

Dans un triangle rectangle, le sinus d'un angle aigu est le rapport entre le côté opposé à cet angle et l'hypoténuse :
$$ \sin \alpha = \frac{\text{côté opposé}}{\text{hypoténuse}} $$
Sur le cercle trigonométrique, $\sin x$ est l'ordonnée du point obtenu après une rotation d'angle $x$. C'est la notion qui permet de relier un angle à une longueur : on passe de l'un à l'autre avec une seule multiplication ou division.

---

## Définition

### Définition précise

**Dans le triangle rectangle :** soit $ABC$ rectangle en $C$, et $\alpha$ un angle aigu. Le sinus de $\alpha$ est le rapport de la longueur du côté opposé à $\alpha$ sur la longueur de l'hypoténuse :
$$ \sin \alpha = \frac{AC}{AB} = \frac{\text{côté opposé}}{\text{hypoténuse}} $$
si $\alpha$ est l'angle en $B$ (côté opposé $AC$).

**Sur le cercle trigonométrique :** dans un repère orthonormé, soit $M$ le point du cercle unité tel que la mesure de l'angle orienté entre l'axe des abscisses et $[OM)$ vaut $x$ (en radians). Alors
$$ \sin x = \text{ordonnée de } M $$

**Hypothèses :** triangle rectangle pour la première définition ; angle exprimé en radians ou en degrés (cohérence à garder) pour la seconde.

**Conclusion :** $\sin x$ est toujours compris entre $-1$ et $1$ ; dans un triangle rectangle, $0 < \sin\alpha < 1$ pour un angle aigu.

**Valeurs remarquables :** $\sin 0 = 0$, $\sin 30° = \frac12$, $\sin 45° = \frac{\sqrt2}{2}$, $\sin 60° = \frac{\sqrt3}{2}$, $\sin 90° = 1$.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer une hauteur sans la mesurer** : au sol, on mesure un angle et une distance, puis le sinus donne la hauteur inaccessible (arbre, bâtiment, colline).
- **Décomposer une force** : en sciences, la composante verticale d'une force oblique fait intervenir $\sin$.
- **Fondement des autres notions trigonométriques** : la tangente, le cercle trigonométrique, la [Loi des sinus](law-of-sines.md) et la formule d'aire avec sinus reposent dessus.
- **Étendre la trigonométrie à tous les angles** : le cercle unité transforme $\sin$ en fonction définie sur tout $\mathbb R$, étudiée ensuite comme fonction de référence.

---

## Méthode

**1. Repérer le triangle rectangle** et identifier l'hypoténuse (le côté opposé à l'angle droit).

**2. Situer l'angle** $\alpha$ et nommer le côté opposé (le côté qui ne touche pas l'angle $\alpha$).

**3. Appliquer** $\sin \alpha = \dfrac{\text{côté opposé}}{\text{hypoténuse}}$ et résoudre :
- longueur cherchée $=$ côté opposé : côté $= \sin\alpha \times$ hypoténuse ;
- longueur cherchée $=$ hypoténuse : hypoténuse $= \dfrac{\text{côté opposé}}{\sin\alpha}$ ;
- angle cherché : $\alpha = \arcsin\left(\dfrac{\text{côté opposé}}{\text{hypoténuse}}\right)$ (touche $\sin^{-1}$ de la calculatrice).

**4. Vérifier** : le sinus est dans $[0,1]$ pour un angle aigu ; une hauteur doit être plus courte que l'hypoténuse (segment oblique).

---

## Exemple 1 — Application directe

**Énoncé :** Le triangle $ABC$ est rectangle en $C$, avec $AC = 8$ cm (côté opposé à l'angle $B$) et $AB = 10$ cm (hypoténuse). Calculer $\sin B$.

**Résolution :**
1. Angle en $B$ : côté opposé $AC = 8$, hypoténuse $AB = 10$.
2. $\sin B = \dfrac{AC}{AB} = \dfrac{8}{10} = 0{,}8$.

**Vérification :** le triangle $6$-$8$-$10$ est rectangle car $6^2+8^2 = 36+64 = 100 = 10^2$ ✓. Le sinus $0{,}8$ est bien entre $0$ et $1$, et correspond à un angle d'environ $53°$, cohérent pour un triangle rectangle dont les côtés valent $6$ et $8$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une rampe d'accès de 5 m de long forme un angle de $20°$ avec le sol horizontal. Quelle hauteur permet-elle de franchir ?

**Résolution :**
- Modélisation : la rampe, le sol et la hauteur forment un triangle rectangle ; l'hypoténuse est la rampe (5 m), l'angle au sol vaut $20°$, la hauteur est le côté opposé à cet angle.
- Calculs : $\sin 20° = \dfrac{h}{5}$, donc $h = 5 \times \sin 20°$.
  Avec $\sin 20° \approx 0{,}342$ :
  $$ h = 5 \times 0{,}342 \approx 1{,}71\ \text{m} $$
- Vérification : la hauteur (1,71 m) est inférieure à la longueur de la rampe (5 m), comme il se doit ✓ ; et la rampe est proche de l'horizontale, donc sa montée est faible par rapport à sa longueur, ce qui est cohérent.

**Conclusion :** la rampe permet de franchir environ 1,71 m.

---

## Erreurs fréquentes

- **Prendre le côté adjacent au lieu de l'opposé** : le côté opposé ne touche pas l'angle ; confondre les deux donne le cosinus, pas le sinus.
- **Diviser hypoténuse sur opposé** : inverser le rapport donne un nombre $>1$, impossible pour un sinus.
- **Mélanger degrés et radians sur la calculatrice** : $\sin 20$ en mode radian ne vaut pas $\sin 20°$ ; vérifier le mode avant tout calcul.
- **Appliquer le sinus hors d'un triangle rectangle** : la définition par rapport de côtés suppose un angle aigu d'un triangle rectangle ; pour les autres triangles, on passe par le cercle trigonométrique ou les lois des sinus/cosinus.
- **Oublier que le sinus est sans unité** : c'est un rapport de longueurs ; écrire « 0,8 cm » n'a pas de sens.

---

## À retenir

- $\sin \alpha = \dfrac{\text{côté opposé}}{\text{hypoténuse}}$ dans un triangle rectangle.
- Sur le cercle trigonométrique : $\sin x$ = ordonnée du point d'angle $x$ ; $-1 \le \sin x \le 1$.
- Valeurs remarquables : $0$, $\frac12$, $\frac{\sqrt2}{2}$, $\frac{\sqrt3}{2}$, $1$ pour $0$, $30°$, $45°$, $60°$, $90°$.
- Le sinus relie un angle à une longueur : hauteur $= $ hypoténuse $\times \sin$ (angle).
- Prochaine étape : [Définition du cosinus](cosine-definition.md) (côté adjacent sur hypoténuse).

---

## Référentiel officiel

* **UAA :** `4UAA3`
* **Année :** 4e
* **Domaine :** Trigonométrie
* **Type :** Définition

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Sinus (mathématiques)](https://fr.wikipedia.org/wiki/Sinus_(math%C3%A9matiques))
* [Wikipédia — Trigonométrie](https://fr.wikipedia.org/wiki/Trigonom%C3%A9trie)
* [Khan Academy — Trigonométrie](https://fr.khanacademy.org/math/geometrie) (rechercher « sinus d'un angle »)
* [Maths et tiques — Trigonométrie dans le triangle rectangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Définition du cosinus](cosine-definition.md)
- [Définition de la tangente](tangent-definition.md)
- [Relation fondamentale trigonométrie](fundamental-trig-identity.md)
- [Théorème des sinus / Loi des sinus](law-of-sines.md)
- [Périodicité des fonctions trigonométriques](trig-periodicity.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
