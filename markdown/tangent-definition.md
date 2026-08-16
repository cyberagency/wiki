# Définition de la tangente

## Objectif d'apprentissage

Définir la tangente d'un angle comme rapport du sinus au cosinus et comme quotient du côté opposé par le côté adjacent dans un triangle rectangle, la calculer en degrés et en radians, et l'utiliser pour déterminer une longueur ou un angle dans une situation concrète.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)

---

## En bref

La tangente d'un angle est le rapport du sinus au cosinus :
$$ \tan x = \frac{\sin x}{\cos x} \quad (\cos x \neq 0) $$
Dans un triangle rectangle, elle vaut aussi $\dfrac{\text{côté opposé}}{\text{côté adjacent}}$. Contrairement au sinus et au cosinus, elle peut dépasser $1$ : un angle de $60°$ a une tangente d'environ $1{,}73$. C'est le rapport idéal quand on connaît deux côtés non-hypoténuse ou qu'on veut un rapport de longueurs.

---

## Définition

### Définition précise

**À partir des deux autres rapports :** pour tout réel $x$ tel que $\cos x \neq 0$,
$$ \tan x = \frac{\sin x}{\cos x} $$

**Dans le triangle rectangle :** pour un angle aigu $\alpha$,
$$ \tan \alpha = \frac{\text{côté opposé}}{\text{côté adjacent}} $$
car en divisant $\dfrac{\text{opposé}}{\text{hypoténuse}}$ par $\dfrac{\text{adjacent}}{\text{hypoténuse}}$, les hypoténuses se simplifient.

**Hypothèses :** $\cos x \neq 0$, c'est-à-dire $x \neq 90° + k\cdot 180°$ ; dans un triangle rectangle, l'angle doit être aigu et le côté adjacent non nul.

**Conclusion :** $\tan x$ peut prendre n'importe quelle valeur réelle : $\tan 0 = 0$, $\tan 30° = \frac{\sqrt3}{3} \approx 0{,}58$, $\tan 45° = 1$, $\tan 60° = \sqrt3 \approx 1{,}73$ ; $\tan x$ n'est pas définie en $90°$.

---

## Pourquoi cette notion est-elle utile ?

- **Mesurer une hauteur avec un seul point de vue** : un angle d'élévation et une distance au sol donnent la hauteur par $h = d \times \tan\alpha$ — sans triangle complet à mesurer.
- **Pente et inclinaison** : la pente d'une route (montée divisée par avancée horizontale) est exactement une tangente.
- **Éviter l'hypoténuse** : quand on connaît les deux cathètes, la tangente donne l'angle directement, sans passer par l'hypoténuse.
- **Fonction trigonométrique à part entière** : son étude (périodicité $\pi$, asymptotes) se prépare ici pour les années suivantes.

---

## Méthode

**1. Identifier les deux côtés disponibles** : côté opposé à l'angle et côté adjacent (celui qui touche l'angle sans être l'hypoténuse).

**2. Appliquer** $\tan \alpha = \dfrac{\text{opposé}}{\text{adjacent}}$ :
- hauteur ou côté opposé $= \tan\alpha \times$ côté adjacent ;
- côté adjacent $= \dfrac{\text{côté opposé}}{\tan\alpha}$ ;
- angle : $\alpha = \arctan\left(\dfrac{\text{côté opposé}}{\text{côté adjacent}}\right)$ (touche $\tan^{-1}$).

**3. Attention au domaine** : si l'angle est droit ($90°$), la tangente n'existe pas (division par un cosinus nul).

**4. Vérifier l'ordre de grandeur** : $\tan 0° = 0$, $\tan 45° = 1$ ; si l'angle est entre $0°$ et $45°$, la tangente est entre $0$ et $1$, sinon elle dépasse $1$.

---

## Exemple 1 — Application directe

**Énoncé :** Le triangle $ABC$ est rectangle en $C$, avec $AC = 8$ cm (côté opposé à l'angle $B$) et $BC = 6$ cm (côté adjacent à l'angle $B$). Calculer $\tan B$.

