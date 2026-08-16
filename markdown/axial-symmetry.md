# Symétrie axiale

## Objectif d'apprentissage

Construire le symétrique d'un point, d'un segment et d'une figure par rapport à une droite (axe de symétrie), et reconnaître les figures qui possèdent un axe de symétrie.

---

## Prérequis

- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)

---

## En bref

Deux figures sont symétriques par rapport à une droite $d$ si on peut les superposer par un « pliage » le long de $d$. Chaque point et son image sont situés de part et d'autre de l'axe, à égale distance, et le segment qui les relie est perpendiculaire à l'axe. C'est la symétrie du miroir.

---

## Définition

### Définition précise

**Symétrie axiale par rapport à la droite $d$ :** à un point $M$, on associe le point $M'$, image de $M$, tel que :

- $d$ est la **médiatrice** du segment $[MM']$ : $d$ passe par le milieu de $[MM']$ et lui est perpendiculaire ;
- si $M$ est sur $d$, alors $M' = M$ (l'axe est laissé fixe).

La droite $d$ s'appelle l'**axe de symétrie**.

**Propriétés :** la symétrie axiale conserve les distances, les angles et les aires ; elle transforme une droite en une droite, un segment en un segment de même longueur, un cercle en un cercle de même rayon. Elle inverse le sens d'orientation des figures (une lettre $\mathbf{b}$ devient $\mathbf{d}$ par un pliage vertical).

**Hypothèses :** $d$ est une droite donnée, $M$ un point quelconque du plan.
**Conclusion :** il existe un point unique $M'$ vérifiant les conditions ci-dessus.
**Preuve (idée) :** la construction à l'équerre (perpendiculaire à $d$) et au compas (report de la distance de part et d'autre) garantit que $d$ est bien la médiatrice de $[MM']$.

---

## Pourquoi cette notion est-elle utile ?

- Elle modélise le pliage et le miroir : plier une feuille le long de l'axe superpose exactement la figure et son image.
- Elle permet de compléter une figure incomplète (papillon, lettre, logo) dont on connaît une moitié.
- De nombreuses figures ont des axes de symétrie : le triangle isocèle en a un, le rectangle deux, le carré quatre, le cercle une infinité.
- Elle prépare la symétrie centrale et les transformations du plan, et intervient dans la construction des polygones réguliers.

---

## Méthode

1. **Tracer** la perpendiculaire à l'axe $d$ passant par $M$ ; noter $I$ son pied sur $d$.
2. **Reporter** la distance $IM$ de l'autre côté de $d$ avec le compas : le point $M'$ obtenu vérifie $IM' = IM$.
3. **Répéter** pour chaque sommet de la figure à transformer.
4. **Relier** les images des sommets dans le même ordre : on obtient la figure symétrique.
5. **Vérifier** : l'axe $d$ doit être la médiatrice de chaque segment reliant un point à son image, et les longueurs des côtés doivent être conservées.

---

## Exemple 1 — Application directe

**Énoncé :** Un point $M$ est situé à $3\ \text{cm}$ de l'axe de symétrie $d$. Construire son image $M'$ et préciser la distance entre $M$ et $M'$.

**Résolution :**

On trace la perpendiculaire à $d$ passant par $M$ ; elle coupe $d$ en $I$, avec $IM = 3\ \text{cm}$.

On reporte $3\ \text{cm}$ de l'autre côté de $d$ : $M'$ est le point de la perpendiculaire tel que $IM' = 3\ \text{cm}$.

$MM' = IM + IM' = 3 + 3 = 6\ \text{cm}$.

**Vérification :** l'axe $d$ coupe $[MM']$ en son milieu ($I$) et lui est perpendiculaire, donc $d$ est bien la médiatrice de $[MM']$ ; la distance totale est le double de la distance à l'axe.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un triangle $ABC$ est symétrique d'un triangle $A'B'C'$ par rapport à une droite $d$. On sait que $AB = 5\ \text{cm}$ et que l'angle en $A$ vaut $40^\circ$. Que vaut $A'B'$ ? Que vaut l'angle en $A'$ ?

**Résolution :**
- Modélisation : la symétrie axiale conserve les longueurs et les angles.
- Donc $A'B' = AB = 5\ \text{cm}$ et l'angle en $A'$ vaut $40^\circ$.
- Vérification : en pliant la feuille le long de $d$, le côté $AB$ se superpose exactement à $A'B'$ et l'angle se superpose à lui-même ; les mesures sont donc identiques.

---

## Erreurs fréquentes

- **Confondre perpendiculaire et parallèle à l'axe** : $MM'$ doit être perpendiculaire à $d$, pas parallèle.
- **Placer $M'$ du même côté de l'axe que $M$** : l'image est toujours de l'autre côté, sauf si $M$ est sur l'axe.
- **Oublier que les points de l'axe sont fixes** : un point sur $d$ a pour image lui-même.
- **Croire que l'image doit « pointer dans le même sens »** : la symétrie axiale inverse le sens ; un segment horizontal reste horizontal, mais un angle orienté s'inverse.
- **Prendre la médiane au lieu de la médiatrice** : c'est la médiatrice du segment $[MM']$ qui doit coïncider avec l'axe, pas une simple droite passant par le milieu.

