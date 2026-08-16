# Formule aire triangle avec sinus

## Objectif d'apprentissage

Calculer l'aire d'un triangle connaissant deux côtés et l'angle qu'ils forment à l'aide de la formule $\mathcal A = \dfrac12 \cdot b \cdot c \cdot \sin A$, et justifier le passage de la formule classique « base × hauteur ÷ 2 » à cette nouvelle forme.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Aire du triangle](triangle-area.md)
- [Aire du rectangle](rectangle-area.md)
- [Proportionnalité directe](direct-proportionality.md)
- [Définition du sinus](sine-definition.md)

---

## En bref

Pour un triangle dont deux côtés $b$ et $c$ entourent un angle $A$,
$$ \mathcal A = \frac12 \cdot b \cdot c \cdot \sin A $$
L'aire est proportionnelle au sinus de l'angle compris : à côté constant, plus l'angle est grand (jusqu'à $90°$), plus l'aire est grande. Quand $A = 90°$, on retrouve la formule du demi-rectangle : $\dfrac12 \cdot b \cdot c$.

---

## Définition

### Définition précise

Soit un triangle $ABC$ avec $b = AC$, $c = AB$ et $A$ l'angle en $A$ (compris entre les côtés $b$ et $c$).

> **Formule de l'aire :**
>
> $$ \mathcal A = \frac12 \cdot b \cdot c \cdot \sin A $$

**Hypothèses :** $b$ et $c$ dans la même unité ; $A$ est l'angle compris entre ces deux côtés.

**Conclusion :** l'aire du triangle vaut $\dfrac12 bc\sin A$ ; par permutation, $\mathcal A = \dfrac12 ac\sin B = \dfrac12 ab\sin C$.

**Preuve (idée) :** la hauteur issue de $C$ coupe $AB$ en un point $H$. Dans le triangle rectangle $ACH$, la hauteur vaut $h = b\sin A$. La formule classique $\mathcal A = \dfrac12 \cdot \text{base} \cdot \text{hauteur}$ donne alors $\mathcal A = \dfrac12 \cdot c \cdot b\sin A$.

---

## Pourquoi cette notion est-elle utile ?

- **Aire sans hauteur** : la formule classique exige une hauteur souvent inaccessible ; ici deux côtés et un angle suffisent.
- **Mesure de terrain** : on mesure rarement une hauteur sur le terrain, mais facilement deux longueurs et l'angle entre elles.
- **Fondement de la [loi des sinus](law-of-sines.md)** : en appliquant la formule d'aire de trois façons, on démontre $\dfrac{a}{\sin A} = \dfrac{b}{\sin B} = \dfrac{c}{\sin C}$.
- **Modélisation du réel** : aire d'une voile, d'un panneau, d'un champ triangulaire, d'une parcelle — les données sont toujours deux côtés et un angle.

---

## Méthode

**1. Identifier les deux côtés connus** $b$ et $c$ et vérifier qu'ils entourent bien l'angle $A$ donné.

**2. Mettre les longueurs dans la même unité** avant tout calcul.

**3. Calculer $\sin A$** (valeur remarquable ou calculatrice en mode degré/radian cohérent).

**4. Appliquer** $\mathcal A = \dfrac12 \cdot b \cdot c \cdot \sin A$.

**5. Vérifier l'ordre de grandeur** : l'aire doit être inférieure à $\dfrac12 bc$ (car $\sin A \le 1$) et cohérente avec un triangle plus « écrasé » qu'un rectangle de mêmes côtés.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer l'aire d'un triangle dont deux côtés mesurent 6 cm et 8 cm et forment un angle de $30°$.

**Résolution :**
1. $b = 6$ cm, $c = 8$ cm, $A = 30°$ : l'angle est bien compris entre les deux côtés.
2. $\sin 30° = \dfrac12$.
3. $\mathcal A = \dfrac12 \times 6 \times 8 \times \dfrac12 = \dfrac12 \times 48 \times \dfrac12 = 12\ \text{cm}^2$.

**Vérification :** l'aire (12 cm²) est inférieure à $\dfrac12 \times 6 \times 8 = 24$ cm², la valeur limite obtenue pour un angle droit ✓. Un angle de $30°$ « écrase » le triangle, donc la moitié de cette limite est cohérent. Calcul inverse : $h = b\sin A = 6 \times 0{,}5 = 3$ cm, et $\mathcal A = \dfrac12 \times 8 \times 3 = 12$ cm² ✓ (les deux méthodes concordent).

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une voile triangulaire a deux arêtes de 3 m et 4 m qui forment un angle de $40°$. Quelle est l'aire de la voile ?

**Résolution :**
- Modélisation : $b = 3$ m, $c = 4$ m, angle compris $A = 40°$.
- Calculs : $\mathcal A = \dfrac12 \times 3 \times 4 \times \sin 40°$.
  Avec $\sin 40° \approx 0{,}643$ :
  $$ \mathcal A = 6 \times 0{,}643 \approx 3{,}86\ \text{m}^2 $$
- Vérification : la voile est plus petite qu'un triangle rectangle de mêmes côtés ($\dfrac12 \times 3 \times 4 = 6$ m²) puisque $40° < 90°$ ✓. Une surface d'environ 3,9 m² pour une voile de 3 m × 4 m est un ordre de grandeur raisonnable.

**Conclusion :** la voile a une aire d'environ 3,86 m².

---

## Erreurs fréquentes

- **Utiliser la hauteur au lieu du sinus** : la formule classique $\dfrac12 \times \text{base} \times \text{hauteur}$ reste valable, mais la hauteur ne vaut $c\sin A$ que si $A$ est l'angle entre la base et le côté choisi.
- **Prendre un angle non compris** : si l'angle donné est en face d'un des côtés connus (pas entre eux), la formule ne s'applique pas directement.
- **Oublier le facteur $\dfrac12$** : l'aire d'un triangle est la moitié de celle du parallélogramme correspondant.
- **Écrire $\sin$ sans arguments clairs** : $\mathcal A = \frac12 bc \sin$ n'a pas de sens ; préciser $\sin A$ avec l'angle compris.
- **Confondre la formule d'aire avec la loi des cosinus** : l'une donne une aire, l'autre un côté ou un angle ; ne pas les échanger.

---

## À retenir

- $\mathcal A = \dfrac12 \cdot b \cdot c \cdot \sin A$, avec $A$ l'angle compris entre $b$ et $c$.
- Vérifier l'unité des longueurs et l'unité d'angle (degrés/radians cohérents).
- $A = 90°$ $\Rightarrow$ $\mathcal A = \dfrac12 bc$ (demi-rectangle).
- C'est la formule qui permet de démontrer la [loi des sinus](law-of-sines.md).

---

## Référentiel officiel

* **UAA :** `4UAA3`
* **Année :** 4e
* **Domaine :** Trigonométrie
* **Type :** Formule

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Aire d'un triangle](https://fr.wikipedia.org/wiki/Aire_d%27un_triangle)
* [Khan Academy — Trigonométrie dans les triangles quelconques](https://fr.khanacademy.org/math/geometrie) (rechercher « aire d'un triangle avec le sinus »)
* [Maths et tiques — Aire d'un triangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Aire du triangle](triangle-area.md)
- [Définition du sinus](sine-definition.md)
- [Théorème des sinus / Loi des sinus](law-of-sines.md)
- [Théorème des cosinus / Loi des cosinus](law-of-cosines.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
