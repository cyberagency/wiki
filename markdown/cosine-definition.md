# Définition du cosinus

## Objectif d'apprentissage

Définir le cosinus d'un angle aigu dans un triangle rectangle et l'étendre à tout angle par le cercle trigonométrique, calculer des longueurs ou des angles en résolvant $\cos \alpha = \dfrac{\text{côté adjacent}}{\text{hypoténuse}}$, et connaître les valeurs remarquables.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés des triangles](triangle-properties.md)
- [Définition du sinus](sine-definition.md)

---

## En bref

Dans un triangle rectangle, le cosinus d'un angle aigu est le rapport entre le côté adjacent à cet angle et l'hypoténuse :
$$ \cos \alpha = \frac{\text{côté adjacent}}{\text{hypoténuse}} $$
Sur le cercle trigonométrique, $\cos x$ est l'abscisse du point d'angle $x$. Le cosinus est le « frère jumeau » du sinus : il projette l'angle sur l'horizontale au lieu de la verticale.

---

## Définition

### Définition précise

**Dans le triangle rectangle :** soit $ABC$ rectangle en $C$, et $\alpha$ un angle aigu. Le cosinus de $\alpha$ est le rapport de la longueur du côté adjacent à $\alpha$ sur la longueur de l'hypoténuse :
$$ \cos \alpha = \frac{BC}{AB} = \frac{\text{côté adjacent}}{\text{hypoténuse}} $$
si $\alpha$ est l'angle en $B$ (côté adjacent $BC$, l'un des deux côtés qui forment l'angle mais pas l'hypoténuse).

**Sur le cercle trigonométrique :** si $M$ est le point du cercle unité d'angle orienté $x$, alors
$$ \cos x = \text{abscisse de } M $$

**Hypothèses :** triangle rectangle pour la première définition ; cohérence degrés/radians pour la seconde.

**Conclusion :** $-1 \le \cos x \le 1$ ; dans un triangle rectangle, $0 < \cos\alpha < 1$ pour un angle aigu.

**Valeurs remarquables :** $\cos 0 = 1$, $\cos 30° = \frac{\sqrt3}{2}$, $\cos 45° = \frac{\sqrt2}{2}$, $\cos 60° = \frac12$, $\cos 90° = 0$.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer une distance horizontale** : à partir d'un angle et de l'hypoténuse (ou de la hauteur), le cosinus donne le déplacement horizontal.
- **Décomposer une force** : en sciences, la composante horizontale d'une force oblique s'obtient avec $\cos$.
- **Mesurer sans accéder au point visé** : l'ombre, la portée, la largeur d'une rivière se traitent par le cosinus d'un angle d'observation.
- **Fondement de la [Loi des cosinus](law-of-cosines.md)** : le théorème de Pythagore généralisé utilise le cosinus de l'angle opposé au côté cherché.

---

## Méthode

**1. Repérer le triangle rectangle** et l'hypoténuse.

**2. Situer l'angle** $\alpha$ et nommer le côté adjacent : c'est le côté qui touche $\alpha$ et qui n'est pas l'hypoténuse.

**3. Appliquer** $\cos \alpha = \dfrac{\text{côté adjacent}}{\text{hypoténuse}}$ et résoudre :
- côté adjacent $= \cos\alpha \times$ hypoténuse ;
- hypoténuse $= \dfrac{\text{côté adjacent}}{\cos\alpha}$ ;
- angle : $\alpha = \arccos\left(\dfrac{\text{côté adjacent}}{\text{hypoténuse}}\right)$ (touche $\cos^{-1}$ de la calculatrice).

**4. Vérifier** : pour un angle aigu, $\cos\alpha$ est entre $0$ et $1$, et le côté adjacent est plus court que l'hypoténuse.

---

## Exemple 1 — Application directe

