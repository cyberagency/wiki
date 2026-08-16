# Volume du parallélépipède rectangle

## Objectif d'apprentissage

Calculer le volume d'un parallélépipède rectangle (pavé droit) à partir de ses trois dimensions, convertir des unités de volume, et résoudre des problèmes concrets de contenance.

---

## Prérequis

- [Aire du rectangle](rectangle-area.md)
- [Aire du parallélogramme](parallelogram-area.md)
- [Propriétés des puissances](power-properties.md)

---

## En bref

Un parallélépipède rectangle est un solide dont toutes les faces sont des rectangles et dont les arêtes sont perpendiculaires deux à deux. Si $L$ est la longueur, $l$ la largeur et $h$ la hauteur (toutes dans la même unité), alors $V = L \times l \times h$.

---

## Définition

### Définition précise

Soit un pavé droit dont les arêtes issues d'un même sommet mesurent $L$, $l$, $h$ (en cm par exemple), avec $L>0$, $l>0$, $h>0$.

> **Définition :** Le volume $V$ est le nombre de cubes unités de côté 1 qui remplissent le solide. Pour un pavé droit :
> 
> $$ V = L \times l \times h $$

**Unités :**
- Si $L,l,h$ en mètres, $V$ en mètres cubes $\text{m}^3$.
- $1\,\text{dm}^3 = 1\,\text{L}$ (litre), $1\,\text{cm}^3 = 1\,\text{mL}$, $1\,\text{m}^3 = 1000\,\text{L}$.

**Cas particulier :** Cube de côté $c$ : $V = c^3$.

---

## Pourquoi cette notion est-elle utile ?

### Pourquoi cette formule ?

- Elle généralise l'aire : aire du rectangle = $L \times l$, puis on empile $h$ couches.
- Elle permet de passer d'une mesure linéaire à une mesure de contenance, essentielle en sciences, technologie et vie quotidienne (remplissage, déménagement, dosage).
- Elle est le fondement pour les volumes des prismes droits : $V = A_{base} \times h$, dont le pavé est le cas le plus simple.
- En FWB, elle est introduite dès le début du secondaire pour construire le sens des grandeurs et des unités composées.

---

## Méthode

### Méthode de calcul

1. **Identifier** les trois dimensions perpendiculaires. Vérifier qu'elles correspondent bien au même solide et qu'elles sont en unités cohérentes.
2. **Convertir** si nécessaire dans une même unité de longueur (ex : cm).
3. **Appliquer** $V = L \times l \times h$.
4. **Convertir** le résultat dans l'unité demandée ($\text{cm}^3 \rightarrow \text{L}$, etc.).
5. **Vérifier** l'ordre de grandeur : le volume doit être plus grand que chaque dimension prise isolément si $>1$, et l'unité doit être cubique.

**Schéma mental :** Base rectangulaire $A = L \times l$, extrusion verticale $h$.

---

### Exemple 1 — Calcul direct

Un aquarium a pour dimensions intérieures $L=80\,\text{cm}$, $l=35\,\text{cm}$, $h=40\,\text{cm}$.

$$ V = 80 \times 35 \times 40 = 112\,000\,\text{cm}^3 $$

Conversion : $1\,\text{L}=1000\,\text{cm}^3$ donc $V=112\,\text{L}$.

L'aquarium contient 112 litres si rempli à ras bord.

---

### Exemple 2 — Problème inverse et unités

On verse $60\,\text{L}$ d'eau dans un bac pavé de base $50\,\text{cm} \times 40\,\text{cm}$. Quelle hauteur d'eau ?

$60\,\text{L}=60\,000\,\text{cm}^3$.

$A_{base}=50 \times 40 = 2000\,\text{cm}^2$.

$h = V / A_{base} = 60\,000 / 2000 = 30\,\text{cm}$.

**Piège évité :** ne pas mélanger $\text{cm}$ et $\text{m}$ sans conversion.

---

### Erreurs fréquentes

- **Mélanger aire et volume** : répondre $L \times l$ au lieu de $L \times l \times h$.
- **Unités incohérentes** : $L$ en m, $l$ en cm, produit direct sans conversion → résultat faux d'un facteur 100.
- **Confondre $\text{cm}^3$ et mL** : oublier que $1\,\text{cm}^3 = 1\,\text{mL}$ mais $1\,\text{m}^3 = 1\,000\,\text{dm}^3$.
- **Cube vs pavé** : utiliser $c^3$ alors que $L \neq l$.
- **Ordre de grandeur absurde** : annoncer $112\,000\,\text{L}$ au lieu de $112\,\text{L}$ par oubli de conversion.

---

### À retenir

- Définition : $V_{pavé}=L \times l \times h$, trois dimensions perpendiculaires, même unité.
- Cube : $V=c^3$.
- Conversions : $1\,\text{m}^3=1000\,\text{dm}^3=1\,000\,000\,\text{cm}^3$, $1\,\text{dm}^3=1\,\text{L}$.
- Méthode : base $\times$ hauteur, vérifier unités.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Grandeurs
* **Type :** Formule

> FWB : Programme S1

Aucune affirmation CEB/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Volume du parallélépipède rectangle](https://fr.khanacademy.org)
* [Wikipédia — Volume du parallélépipède rectangle](https://fr.wikipedia.org/wiki/Volume_du_parallélépipède_rectangle)
* [CEB](https://www.enseignement.be/epreuves-ceb-versions-standards)
* [CE1D](https://www.enseignement.be/epreuves-ce1d-mathematiques-standard)
* [CESS](https://www.enseignement.be/cess)

---

## Liens avec d'autres notions

- [Volume du cylindre](cylinder-volume.md)
- [Aire du rectangle](rectangle-area.md)
- [Aire du parallélogramme](parallelogram-area.md)
- [Aire du triangle](triangle-area.md)
- [Propriétés des puissances](power-properties.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2024

**Item 16** — Le solide 1 est un prisme droit à base carrée (côté 4 cm, hauteur 10 cm). Ce prisme a été coupé, en suivant les traits bleus, pour obtenir le prisme à base triangulaire (solide 2). CALCULE, en cm³, le volume du solide 2. ÉCRIS tous tes calculs.

*Réponse :* $80$ cm³ (volume du solide 1 : $4 \cdot 4 \cdot 10 = 160$ cm³ ; le solide 2 en est la moitié : $160 \div 2 = 80$ cm³ ; ou aire de la face triangulaire $8$ cm² $\times 10 = 80$ cm³).

---

## Retour

[Vue d'ensemble](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
