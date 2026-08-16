# Aire du triangle

## Objectif d'apprentissage

Calculer l'aire d'un triangle à partir d'une base et de la hauteur correspondante, identifier la hauteur appropriée, et résoudre des problèmes concrets de surface triangulaire.

---

## Prérequis

- [Aire du rectangle](rectangle-area.md)
- [Aire du parallélogramme](parallelogram-area.md)
- [Propriétés des racines carrées](square-root-properties.md)

---

## En bref

Un triangle est la moitié d'un parallélogramme de même base et de même hauteur. Son aire vaut donc $A = \dfrac{base \times hauteur}{2}$. La hauteur est toujours mesurée perpendiculairement à la base choisie.

---

## Définition

### Définition précise

**Aire du triangle :** soit un triangle de base $b$ et de hauteur $h$ relative à cette base (la hauteur est le segment perpendiculaire à la base mené du sommet opposé) :

$$ A = \frac{b \times h}{2} $$

La hauteur peut tomber à l'intérieur (triangles acutangles) ou à l'extérieur du triangle (triangles obtusangles) : la formule reste valable.

**Hypothèses :** $b > 0$, $h > 0$, mesurés dans la même unité de longueur ; $h$ est la distance perpendiculaire entre la base et le sommet opposé.
**Conclusion :** l'aire vaut la moitié du produit de la base par la hauteur.
**Preuve (idée) :** on place deux exemplaires du triangle tête-bêche : ils forment un parallélogramme de base $b$ et de hauteur $h$, dont l'aire est $b \times h$. Le triangle en est la moitié.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet de calculer la surface de toute région triangulaire : voile de bateau, pignon de toit, parcelle de terrain.
- Elle se ramène à l'aire du rectangle ou du parallélogramme, ce qui montre comment les formules s'organisent.
- Elle est le fondement de la formule trigonométrique $A = \dfrac{1}{2}ab\sin C$, étudiée plus tard, qui n'exige plus de connaître la hauteur.
- En FWB, le découpage (deux triangles dans un parallélogramme) est le premier exemple de raisonnement par complément de figure.
- Le choix de la base est libre : on peut prendre n'importe quel côté, à condition d'utiliser la hauteur correspondante — ce qui donne souvent trois chemins de calcul pour le même résultat.

---

## Méthode

