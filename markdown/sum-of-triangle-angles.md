# Somme des angles d'un triangle

## Objectif d'apprentissage

Calculer le troisième angle d'un triangle lorsque les deux autres sont connus, déterminer les angles d'un triangle isocèle ou rectangle, et contrôler la cohérence des mesures angulaires d'une figure triangulaire.

---

## Prérequis

- [Propriétés des angles et parallèles](angles-and-parallels.md)
- [Propriétés des triangles](triangle-properties.md)

---

## En bref

Dans n'importe quel triangle, la somme des trois angles intérieurs vaut toujours $180^\circ$ (soit $\pi$ radians). Si on connaît deux angles, le troisième s'obtient par une simple soustraction : c'est l'outil de calcul angulaire le plus utilisé en géométrie plane. C'est aussi une propriété de démonstration : on la justifie par une parallèle et des angles alternes-internes.

---

## Définition

### Définition précise

**Théorème :** Soit un triangle $ABC$. Si on note $\hat A$, $\hat B$, $\hat C$ ses angles intérieurs, alors :

$$ \hat A + \hat B + \hat C = 180^\circ = \pi\ \text{rad} $$

**Hypothèses :** $ABC$ est un triangle quelconque du plan ; la somme ne dépend ni de la forme ni de la taille du triangle (il s'applique aux triangles rectangles, isocèles, équilatéraux, obtusangles...).
**Conclusion :** la somme des trois angles intérieurs est constante, égale à $180^\circ$.
**Preuve (idée) :** on trace par un sommet, par exemple $A$, la parallèle à la droite $BC$. Les angles alternes-internes qu'elle forme avec les côtés $AB$ et $AC$ sont respectivement égaux à $\hat B$ et $\hat C$. Les trois angles $\hat B$, $\hat A$ et $\hat C$ se retrouvent alors alignés le long de cette droite, et une demi-droite ouverte mesure $180^\circ$.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet de calculer un angle manquant dès que deux autres sont connus : un seul relevé de mesures ne suffit jamais.
- Elle sert à démontrer la somme des angles d'un quadrilatère ($360^\circ$), en découpant le quadrilatère en deux triangles.
- Elle est indispensable pour reconnaître et utiliser les triangles isocèles (angles à la base égaux) et rectangles (les deux angles aigus complémentaires).
- En FWB, elle est l'une des premières propriétés de démonstration : elle apprend à organiser un raisonnement avec hypothèse, conclusion et vérification.
- Elle sert de contrôle des mesures : si trois angles relevés sur un triangle ne totalisent pas $180^\circ$, une erreur de lecture s'est nécessairement glissée.
- En navigation et en topographie, connaître deux angles suffit pour orienter la figure et déduire le troisième, sans revenir sur le terrain.

---

## Méthode

1. **Identifier** les angles connus du triangle (deux angles suffisent, mais si le triangle est isocèle ou rectangle, utiliser les propriétés particulières).
2. **Additionner** les deux angles connus.
3. **Soustraire** cette somme de $180^\circ$ : le résultat est le troisième angle.
4. **Vérifier** que la somme des trois angles vaut bien $180^\circ$ et que chaque angle est strictement compris entre $0^\circ$ et $180^\circ$.

---

## Exemple 1 — Application directe

**Énoncé :** Dans le triangle $ABC$, on sait que $\hat A = 65^\circ$ et $\hat B = 45^\circ$. Calculer $\hat C$.

**Résolution :**

$\hat A + \hat B = 65^\circ + 45^\circ = 110^\circ$

$\hat C = 180^\circ - 110^\circ = 70^\circ$

**Vérification :** $65^\circ + 45^\circ + 70^\circ = 180^\circ$. Les trois angles sont bien positifs, le résultat est cohérent.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une enseigne triangulaire isocèle a pour angle au sommet $40^\circ$. Quels sont les deux angles à la base ?

**Résolution :**
- Modélisation : le triangle est isocèle, donc les deux angles à la base sont égaux ; on les note $b$.
- La somme des angles vaut $180^\circ$ : $40^\circ + b + b = 180^\circ$.
- Donc $2b = 180^\circ - 40^\circ = 140^\circ$, d'où $b = 140^\circ \div 2 = 70^\circ$.
- Vérification : $70^\circ + 70^\circ + 40^\circ = 180^\circ$ ; une base de $70^\circ$ avec un sommet de $40^\circ$ donne bien une figure d'aspect régulier.

---

## Erreurs fréquentes

- **Soustraire d'un angle connu au lieu de $180^\circ$** : on calcule $90^\circ - 65^\circ$ alors qu'il faut $180^\circ - 65^\circ$. La somme totale, pas un angle particulier, vaut $180^\circ$.
- **Oublier de diviser par 2 dans un triangle isocèle** : si l'angle au sommet est $40^\circ$, les deux angles à la base valent chacun $70^\circ$, pas $140^\circ$.
- **Croire que la somme vaut $90^\circ$** : c'est vrai seulement pour les deux angles aigus d'un triangle rectangle, pas pour le triangle complet.
- **Confondre angle intérieur et angle extérieur** : l'angle extérieur vaut $180^\circ$ moins l'angle intérieur adjacent, il ne se soustrait pas de la somme totale.
- **Résultat impossible** : annoncer un angle de $200^\circ$ ou négatif — signe d'une addition ou soustraction erronée ; la relecture de la somme doit toujours redonner $180^\circ$.
- **Oublier de soustraire de $180^\circ$** : quand les deux angles connus totalisent déjà $110^\circ$, le troisième vaut $70^\circ$, pas $110^\circ$.
- **Croire que la règle dépend de la taille** : la somme vaut $180^\circ$ pour tous les triangles, du plus petit au plus grand ; seuls les angles, pas la forme ni la taille, interviennent.

---

## À retenir

- Dans tout triangle : $\hat A + \hat B + \hat C = 180^\circ$.
- Application : deux angles connus suffisent pour trouver le troisième.
- Triangle isocèle : angle au sommet $= 180^\circ - 2\times$ angle à la base.
- Triangle équilatéral : chaque angle vaut $60^\circ$.
- Triangle rectangle : les deux angles aigus sont complémentaires (somme $90^\circ$).
- Piège majeur : vérifier toujours que la somme redonne $180^\circ$.
- Angle extérieur : il vaut $180^\circ$ moins l'angle intérieur adjacent, et il est égal à la somme des deux angles intérieurs éloignés.
- Application en chaîne : dans une figure composée de plusieurs triangles, calculer les angles les uns après les autres en réutilisant chaque résultat.
- Notations : $\hat A$, $\hat B$, $\hat C$ désignent les angles aux sommets $A$, $B$, $C$ ; on ne confond jamais angle et longueur de côté.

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

* [Khan Academy — La somme des angles d'un triangle](https://fr.khanacademy.org) (rechercher « somme des angles d'un triangle »)
* [Wikipédia — Triangle](https://fr.wikipedia.org/wiki/Triangle)
* [maths-et-tiques — Somme des angles d'un triangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Somme des angles d'un quadrilatère](sum-of-quadrilateral-angles.md)
- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des angles et parallèles](angles-and-parallels.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2025

**Item 12** — Dans la figure ci-dessous, les amplitudes des angles ne sont pas respectées. $E$ est l'intersection des diagonales du quadrilatère $ADCB$. On sait que $|AEB| = |DEC| = 75^\circ$ et que l'angle en $B$ vaut $15^\circ$. JUSTIFIE chaque étape du raisonnement qui permet d'affirmer que l'angle $BAE$ est droit : (première étape) $|AEB| = |DEC| = 75^\circ$ car ... ; (deuxième étape) $|BAE| = 90^\circ$ car ...

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="560" height="400" viewBox="0 0 560 400">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="244.0,335.0 167.0,135.0 316.0,65.0 393.0,265.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="244.0" y1="335.0" x2="316.0" y2="65.0" stroke="currentColor" stroke-width="2"/>
<line x1="167.0" y1="135.0" x2="393.0" y2="265.0" stroke="currentColor" stroke-width="2"/>
<path d="M 314.7 219.9 A 40.0 40.0 0 0 1 269.7 238.7" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="302.0" y="254.0" text-anchor="middle" font-size="15" font-style="normal">75°</text>
<path d="M 245.3 180.1 A 40.0 40.0 0 0 1 290.4 161.4" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="258.0" y="146.0" text-anchor="middle" font-size="15" font-style="normal">75°</text>
<path d="M 361.3 279.9 A 35.0 35.0 0 0 1 362.7 247.6" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="343.0" y="263.0" text-anchor="middle" font-size="15" font-style="normal">15°</text>
<text x="232.0" y="329.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="155.0" y="129.0" text-anchor="middle" font-size="16" font-style="normal">D</text>
<text x="304.0" y="59.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="381.0" y="259.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
<text x="288.0" y="214.0" text-anchor="middle" font-size="16" font-style="normal">E</text>
</g>
</svg>
</div>

*Réponse :* $|AEB| = |DEC| = 75^\circ$ car ce sont des angles opposés par le sommet ; $|BAE| = 90^\circ$ car la somme des amplitudes des angles d'un triangle vaut $180^\circ$ : $180 - 75 - 15 = 90$.

**Item 21** — COMPLÈTE le tableau des angles du triangle $ABC$ : Triangle 1 : $|\hat{C}| = 70^\circ$, triangle isocèle en $C$ → $|\hat{A}| = ?$, $|\hat{B}| = ?$ ; Triangle 2 : $|\hat{B}| = 30^\circ$, triangle rectangle en $A$ → $|\hat{A}| = ?$, $|\hat{C}| = ?$.

*Réponse :* Triangle 1 : $|\hat{A}| = 55^\circ$, $|\hat{B}| = 55^\circ$ (base du triangle isocèle en $C$ : $\dfrac{180 - 70}{2}$) ; Triangle 2 : $|\hat{A}| = 90^\circ$, $|\hat{C}| = 60^\circ$ ($180 - 90 - 30$).


### 2026

**Item 19** — La figure ci-dessous a été tracée à main levée. Le triangle $ABC$ a un angle de $38°$ en $A$ et de $68°$ en $C$. Le triangle $BCD$ est isocèle rectangle en $D$ et l'angle $DBE$ vaut $60°$. JUSTIFIE les égalités suivantes : (a) $|ABC| = 74°$ ; (b) $|CBD| = 45°$ ; (c) les points $A$, $B$ et $E$ ne sont pas alignés.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="720" height="410" viewBox="0 0 720 410">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="140.0,380.0 300.0,380.0 100.0,140.0" fill="none" stroke="currentColor" stroke-width="2"/>
<polygon points="300.0,380.0 100.0,140.0 300.0,140.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="300.0" y1="380.0" x2="620.0" y2="380.0" stroke="currentColor" stroke-width="2"/>
<polygon points="300.0,140.0 286.0,140.0 286.0,154.0 300.0,154.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<line x1="296.0" y1="300.0" x2="304.0" y2="300.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="296.0" y1="220.0" x2="304.0" y2="220.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="166.7" y1="136.0" x2="166.7" y2="144.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="233.3" y1="136.0" x2="233.3" y2="144.0" stroke="currentColor" stroke-width="1.5"/>
<path d="M 132.6 335.6 A 45.0 45.0 0 0 1 185.0 380.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="180.0" y="333.0" text-anchor="middle" font-size="15" font-style="normal">38°</text>
<path d="M 125.6 170.7 A 40.0 40.0 0 0 1 106.6 179.5" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="123.0" y="190.0" text-anchor="middle" font-size="15" font-style="normal">68°</text>
<path d="M 300.0 330.0 A 50.0 50.0 0 0 1 350.0 380.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="348.0" y="332.0" text-anchor="middle" font-size="15" font-style="normal">60°</text>
<text x="128.0" y="374.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="288.0" y="374.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
<text x="88.0" y="134.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="288.0" y="134.0" text-anchor="middle" font-size="16" font-style="normal">D</text>
<text x="608.0" y="374.0" text-anchor="middle" font-size="16" font-style="normal">E</text>
</g>
</svg>
</div>

*Réponse :* $|ABC| = 74°$ car la somme des amplitudes des angles d'un triangle vaut 180° : $180° - 68° - 38° = 74°$ ; $|CBD| = 45°$ car les angles à la base d'un triangle isocèle rectangle mesurent 45° : $(180° - 90°) \div 2 = 45°$ ; les points $A$, $B$ et $E$ ne sont pas alignés car $74° + 45° + 60° = 179° \neq 180°$ (l'angle $ABE$ n'est pas un angle plat).

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
