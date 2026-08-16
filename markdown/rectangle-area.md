# Aire du rectangle

## Objectif d'apprentissage

Calculer l'aire d'un rectangle à partir de sa longueur et de sa largeur, convertir des unités d'aire, et résoudre des problèmes concrets de recouvrement (carrelage, papier peint, terrain).

---

## Prérequis

- [Proportionnalité directe](direct-proportionality.md)
- [Commutativité](commutativity.md)

---

## En bref

L'aire d'un rectangle est le nombre de carreaux unités qui le remplissent. Un rectangle de $L$ sur $l$ contient $L$ colonnes de $l$ carreaux, donc $A = L \times l$. C'est la formule d'aire la plus fondamentale : toutes les autres aires (triangle, parallélogramme...) s'y ramènent.

---

## Définition

### Définition précise

**Aire du rectangle :** le nombre de carrés unités (de côté 1) nécessaires pour recouvrir la surface. Pour un rectangle de longueur $L$ et de largeur $l$ :

$$ A = L \times l $$

**Unités :**
- Si $L$ et $l$ sont en centimètres, $A$ est en centimètres carrés $\text{cm}^2$.
- Conversions : $1\ \text{dm}^2 = 100\ \text{cm}^2$, $1\ \text{m}^2 = 100\ \text{dm}^2 = 10\,000\ \text{cm}^2$.

**Cas particulier :** carré de côté $c$ : $A = c^2$.

**Hypothèses :** $L > 0$, $l > 0$, mesurés dans la même unité de longueur.
**Conclusion :** l'aire vaut le produit $L \times l$, en unité carrée (unité de longueur au carré).
**Preuve (idée) :** on quadrille le rectangle en $L$ colonnes et $l$ rangées de carrés unités ; le produit $L \times l$ compte exactement tous les carreaux.

---

## Pourquoi cette notion est-elle utile ?

- Elle donne une réponse chiffrée à « combien de surface ? » : surface d'un sol, d'un mur, d'une parcelle.
- Par la commutativité, $L \times l = l \times L$ : peu importe dans quel ordre on prend les dimensions.
- Elle est le point de départ de toutes les autres formules d'aire (parallélogramme, triangle) et du volume du pavé droit ($A_{base} \times h$).
- En FWB, elle se construit d'abord par comptage de carreaux sur quadrillage, ce qui donne du sens au produit.

---

## Méthode

1. **Identifier** longueur et largeur, et vérifier qu'elles sont exprimées dans la même unité.
2. **Convertir** si nécessaire l'une des deux dimensions dans l'unité de l'autre (ex. : passer de mètres en centimètres).
3. **Appliquer** $A = L \times l$.
4. **Exprimer** le résultat dans l'unité carrée correspondante ($\text{cm}^2$, $\text{m}^2$...).
5. **Vérifier** l'ordre de grandeur : une aire de $20\ \text{m}^2$ pour une pièce de $4\ \text{m} \times 5\ \text{m}$ est raisonnable, pas $20\ \text{cm}^2$.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer l'aire d'un rectangle de $8\ \text{cm}$ de long et $5\ \text{cm}$ de large.

**Résolution :**

$A = L \times l = 8 \times 5 = 40\ \text{cm}^2$

**Vérification :** sur un quadrillage en carreaux de $1\ \text{cm}$, on compte $8$ colonnes de $5$ carreaux, soit $40$ carreaux ; la même aire s'obtient avec $5 \times 8$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une salle rectangulaire mesure $6\ \text{m}$ sur $4\ \text{m}$. On veut la carreler avec des carreaux carrés de $50\ \text{cm}$ de côté. Combien de carreaux faut-il ?

**Résolution :**
- Modélisation : aire de la salle : $A_{salle} = 6 \times 4 = 24\ \text{m}^2$.
- Aire d'un carreau : côté $50\ \text{cm} = 0{,}5\ \text{m}$, donc $A_{carreau} = 0{,}5 \times 0{,}5 = 0{,}25\ \text{m}^2$.
- Nombre de carreaux : $24 \div 0{,}25 = 96$ carreaux.
- Vérification : $96 \times 0{,}25 = 24\ \text{m}^2$ ; en rangeant $12$ carreaux sur la longueur ($6 \div 0{,}5 = 12$) et $8$ sur la largeur ($4 \div 0{,}5 = 8$), on obtient bien $12 \times 8 = 96$ carreaux.