**Énoncé :** Le triangle $ABC$ est rectangle en $C$, avec $BC = 6$ cm (côté adjacent à l'angle $B$) et $AB = 10$ cm (hypoténuse). Calculer $\cos B$.

**Résolution :**
1. Angle en $B$ : côté adjacent $BC = 6$, hypoténuse $AB = 10$.
2. $\cos B = \dfrac{BC}{AB} = \dfrac{6}{10} = 0{,}6$.

**Vérification :** le triangle $6$-$8$-$10$ est rectangle ($36+64=100$) ✓. Le cosinus $0{,}6$ est dans $[0,1]$ et correspond à un angle d'environ $53°$ ; avec $\sin B = 0{,}8$ de la leçon voisine, on a bien $\sin^2 B + \cos^2 B = 0{,}64 + 0{,}36 = 1$ ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une échelle de 5 m est appuyée contre un mur vertical et forme un angle de $60°$ avec le sol horizontal. À quelle distance du mur se trouve le pied de l'échelle ?

**Résolution :**
- Modélisation : le sol, le mur et l'échelle forment un triangle rectangle ; l'hypoténuse est l'échelle (5 m), l'angle au sol vaut $60°$, la distance au mur est le côté adjacent à cet angle.
- Calculs : $\cos 60° = \dfrac{d}{5}$, donc $d = 5 \times \cos 60°$.
  Avec $\cos 60° = \dfrac12$ :
  $$ d = 5 \times \frac12 = 2{,}5\ \text{m} $$
- Vérification : la distance (2,5 m) est inférieure à la longueur de l'échelle (5 m) ✓ ; un angle de $60°$ au sol veut dire une échelle plutôt « couchée », donc son pied éloigné du mur — la moitié de sa longueur est cohérent.

**Conclusion :** le pied de l'échelle est à 2,5 m du mur.

---

## Erreurs fréquentes

- **Prendre le côté opposé au lieu de l'adjacent** : le côté adjacent touche l'angle et n'est pas l'hypoténuse ; le confondre donne le sinus.
- **Confondre cosinus et sinus sur le cercle** : $\cos x$ est l'abscisse (horizontal), $\sin x$ l'ordonnée (vertical).
- **Inverser le rapport** : $\dfrac{\text{hypoténuse}}{\text{côté adjacent}} > 1$, impossible pour un cosinus d'angle aigu.
- **Oublier le mode de la calculatrice** : $\cos 60$ en mode radian ne donne pas $0{,}5$ ; toujours vérifier degrés/radians.
- **Croire que $\cos 90° = 1$** : à $90°$, le point du cercle est en haut, d'abscisse $0$ ; le cosinus de $90°$ vaut $0$.

---

## À retenir

- $\cos \alpha = \dfrac{\text{côté adjacent}}{\text{hypoténuse}}$ dans un triangle rectangle.
- Sur le cercle trigonométrique : $\cos x$ = abscisse du point d'angle $x$ ; $-1 \le \cos x \le 1$.
- Valeurs remarquables : $1$, $\frac{\sqrt3}{2}$, $\frac{\sqrt2}{2}$, $\frac12$, $0$ pour $0$, $30°$, $45°$, $60°$, $90°$.
- Distance horizontale $= $ hypoténuse $\times \cos$ (angle).
- Avec le sinus : [Relation fondamentale trigonométrie](fundamental-trig-identity.md) $\sin^2\alpha + \cos^2\alpha = 1$.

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

* [Wikipédia — Cosinus](https://fr.wikipedia.org/wiki/Cosinus)
* [Wikipédia — Trigonométrie](https://fr.wikipedia.org/wiki/Trigonom%C3%A9trie)
* [Khan Academy — Trigonométrie](https://fr.khanacademy.org/math/geometrie) (rechercher « cosinus d'un angle »)
* [Maths et tiques — Trigonométrie dans le triangle rectangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Définition du sinus](sine-definition.md)
- [Définition de la tangente](tangent-definition.md)
- [Relation fondamentale trigonométrie](fundamental-trig-identity.md)
- [Théorème des cosinus / Loi des cosinus](law-of-cosines.md)
- [Périodicité des fonctions trigonométriques](trig-periodicity.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