---

## À retenir

- Image de $M$ par rapport à $d$ : $d$ médiatrice de $[MM']$, c'est-à-dire perpendiculaire et passant par le milieu.
- Points de l'axe : invariants.
- La symétrie axiale conserve distances, angles et aires ; elle inverse l'orientation.
- Piège majeur : l'image est toujours de l'autre côté de l'axe, à égale distance.
- Notion suivante : la [symétrie centrale](central-symmetry.md), un demi-tour autour d'un point.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Géométrie (Champ 1)
* **Type :** Transformation

FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — La symétrie axiale](https://fr.khanacademy.org) (rechercher « symétrie axiale »)
* [Wikipédia — Symétrie (transformation géométrique)](https://fr.wikipedia.org/wiki/Sym%C3%A9trie_%28transformation_g%C3%A9om%C3%A9trique%29)
* [maths-et-tiques — Symétrie axiale](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Symétrie centrale](central-symmetry.md)
- [Translation](translation.md)
- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 7** — La figure $A'B'C'D'E'F'$ est l'image de la figure $ABCDEF$ par une symétrie orthogonale. On sait que $|BC| = 2$. (a) JUSTIFIE par un invariant que $|B'C'| = 2$. (b) JUSTIFIE par un invariant que $E'D' \perp C'D'$.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="720" height="300" viewBox="0 0 720 300">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<line x1="360.0" y1="50.0" x2="360.0" y2="250.0" stroke="currentColor" stroke-width="2" stroke-dasharray="6,5"/>
<text x="370.0" y="60.0" text-anchor="middle" font-size="16" font-style="italic">d</text>
<polygon points="160.0,140.0 340.0,80.0 260.0,140.0 260.0,240.0 160.0,240.0 120.0,190.0" fill="none" stroke="currentColor" stroke-width="2"/>
<polygon points="560.0,140.0 380.0,80.0 460.0,140.0 460.0,240.0 560.0,240.0 600.0,190.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="315.7" y1="103.2" x2="310.9" y2="96.8" stroke="currentColor" stroke-width="1.5"/>
<line x1="289.1" y1="123.2" x2="284.3" y2="116.8" stroke="currentColor" stroke-width="1.5"/>
<line x1="409.1" y1="96.8" x2="404.3" y2="103.2" stroke="currentColor" stroke-width="1.5"/>
<line x1="435.7" y1="116.8" x2="430.9" y2="123.2" stroke="currentColor" stroke-width="1.5"/>
<text x="300.0" y="104.0" text-anchor="middle" font-size="14" font-style="normal">2</text>
<text x="420.0" y="104.0" text-anchor="middle" font-size="14" font-style="normal">2</text>
<polygon points="460.0,240.0 460.0,226.0 474.0,226.0 474.0,240.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="148.0" y="134.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="328.0" y="74.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
<text x="248.0" y="134.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="248.0" y="234.0" text-anchor="middle" font-size="16" font-style="normal">D</text>
<text x="148.0" y="234.0" text-anchor="middle" font-size="16" font-style="normal">E</text>
<text x="108.0" y="184.0" text-anchor="middle" font-size="16" font-style="normal">F</text>
<text x="572.0" y="134.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="392.0" y="74.0" text-anchor="middle" font-size="16" font-style="normal">'</text>
<text x="472.0" y="134.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
<text x="472.0" y="234.0" text-anchor="middle" font-size="16" font-style="normal">'</text>
<text x="572.0" y="234.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="612.0" y="184.0" text-anchor="middle" font-size="16" font-style="normal">'</text>
</g>
</svg>
</div>

*Réponse :* Une symétrie orthogonale conserve les longueurs, donc $|B'C'| = |BC| = 2$ ; elle conserve la perpendicularité (et l'amplitude des angles), donc $E'D' \perp C'D'$.


### 2025

**Item 8** — Dans un repère orthonormé, on considère la symétrie orthogonale d'axe $y$ (l'axe vertical des ordonnées). DÉTERMINE les coordonnées de $B'$, image du point $B(5 ; -3)$, puis celles de $C'$, image du point $C(-56 ; 100)$.

*Réponse :* $B'( -5 ; -3)$ ; $C'(56 ; 100)$ (la symétrie orthogonale d'axe $y$ change le signe de l'abscisse).

**Item 30a** — La symétrie orthogonale d'axe $d$ applique le rectangle $ABCD$ sur le rectangle $EFGH$. L'aire du rectangle $ABCD$ vaut 20 et un des côtés mesure 8. CALCULE la distance $|EF|$. ÉCRIS tous tes calculs.

*Réponse :* $|EF| = 2{,}5$ ($|EF| = 20 \div 8 = 2{,}5$ ; la symétrie conserve les longueurs).

**Item 30b** — CITE un des invariants qui permet de justifier ta démarche (symétrie orthogonale d'axe $d$ appliquant $ABCD$ sur $EFGH$).

*Réponse :* La symétrie orthogonale conserve les distances (longueurs des segments) ; c'est une isométrie, elle conserve aussi les aires.

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