---

## Erreurs fréquentes

- **Additionner les côtés au lieu de les multiplier** : $L + l$ donne un périmètre partiel, pas une aire ; l'aire est un produit.
- **Mélanger les unités** : $L$ en mètres et $l$ en centimètres multipliés directement faussent le résultat d'un facteur $100$.
- **Oublier l'unité carrée** : une aire s'exprime en $\text{m}^2$, $\text{cm}^2$, jamais en $\text{m}$ ou $\text{cm}$.
- **Confondre $1\ \text{m}^2$ et $100\ \text{cm}^2$** : $1\ \text{m}^2 = 10\,000\ \text{cm}^2$ car $1\ \text{m} = 100\ \text{cm}$.
- **Prendre la diagonale comme dimension** : la formule $L \times l$ utilise les deux côtés perpendiculaires, pas la diagonale.

---

## À retenir

- Formule : $A_{rectangle} = L \times l$, avec $L$ et $l$ dans la même unité.
- Carré : $A = c^2$.
- L'aire se mesure en unités carrées ($\text{cm}^2$, $\text{m}^2$).
- Piège majeur : toujours convertir les dimensions dans une même unité avant de multiplier.
- Notion suivante : l'[aire du parallélogramme](parallelogram-area.md), qui se ramène à celle du rectangle.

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

* [Khan Academy — Aire d'un rectangle](https://fr.khanacademy.org) (rechercher « aire du rectangle »)
* [Wikipédia — Aire (géométrie)](https://fr.wikipedia.org/wiki/Aire_%28g%C3%A9om%C3%A9trie%29)
* [Wikipédia — Rectangle](https://fr.wikipedia.org/wiki/Rectangle)
* [maths-et-tiques — Aire du rectangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Aire du parallélogramme](parallelogram-area.md)
- [Aire du triangle](triangle-area.md)
- [Volume du parallélépipède rectangle](rectangular-prism-volume.md)
- [Propriétés des agrandissements et réductions](scaling-properties.md)
- [Proportionnalité directe](direct-proportionality.md)
- [Commutativité](commutativity.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2025

**Item 16** — Dans les figures ci-dessous, les mesures ne sont pas respectées : un carré de côté $x + 4$ ; un rectangle de dimensions $3x + 8$ et $2$ ; un rectangle de dimensions $x + 2$ et $x$. Margaux dit : « Si $x = 2$, l'aire du carré est égale à la somme des aires des deux rectangles ». JUSTIFIE par des calculs que Margaux a raison.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="320" viewBox="0 0 680 320">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="50.0,70.0 230.0,70.0 230.0,250.0 50.0,250.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="140.0" y="58.0" text-anchor="middle" font-size="15" font-style="normal">x + 4</text>
<text x="240.0" y="160.0" text-anchor="start" font-size="15" font-style="normal">x + 4</text>
<text x="140.0" y="285.0" text-anchor="middle" font-size="13" font-style="italic">carré</text>
<polygon points="300.0,70.0 610.0,70.0 610.0,110.0 300.0,110.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="455.0" y="58.0" text-anchor="middle" font-size="15" font-style="normal">3x + 8</text>
<text x="620.0" y="95.0" text-anchor="start" font-size="15" font-style="normal">2</text>
<text x="455.0" y="135.0" text-anchor="middle" font-size="13" font-style="italic">rectangle 1</text>
<polygon points="300.0,150.0 470.0,150.0 470.0,270.0 300.0,270.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="385.0" y="138.0" text-anchor="middle" font-size="15" font-style="normal">x + 2</text>
<text x="480.0" y="215.0" text-anchor="start" font-size="15" font-style="normal">x</text>
<text x="385.0" y="295.0" text-anchor="middle" font-size="13" font-style="italic">rectangle 2</text>
</g>
</svg>
</div>

*Réponse :* Pour $x = 2$ : aire du carré $= (2 + 4)^2 = 36$ ; somme des aires des rectangles $= (3 \cdot 2 + 8) \cdot 2 + (2 + 2) \cdot 2 = 14 \cdot 2 + 4 \cdot 2 = 28 + 8 = 36$. Donc $36 = 36$, Margaux a raison.

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