1. **Choisir** une base du triangle (n'importe quel côté convient).
2. **Identifier** la hauteur correspondante : segment perpendiculaire à la base, issu du sommet opposé ; il peut falloir prolonger la base si le triangle est obtusangle.
3. **Multiplier** la base par la hauteur, puis **diviser par 2**.
4. **Exprimer** le résultat en unité carrée.
5. **Vérifier** : le triangle doit être strictement plus petit que le parallélogramme de même base et hauteur ; l'aire doit être la moitié de $b \times h$.

---

## Exemple 1 — Application directe

**Énoncé :** Un triangle a une base de $12\ \text{cm}$ et une hauteur de $5\ \text{cm}$. Calculer son aire.

**Résolution :**

$A = \dfrac{b \times h}{2} = \dfrac{12 \times 5}{2} = \dfrac{60}{2} = 30\ \text{cm}^2$

**Vérification :** le parallélogramme de même base et de même hauteur a une aire de $12 \times 5 = 60\ \text{cm}^2$ ; le triangle en est bien la moitié, soit $30\ \text{cm}^2$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une voile triangulaire a une base de $4\ \text{m}$ et une hauteur de $3\ \text{m}$. Quelle est la surface de tissu nécessaire ?

**Résolution :**
- Modélisation : la voile est un triangle de base $4\ \text{m}$ et de hauteur $3\ \text{m}$.
- Calcul : $A = \dfrac{4 \times 3}{2} = \dfrac{12}{2} = 6\ \text{m}^2$.
- Vérification : deux exemplaires de la voile formeraient un rectangle de $4\ \text{m} \times 3\ \text{m}$, soit $12\ \text{m}^2$ ; une moitié, $6\ \text{m}^2$, est cohérent avec la taille d'une voile.

---

## Erreurs fréquentes

- **Ne pas diviser par 2** : répondre $b \times h$ au lieu de $\dfrac{b \times h}{2}$ double l'aire.
- **Utiliser un côté oblique à la place de la hauteur** : la hauteur est perpendiculaire à la base, pas le côté « penché ».
- **Mélanger base et hauteur de figures différentes** : dans un même calcul, base et hauteur doivent être associées (hauteur relative à cette base).
- **Oublier de prolonger la base dans un triangle obtusangle** : la hauteur tombe alors hors du triangle, mais la formule reste valable.
- **Convertir une seule dimension** : base et hauteur doivent être dans la même unité avant le produit.
- **Calculer avec une hauteur non perpendiculaire** : dans un triangle, seule la distance perpendiculaire de la base au sommet opposé compte ; tout autre segment (médiane, côté) donne une aire fausse.

---

## À retenir

- Formule : $A_{triangle} = \dfrac{b \times h}{2}$.
- La hauteur est toujours perpendiculaire à la base choisie.
- Le triangle est la moitié du parallélogramme (ou rectangle) de même base et hauteur.
- Piège majeur : diviser par 2, et ne pas confondre hauteur et côté.
- Rappel : dans un triangle rectangle, les deux côtés de l'angle droit peuvent servir de base et de hauteur.
- Unités : si la base est en mètres et la hauteur en mètres, l'aire s'exprime en mètres carrés ; si en cm, en $\text{cm}^2$.
- Invariance : quel que soit le côté choisi comme base, $b \times h$ reste le même (les trois produits $b \times h$ valent tous $2 \times$ l'aire).
- Notion suivante : la formule $A = \dfrac{1}{2}ab\sin C$ dans [la leçon avancée sur l'aire du triangle](triangle-area-sine-formula.md).

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Grandeurs (Champ 2)
* **Type :** Formule

> FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Aire d'un triangle](https://fr.khanacademy.org) (rechercher « aire du triangle »)
* [Wikipédia — Aire (géométrie)](https://fr.wikipedia.org/wiki/Aire_%28g%C3%A9om%C3%A9trie%29)
* [Wikipédia — Triangle](https://fr.wikipedia.org/wiki/Triangle)
* [maths-et-tiques — Aire du triangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Propriétés des triangles](triangle-properties.md)
- [Formule aire triangle avec sinus](triangle-area-sine-formula.md)
- [Aire du parallélogramme](parallelogram-area.md)
- [Aire du rectangle](rectangle-area.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2024

**Item 17** — Dans les figures ci-dessous, les mesures ne sont pas respectées. Un parallélogramme d'aire $12$ cm² a une base de $4$ cm ; le triangle a la même hauteur $h$ que le parallélogramme et son aire est le double de celle du parallélogramme. DÉTERMINE, en cm, la mesure de la base du triangle. ÉCRIS ton raisonnement et tous tes calculs.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="340" viewBox="0 0 680 340">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="60.0,100.0 300.0,100.0 360.0,280.0 120.0,280.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="300.0" y1="100.0" x2="300.0" y2="280.0" stroke="currentColor" stroke-width="2" stroke-dasharray="6,5"/>
<polygon points="300.0,280.0 300.0,294.0 286.0,294.0 286.0,280.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="306.0" y="190.0" text-anchor="middle" font-size="16" font-style="italic">h</text>
<text x="180.0" y="90.0" text-anchor="middle" font-size="14" font-style="normal">4 cm</text>
<text x="210.0" y="220.0" text-anchor="middle" font-size="14" font-style="normal">12 cm²</text>
<polygon points="460.0,280.0 660.0,280.0 560.0,100.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="560.0" y1="100.0" x2="560.0" y2="280.0" stroke="currentColor" stroke-width="2" stroke-dasharray="6,5"/>
<polygon points="560.0,280.0 560.0,294.0 546.0,294.0 546.0,280.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="546.0" y="190.0" text-anchor="middle" font-size="16" font-style="italic">h</text>
<text x="560.0" y="225.0" text-anchor="middle" font-size="14" font-style="normal">24 cm²</text>
<text x="560.0" y="305.0" text-anchor="middle" font-size="16" font-style="normal">?</text>
</g>
</svg>
</div>

*Réponse :* $16$ cm (hauteur : $h = \dfrac{12}{4} = 3$ cm ; aire du triangle : $2 \cdot 12 = 24$ cm² ; base $= \dfrac{2 \cdot 24}{3} = 16$ cm).

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
