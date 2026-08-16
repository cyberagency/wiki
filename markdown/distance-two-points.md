# Distance entre deux points

## Objectif d'apprentissage

Calculer la distance entre deux points du plan muni d'un repère orthonormé à l'aide de la formule $d = \sqrt{(x_B-x_A)^2 + (y_B-y_A)^2}$, et utiliser cette distance pour résoudre des problèmes de longueur ou de position.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Propriétés des racines carrées](square-root-properties.md)

---

## En bref

Dans un repère orthonormé, la distance entre $A(x_A;y_A)$ et $B(x_B;y_B)$ est l'hypoténuse d'un triangle rectangle dont les cathètes mesurent $|x_B-x_A|$ et $|y_B-y_A|$ :
$$ AB = \sqrt{(x_B-x_A)^2 + (y_B-y_A)^2} $$
C'est le théorème de Pythagore traduit en coordonnées : « mesurer un segment » devient un simple calcul.

---

## Définition

### Définition précise

Soient $A(x_A;y_A)$ et $B(x_B;y_B)$ deux points du plan muni d'un repère orthonormé.

> **Formule :**
>
> $$ AB = \sqrt{(x_B-x_A)^2 + (y_B-y_A)^2} $$

**Hypothèses :** repère orthonormé (unités identiques sur les deux axes et axes perpendiculaires) ; sinon la formule ne donne pas la vraie distance.

**Conclusion :** $AB \geq 0$ ; $AB = 0$ si et seulement si $A = B$.

**Preuve (idée) :** on construit le point $C$ de coordonnées $(x_B;y_A)$. Le triangle $ACB$ est rectangle en $C$ (les côtés sont parallèles aux axes), avec $AC = |x_B-x_A|$ et $BC = |y_B-y_A|$. Pythagore donne alors $AB^2 = AC^2 + BC^2$.

---

## Pourquoi cette notion est-elle utile ?

- **Mesurer sans dessin** : on connaît la longueur d'un segment uniquement par les coordonnées de ses extrémités.
- **Fondement de la géométrie analytique** : la pente, le milieu, les conditions de parallélisme et de perpendicularité en dépendent.
- **Cartographie et navigation** : sur une carte quadrillée, la distance à vol d'oiseau entre deux lieux se calcule avec cette formule.
- **Vérification de figures** : on démontre qu'un triangle est isocèle ou rectangle en comparant des longueurs de côtés.

---

## Méthode

**1. Vérifier le repère orthonormé** : axes perpendiculaires et mêmes unités.

**2. Calculer les différences** $\Delta x = x_B - x_A$ et $\Delta y = y_B - y_A$ (l'ordre des points n'a pas d'importance car on élève au carré).

**3. Élever au carré et additionner** : $(\Delta x)^2 + (\Delta y)^2$.

**4. Prendre la racine carrée** : $AB = \sqrt{(\Delta x)^2 + (\Delta y)^2}$. Le résultat est une longueur, donc positif.

**5. Vérifier l'ordre de grandeur** : la distance doit être au moins aussi grande que $\max(|\Delta x|, |\Delta y|)$ et que l'hypoténuse du triangle formé.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer la distance entre $A(1;2)$ et $B(4;6)$.

**Résolution :**
1. $\Delta x = 4 - 1 = 3$, $\Delta y = 6 - 2 = 4$.
2. $AB^2 = 3^2 + 4^2 = 9 + 16 = 25$.
3. $AB = \sqrt{25} = 5$.

**Vérification :** le triangle de cathètes 3 et 4 a pour hypoténuse 5 (triplet de Pythagore $3$-$4$-$5$ : $9+16=25$) ✓ ; et 5 > 4 = $\max(|\Delta x|,|\Delta y|)$, cohérent.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Sur une carte, deux villages $A$ et $B$ sont placés en coordonnées kilométriques $A(-3;4)$ et $B(5;10)$. Quelle est la distance à vol d'oiseau entre les deux villages ?

**Résolution :**
- Modélisation : la carte est quadrillée en km avec un repère orthonormé ; la distance cherchée est la distance entre les deux points.
- Calculs : $\Delta x = 5 - (-3) = 8$, $\Delta y = 10 - 4 = 6$.
  $$ AB^2 = 8^2 + 6^2 = 64 + 36 = 100 $$
  $$ AB = \sqrt{100} = 10 $$
- Vérification : triplet $6$-$8$-$10$ ($36+64=100$) ✓ ; 10 km entre deux points distants de 8 km en abscisse et 6 en ordonnée est un ordre de grandeur plausible.

**Conclusion :** les villages sont à 10 km à vol d'oiseau.

---

## Erreurs fréquentes

- **Oublier les parenthèses et les signes** : pour $A(-3;4)$, écrire $x_B - x_A = 5 - 3$ au lieu de $5 - (-3) = 8$.
- **Soustraire les coordonnées dans un ordre différent entre $x$ et $y$** : le mélange $ (x_B-x_A)^2 + (y_A-y_B)^2 $ reste correct (les carrés effacent le signe), mais uniquement si l'on garde des différences cohérentes.
- **Oublier la racine carrée** : conclure « $AB^2 = 25$ » au lieu de « $AB = 5$ ». On demande une distance.
- **Utiliser un repère non orthonormé** : si les axes ne sont pas perpendiculaires ou ont des unités différentes, la formule donne un résultat faux.
- **Confondre $AB^2$ et la somme des coordonnées** : additionner $x_A + x_B$ au lieu de calculer les différences.

---

## À retenir

- $AB = \sqrt{(x_B-x_A)^2 + (y_B-y_A)^2}$, valable dans un repère orthonormé.
- La distance est toujours positive ; $AB = 0$ ssi $A=B$.
- L'ordre des points est indifférent : $AB = BA$.
- La distance entre deux points est la généralisation analytique du théorème de Pythagore.

---

## Référentiel officiel

* **UAA :** `4UAA6`
* **Année :** 4e
* **Domaine :** Géométrie analytique
* **Type :** Formule

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Distance (mathématiques)](https://fr.wikipedia.org/wiki/Distance_(math%C3%A9matiques))
* [Khan Academy — Géométrie analytique](https://fr.khanacademy.org/math/geometrie) (rechercher « distance entre deux points »)
* [Maths et tiques — Distance entre deux points](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Formule de la pente](slope-formula.md)
- [Condition de parallélisme](parallelism-condition.md)
- [Condition de perpendicularité](perpendicularity-condition.md)
- [Distance point-plan](distance-point-to-plane.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
