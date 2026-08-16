# Volume du cylindre

## Objectif d'apprentissage

Calculer le volume d'un cylindre droit à partir du rayon de sa base et de sa hauteur, convertir des unités de volume, et résoudre des problèmes concrets de contenance (bouteilles, canettes, cuves).

---

## Prérequis

- [Aire du rectangle](rectangle-area.md)
- [Aire du parallélogramme](parallelogram-area.md)
- [Volume du parallélépipède rectangle](rectangular-prism-volume.md)

---

## En bref

Un cylindre droit est un solide formé de deux disques parallèles reliés par une surface latérale. Son volume s'obtient en multipliant l'aire de la base par la hauteur : $V = A_{base} \times h$, avec $A_{base} = \pi r^2$, soit $V = \pi r^2 h$. C'est la même idée que pour le pavé droit : base $×$ hauteur.

---

## Définition

### Définition précise

**Volume du cylindre droit :** pour un cylindre de rayon $r$ et de hauteur $h$ :

$$ V = A_{base} \times h = \pi r^2 h $$

**Unités :**
- Si $r$ et $h$ sont en centimètres, $V$ est en centimètres cubes $\text{cm}^3$.
- $1\ \text{dm}^3 = 1\ \text{L}$, $1\ \text{cm}^3 = 1\ \text{mL}$, $1\ \text{m}^3 = 1000\ \text{L}$.

**Hypothèses :** $r > 0$, $h > 0$, mesurés dans la même unité ; $V$ est le volume total du cylindre plein.
**Conclusion :** le volume est le produit de l'aire du disque de base par la hauteur.
**Preuve (idée) :** on empile $h$ couches de disques, comme on empilait des rectangles pour former le pavé droit ; le volume d'une couche est l'aire du disque $\pi r^2$.

---

## Pourquoi cette notion est-elle utile ?

- Elle donne la contenance des objets cylindriques du quotidien : canettes, bouteilles, pots, tuyaux, cuves à fuel.
- Elle généralise le volume du pavé droit : toute « colonne » de base $A$ et de hauteur $h$ a un volume $A \times h$.
- La conversion $\text{dm}^3 \leftrightarrow \text{L}$ relie directement le calcul géométrique à la vie réelle (litres de boisson).
- Elle est le préambule des volumes des solides de révolution étudiés plus tard (sphère, cône).

---

## Méthode

1. **Identifier** le rayon $r$ de la base et la hauteur $h$ (la hauteur est la distance entre les deux disques, perpendiculaire aux bases).
2. **Vérifier** que $r$ et $h$ sont dans la même unité ; convertir si nécessaire.
3. **Calculer l'aire de la base** : $\pi r^2$ (avec $\pi \approx 3{,}14$).
4. **Multiplier par la hauteur** : $V = \pi r^2 h$.
5. **Convertir** éventuellement le résultat ($\text{cm}^3 \rightarrow \text{L}$, etc.) et **vérifier** l'ordre de grandeur.

---

## Exemple 1 — Application directe

**Énoncé :** Un cylindre a un rayon de $5\ \text{cm}$ et une hauteur de $10\ \text{cm}$. Calculer son volume, avec $\pi \approx 3{,}14$.

**Résolution :**

$A_{base} = \pi r^2 = 3{,}14 \times 5^2 = 3{,}14 \times 25 = 78{,}5\ \text{cm}^2$

$V = A_{base} \times h = 78{,}5 \times 10 = 785\ \text{cm}^3$

**Vérification :** sans $\pi$, $r^2 h = 25 \times 10 = 250\ \text{cm}^3$ ; multiplier par $\pi \approx 3$ donne environ $750\ \text{cm}^3$, proche de $785\ \text{cm}^3$ — l'ordre de grandeur est bon.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une canette a un rayon intérieur de $3\ \text{cm}$ et une hauteur intérieure de $12\ \text{cm}$. Quelle est sa contenance en litres ?

**Résolution :**
- Modélisation : la canette est un cylindre de rayon $3\ \text{cm}$ et de hauteur $12\ \text{cm}$.
- Aire de la base : $\pi \times 3^2 = 3{,}14 \times 9 = 28{,}26\ \text{cm}^2$.
- Volume : $28{,}26 \times 12 = 339{,}12\ \text{cm}^3$.
- Conversion : $1\ \text{cm}^3 = 1\ \text{mL}$, donc $339{,}12\ \text{mL} \approx 0{,}34\ \text{L}$.
- Vérification : une canette standard contient environ $33\ \text{cl} = 0{,}33\ \text{L}$ ; $0{,}34\ \text{L}$ est très proche, le modèle et les calculs sont plausibles.

---

## Erreurs fréquentes

- **Confondre rayon et diamètre** : utiliser $r = 6$ au lieu de $r = 3$ dans la canette quadruple l'aire de la base.
- **Oublier le carré du rayon** : $\pi r^2 h$, pas $\pi r h$ ni $\pi r h^2$.
- **Mélanger $r$ et $h$ dans des unités différentes** : rayon en cm et hauteur en dm sans conversion donnent un volume faux.
- **Confondre $\text{cm}^3$ et L** : oublier que $1\ \text{dm}^3 = 1\ \text{L}$ et $1000\ \text{cm}^3 = 1\ \text{L}$.
- **Remplacer $\pi$ par un autre nombre au hasard** : utiliser $\pi \approx 3{,}14$ (ou la touche $\pi$ de la calculatrice), pas $3$ sauf si l'énoncé le précise.

---

## À retenir

- Formule : $V_{cylindre} = \pi r^2 h = A_{base} \times h$.
- $A_{base} = \pi r^2$ ; le rayon, pas le diamètre.
- Conversions : $1\ \text{dm}^3 = 1\ \text{L}$, $1\ \text{cm}^3 = 1\ \text{mL}$.
- Piège majeur : carré du rayon et unités cohérentes ($r$ et $h$ dans la même unité).
- Idée générale : volume $= $ aire de la base $×$ hauteur, comme pour le pavé droit.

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

* [Khan Academy — Volume d'un cylindre](https://fr.khanacademy.org) (rechercher « volume du cylindre »)
* [Wikipédia — Cylindre](https://fr.wikipedia.org/wiki/Cylindre)
* [Wikipédia — Cercle](https://fr.wikipedia.org/wiki/Cercle)
* [maths-et-tiques — Volume du cylindre](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Volume du parallélépipède rectangle](rectangular-prism-volume.md)
- [Aire du rectangle](rectangle-area.md)
- [Aire du parallélogramme](parallelogram-area.md)
- [Propriétés des agrandissements et réductions](scaling-properties.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2025

**Item 13** — Un cylindre a un rayon $r = 140$ cm et une hauteur $h = 2$ m ($V = \pi \cdot r^2 \cdot h$). (a) COCHE la valeur arrondie du volume de ce cylindre. (b) Si on double la hauteur du cylindre, son volume ... ?

*Réponse :* $12{,}3$ m³ ; est doublé ($V = \pi \cdot 1{,}4^2 \cdot 2 \approx 12{,}3$ m³ ; le volume est proportionnel à la hauteur).

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
