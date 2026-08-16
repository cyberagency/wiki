# Propriétés des quadrilatères

## Objectif d'apprentissage

Reconnaître et classer les quadrilatères particuliers (trapèze, parallélogramme, rectangle, losange, carré), déterminer leurs angles manquants et utiliser leurs propriétés (côtés parallèles, angles égaux, diagonales) pour résoudre des problèmes de figures.

---

## Prérequis

- [Somme des angles d'un quadrilatère](sum-of-quadrilateral-angles.md)
- [Propriétés des triangles](triangle-properties.md)
- [Symétrie axiale](axial-symmetry.md)

---

## En bref

Un quadrilatère est un polygone à quatre côtés. Parmi eux, les parallélogrammes (côtés opposés parallèles) ont des propriétés très régulières : côtés opposés égaux, angles opposés égaux, diagonales qui se coupent en leur milieu. Rectangle, losange et carré sont des parallélogrammes particuliers, chacun ajoutant une propriété supplémentaire.

---

## Définition

### Définition précise

**Quadrilatère :** polygone à quatre côtés. Un quadrilatère simple a pour somme d'angles $360^\circ$.

**Familles particulières :**

- **Trapèze :** deux côtés opposés parallèles.
- **Parallélogramme :** les deux paires de côtés opposés sont parallèles (donc tout parallélogramme est un trapèze).
  - Côtés opposés égaux.
  - Angles opposés égaux ; angles consécutifs supplémentaires (somme $180^\circ$).
  - Diagonales qui se coupent en leur milieu.
- **Rectangle :** parallélogramme avec quatre angles droits ; ses diagonales sont égales.
- **Losange :** parallélogramme avec quatre côtés égaux ; ses diagonales sont perpendiculaires.
- **Carré :** parallélogramme avec quatre angles droits et quatre côtés égaux ; il est à la fois rectangle et losange.

**Hypothèses :** quadrilatère simple du plan, éventuellement avec des conditions supplémentaires (parallélisme, égalité de côtés, angles droits).
**Conclusion :** chaque famille possède les propriétés listées ci-dessus, qui permettent de calculer angles et longueurs.
**Preuve (idée) :** dans un parallélogramme, la diagonale partage la figure en deux triangles superposables (cas d'isométrie), d'où l'égalité des côtés et des angles opposés ; les angles consécutifs sont supplémentaires car les côtés opposés sont parallèles.

---

## Pourquoi cette notion est-elle utile ?

- Elle fournit un vocabulaire précis pour décrire les formes du quotidien : fenêtres, dalles, panneaux, cadres sont souvent des rectangles ou des carrés.
- Les propriétés des parallélogrammes permettent de calculer un angle manquant sans mesure : un seul angle connu suffit (opposé égal, consécutifs supplémentaires).
- Le rectangle et le carré sont à la base des calculs d'aires et de volumes (pavé droit, solides).
- Elle prépare les raisonnements de démonstration par « si… alors… » qui structurent toute la géométrie du secondaire.

---

## Méthode

1. **Identifier la famille** du quadrilatère à partir de ses côtés (parallélisme, égalités) et de ses angles (droits ou non).
2. **Appliquer les propriétés de la famille** : dans un parallélogramme, angle opposé égal, angle consécutif $= 180^\circ -$ angle connu.
3. **Utiliser la somme de $360^\circ$** pour les quadrilatères sans propriété supplémentaire.
4. **Vérifier** la cohérence : somme des angles $= 360^\circ$, classification compatible avec les longueurs données.

---

## Exemple 1 — Application directe

**Énoncé :** Un parallélogramme $ABCD$ a un angle $\hat A = 55^\circ$. Déterminer les trois autres angles.

**Résolution :**

Les angles opposés sont égaux : $\hat C = \hat A = 55^\circ$.

Les angles consécutifs sont supplémentaires : $\hat B = \hat D = 180^\circ - 55^\circ = 125^\circ$.

**Vérification :** $55^\circ + 125^\circ + 55^\circ + 125^\circ = 360^\circ$ ; les angles opposés sont bien égaux deux à deux.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un panneau publicitaire rectangulaire a une largeur de $1{,}2\ \text{m}$ et une longueur de $3\ \text{m}$. Les deux diagonales mesurent-elles la même longueur ?

**Résolution :**
- Modélisation : le panneau est un rectangle, donc un parallélogramme à quatre angles droits.
- Propriété du rectangle : les diagonales sont égales. La question se résout sans calcul de longueur : les deux diagonales ont la même mesure.
- Contrôle sur une figure à l'échelle 1:100 : le panneau devient un rectangle de $3\ \text{cm} \times 1{,}2\ \text{cm}$ ; en traçant les deux diagonales, chacune mesure environ $3{,}2\ \text{cm}$.
- Vérification : les deux diagonales donnent la même mesure sur la figure, cohérent avec la définition du rectangle.

---

## Erreurs fréquentes

- **Croire que tout parallélogramme a des angles droits** : un parallélogramme n'a d'angles droits que s'il est rectangle.
- **Oublier que le carré est à la fois rectangle et losange** : il cumule diagonales égales et perpendiculaires.
- **Confondre trapèze et parallélogramme** : le trapèze n'exige qu'une seule paire de côtés parallèles, pas deux.
- **Prendre les diagonales d'un losange pour des axes de symétrie des côtés** : elles sont perpendiculaires et se coupent en leur milieu, mais le losange n'est pas un rectangle.
- **Sommer $360^\circ$ avec des angles déjà calculés par propriétés** : si les trois premiers angles viennent des propriétés du parallélogramme, le quatrième doit en découler, pas être recompté.

---

## À retenir

- Somme des angles d'un quadrilatère : $360^\circ$.
- Parallélogramme : côtés opposés égaux et parallèles, angles opposés égaux, diagonales qui se coupent en leur milieu.
- Rectangle : parallélogramme + quatre angles droits + diagonales égales.
- Losange : parallélogramme + quatre côtés égaux + diagonales perpendiculaires.
- Carré : rectangle et losange à la fois.
- Piège majeur : un seul angle connu d'un parallélogramme suffit pour trouver les trois autres.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Géométrie (Champ 1)
* **Type :** Propriété

> FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Les quadrilatères](https://fr.khanacademy.org) (rechercher « quadrilatères particuliers »)
* [Wikipédia — Quadrilatère](https://fr.wikipedia.org/wiki/Quadrilat%C3%A8re)
* [Wikipédia — Parallélogramme](https://fr.wikipedia.org/wiki/Parall%C3%A9logramme)
* [maths-et-tiques — Quadrilatères particuliers](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Somme des angles d'un quadrilatère](sum-of-quadrilateral-angles.md)
- [Somme des angles d'un triangle](sum-of-triangle-angles.md)
- [Propriétés des triangles](triangle-properties.md)
- [Symétrie axiale](axial-symmetry.md)
- [Symétrie centrale](central-symmetry.md)
- [Aire du parallélogramme](parallelogram-area.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 20** — Dans la figure ci-dessous, les amplitudes des angles ne sont pas respectées. $ABCD$ est un parallélogramme ($A$ au-dessus de $D$, $B$ au-dessus de $C$). Les points $D$, $C$ et $E$ sont alignés, $E$ étant à droite de $C$. L'angle $ADC$ en $D$ vaut $65^\circ$ et l'angle en $E$ est droit ($BEC = 90^\circ$). DÉTERMINE, sans mesurer, l'amplitude des angles $BAD$ et $CBE$.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="620" height="400" viewBox="0 0 620 400">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="240.0,150.0 460.0,150.0 340.0,320.0 120.0,320.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="120.0" y1="320.0" x2="460.0" y2="320.0" stroke="currentColor" stroke-width="2" stroke-dasharray="6,5"/>
<line x1="460.0" y1="150.0" x2="460.0" y2="320.0" stroke="currentColor" stroke-width="2"/>
<polygon points="460.0,320.0 460.0,306.0 446.0,306.0 446.0,320.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<path d="M 145.8 283.1 A 45.0 45.0 0 0 1 165.0 320.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="173.0" y="292.0" text-anchor="middle" font-size="15" font-style="normal">65°</text>
<text x="226.0" y="142.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="446.0" y="142.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
<text x="326.0" y="312.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="106.0" y="312.0" text-anchor="middle" font-size="16" font-style="normal">D</text>
<text x="446.0" y="312.0" text-anchor="middle" font-size="16" font-style="normal">E</text>
</g>
</svg>
</div>

*Réponse :* $|BAD| = 115^\circ$ ; $|CBE| = 25^\circ$

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