**Résolution :**
1. Angle en $B$ : côté opposé $AC = 8$, côté adjacent $BC = 6$.
2. $\tan B = \dfrac{AC}{BC} = \dfrac{8}{6} = \dfrac{4}{3} \approx 1{,}33$.

**Vérification :** par les définitions précédentes, $\sin B = 0{,}8$ et $\cos B = 0{,}6$, donc $\dfrac{\sin B}{\cos B} = \dfrac{0{,}8}{0{,}6} = \dfrac{4}{3}$ ✓, et $\dfrac{4}{3} > 1$ : l'angle $B$ dépasse $45°$, cohérent puisque le côté opposé (8) est plus long que l'adjacent (6).

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Depuis un point situé à 30 m du pied d'un arbre, on mesure un angle d'élévation de $35°$ vers le sommet de l'arbre. Quelle est la hauteur de l'arbre ?

**Résolution :**
- Modélisation : l'arbre est vertical, le sol horizontal : triangle rectangle dont la hauteur est le côté opposé à l'angle de $35°$ et la distance au sol (30 m) le côté adjacent.
- Calculs : $\tan 35° = \dfrac{h}{30}$, donc $h = 30 \times \tan 35°$.
  Avec $\tan 35° \approx 0{,}70$ :
  $$ h = 30 \times 0{,}70 \approx 21\ \text{m} $$
- Vérification : un angle de $35° < 45°$ donne une tangente $< 1$, donc une hauteur inférieure à la distance au sol : 21 m < 30 m ✓. C'est l'ordre de grandeur d'un arbre réellement grand.

**Conclusion :** l'arbre mesure environ 21 m.

---

## Erreurs fréquentes

- **Confondre la tangente avec la pente de la droite du graphe** : la tangente trigonométrique est un rapport de longueurs dans un triangle, sans rapport avec la [Formule de la pente](slope-formula.md) ; même idée de rapport, mais contextes différents.
- **Diviser adjacent par opposé** : inverser le rapport donne la cotangente ; la tangente est opposé sur adjacent.
- **Chercher $\tan 90°$** : elle n'existe pas (cosinus nul) ; la calculatrice affiche une erreur, ce n'est pas un bug.
- **Oublier les parenthèses pour $\tan^{-1}$** : sur la calculatrice, $\tan^{-1}$ est la fonction réciproque (arc tangente), pas $\dfrac{1}{\tan}$.
- **Utiliser l'hypoténuse dans la tangente** : $\dfrac{\text{opposé}}{\text{hypoténuse}}$ est le sinus ; la tangente n'utilise jamais l'hypoténuse.

---

## À retenir

- $\tan x = \dfrac{\sin x}{\cos x}$, définie pour $\cos x \neq 0$ ($x \neq 90° + k\cdot 180°$).
- $\tan \alpha = \dfrac{\text{côté opposé}}{\text{côté adjacent}}$ dans un triangle rectangle.
- Valeurs remarquables : $\tan 0 = 0$, $\tan 30° = \frac{\sqrt3}{3}$, $\tan 45° = 1$, $\tan 60° = \sqrt3$.
- $\tan$ peut dépasser $1$ : hauteur $= $ distance $\times \tan$ (angle).
- Découle directement de la [Relation fondamentale trigonométrie](fundamental-trig-identity.md) et de la [Définition du sinus](sine-definition.md).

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

* [Wikipédia — Tangente (trigonométrie)](https://fr.wikipedia.org/wiki/Tangente_(trigonom%C3%A9trie))
* [Wikipédia — Trigonométrie](https://fr.wikipedia.org/wiki/Trigonom%C3%A9trie)
* [Khan Academy — Trigonométrie](https://fr.khanacademy.org/math/geometrie) (rechercher « tangente d'un angle »)
* [Maths et tiques — Trigonométrie dans le triangle rectangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)
- [Relation fondamentale trigonométrie](fundamental-trig-identity.md)
- [Périodicité des fonctions trigonométriques](trig-periodicity.md)
- [Identités trigonométriques](trigonometric-identities.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
