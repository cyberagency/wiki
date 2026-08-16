# Règles d'équivalence des équations

## Objectif d'apprentissage

Reconnaître deux équations équivalentes, transformer une équation du premier degré en équations équivalentes de plus en plus simples en appliquant les règles d'addition/soustraction et de multiplication/division d'un même nombre, et résoudre ainsi l'équation en vérifiant la solution obtenue.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Distributivité](distributivity.md)
- [Commutativité](commutativity.md)
- [Associativité](associativity.md)

---

## En bref

Deux équations sont **équivalentes** si elles ont exactement les mêmes solutions. Pour résoudre, on transforme l'équation en équations équivalentes plus simples : on peut ajouter ou soustraire un même nombre aux deux membres, et multiplier ou diviser les deux membres par un même nombre **non nul**. Toute autre transformation (élever au carré, multiplier par une expression qui peut s'annuler) peut faire apparaître ou disparaître des solutions.

---

## Définition

### Définition précise

**Équations équivalentes :** deux équations à une inconnue $x$ sont équivalentes si tout nombre solution de l'une est solution de l'autre (même ensemble de solutions).

**Règle 1 (addition-soustraction) :** pour tout nombre $c$,
$$a = b \iff a + c = b + c$$
On peut ajouter ou soustraire un même nombre aux deux membres sans changer les solutions. « Transposer un terme » (le faire passer de l'autre côté en changeant de signe) est un raccourci de cette règle.

**Règle 2 (multiplication-division) :** pour tout nombre $c \neq 0$,
$$a = b \iff a \cdot c = b \cdot c$$
On peut multiplier ou diviser les deux membres par un même nombre **non nul** sans changer les solutions.

**Pourquoi $c \neq 0$ ?** Si on multiplie par $0$, on obtient $0 = 0$, toujours vraie : une équation fausse du type $5 = 7$ (aucune solution) deviendrait une équation vraie (une infinité de solutions). L'équivalence serait perdue. La division par $0$ est de toute façon impossible.

---

## Pourquoi cette notion est-elle utile ?

- **Résoudre toute équation du premier degré** : $2x - 3 = 5x + 9$ se ramène, par équivalences successives, à la forme $x = \ldots$
- **Isoler une grandeur dans une formule** : en sciences, on transforme $v = \dfrac{d}{t}$ en $t = \dfrac{d}{v}$ avec exactement ces deux règles.
- **Préparer la suite** : équations avec fractions (3e), systèmes d'équations (4e), inéquations — toutes reposent sur ces deux règles.
- **Donner un statut précis aux solutions** : l'équivalence garantit que la valeur trouvée est la solution, ni plus ni moins — c'est le « si et seulement si » de l'algèbre.

---

## Méthode

1. **Développer et réduire** : appliquer la distributivité et regrouper les termes semblables pour obtenir une équation simple.
2. **Regrouper** : amener tous les termes en $x$ dans un membre et tous les nombres dans l'autre, en appliquant la règle 1 (ajouter ou soustraire la même valeur aux deux membres).
3. **Isoler $x$** : diviser les deux membres par le coefficient de $x$ (règle 2), après avoir vérifié qu'il est non nul.
4. **Vérifier** : remplacer $x$ par la valeur trouvée dans l'équation d'origine et contrôler l'égalité.
5. **Contrôler les transformations** : chacune a-t-elle été une équivalence (aucune multiplication par $0$, aucune division par une expression qui peut s'annuler) ?

---

## Exemple 1 — Application directe

**Énoncé :** Résoudre $3x + 5 = 17$ en appliquant les règles d'équivalence.

**Résolution :**
1. On soustrait $5$ aux deux membres (règle 1) : $3x = 12$.
2. On divise les deux membres par $3$ (règle 2, $3 \neq 0$) : $x = 4$.
3. Conclusion : la solution est $4$.

**Vérification :** on remplace dans l'équation d'origine : $3 \times 4 + 5 = 12 + 5 = 17$. L'égalité est vraie : $4$ est bien solution.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Le périmètre d'un rectangle est de $34$ cm et sa longueur dépasse sa largeur de $5$ cm. Quelles sont les dimensions du rectangle ?

**Résolution :**
- Modélisation : on note $l$ la largeur et $l + 5$ la longueur. Le périmètre vérifie $2 \times (\text{largeur} + \text{longueur}) = 34$, donc $2\big((l+5)+l\big) = 34$.
- Calculs :
  - on réduit : $2(2l + 5) = 34$ ;
  - on divise par $2$ (règle 2) : $2l + 5 = 17$ ;
  - on soustrait $5$ (règle 1) : $2l = 12$ ;
  - on divise par $2$ : $l = 6$. La longueur vaut $l + 5 = 11$.
- Vérification : $2 \times (11 + 6) = 2 \times 17 = 34$ cm, ce qui correspond au périmètre annoncé ; la longueur dépasse bien la largeur de $5$ cm.

**Conclusion :** le rectangle mesure $11$ cm sur $6$ cm.

---

## Erreurs fréquentes

- **Multiplier par $0$** : $5 = 7$ devient $0 = 0$ ; l'équation change complètement de solutions — c'est interdit par la règle 2.
- **Diviser par une expression qui peut s'annuler** : diviser par $x$ (ou par $x - 3$) peut faire perdre la solution $x = 0$ (ou $x = 3$). On ne divise que par des nombres non nuls dont la valeur est connue.
- **Appliquer une opération à un seul membre** : soustraire $5$ seulement à gauche transforme $3x + 5 = 17$ en $3x = 17$, qui n'est pas équivalente.
- **Appliquer une opération à un seul terme** : dans $3x + 5 = 17$, soustraire $5$ au terme $3x$ en oubliant le membre de droite.
- **Confondre les deux règles** : dans $3x = 12$, soustraire $x$ (règle 1) pour obtenir $2x = 12$ est faux ; il faut diviser par $3$ (règle 2).
- **Transposer sans changer de signe** : « passer le $+5$ à droite » donne $3x = 17 - 5$, pas $3x = 17 + 5$.
- **Ne pas vérifier la solution trouvée** : une erreur de signe se détecte presque toujours à la vérification.

---

## À retenir

- $a = b \iff a + c = b + c$ (règle 1 : addition-soustraction).
- $a = b \iff a \cdot c = b \cdot c$ avec $c \neq 0$ (règle 2 : multiplication-division).
- Transposer = appliquer la règle 1 ; diviser par le coefficient = appliquer la règle 2.
- Interdits : multiplier par $0$, diviser par une quantité qui peut s'annuler, élever au carré sans condition.
- Toujours vérifier la solution dans l'équation d'origine.

---

## Référentiel officiel

* **Année du référentiel :** `S2`
* **Année :** 2e
* **Domaine :** Algèbre (Champ 3)
* **Type :** Méthode

> FWB : Référentiel du tronc commun — Mathématiques (2e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Équation](https://fr.wikipedia.org/wiki/%C3%89quation)
* [Khan Academy — Les équations](https://fr.khanacademy.org) (rechercher « résoudre une équation du premier degré »)
* [Maths et tiques — Équations](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Règle du produit nul](zero-product-rule.md)
- [Fonction du premier degré](linear-function.md)
- [Identités remarquables](remarkable-identities.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 15a** — RÉSOUS l'équation : $x + 7 = 9 + 3x$

*Réponse :* $x = -1$

**Item 15b** — RÉSOUS l'équation : $7 \cdot (x - 1) = 3x - 4$

*Réponse :* $x = \dfrac{3}{4}$

**Item 15c** — RÉSOUS l'équation : $\dfrac{3}{5}x + 2 = 4$

*Réponse :* $x = \dfrac{10}{3}$

**Item 16** — Voici deux équations : $6x + 24 = 90$ et $3x - 3 = 27 - 2x$. DÉTERMINE l'équation qui a 6 pour solution. JUSTIFIE ton choix.

*Réponse :* $3x - 3 = 27 - 2x$ (car $3 \cdot 6 - 3 = 15$ et $27 - 2 \cdot 6 = 15$ ; en revanche $6 \cdot 6 + 24 = 60 \neq 90$).

**Item 39** — Sacha, Justine et Hakim se partagent 250 €. Justine reçoit le triple du montant de Sacha. Hakim reçoit 30 € de plus que Sacha. DÉTERMINE le montant que chacun va recevoir. ÉCRIS ton raisonnement et tous tes calculs.

*Réponse :* Sacha : 44 € ; Justine : 132 € ; Hakim : 74 € (en posant $x$ = montant de Sacha : $x + 3x + (x + 30) = 250$, soit $5x = 220$).


### 2024

**Item 26a** — RÉSOUS l'équation : $5x - 4 = 2x - 5$. Écris ta réponse sous forme de fraction irréductible si nécessaire.

*Réponse :* $x = -\dfrac{1}{3}$

**Item 26b** — RÉSOUS l'équation : $2 \cdot (x - 1) = 3 + 6x$. Écris ta réponse sous forme de fraction irréductible si nécessaire.

*Réponse :* $x = -\dfrac{5}{4}$

**Item 26c** — RÉSOUS l'équation : $\dfrac{3x}{8} = \dfrac{3}{2}$. Écris ta réponse sous forme de fraction irréductible si nécessaire.

*Réponse :* $x = 4$


### 2025

**Item 24a** — RÉSOUS l'équation : $-9 + 8x = -4 + 5x$. Écris ta réponse sous forme de fraction irréductible si nécessaire.

*Réponse :* $x = \dfrac{5}{3}$

**Item 24b** — RÉSOUS l'équation : $5 - (3x + 2) = 7$. Écris ta réponse sous forme de fraction irréductible si nécessaire.

*Réponse :* $x = -\dfrac{4}{3}$

**Item 24c** — RÉSOUS l'équation : $\dfrac{3x}{2} - \dfrac{4}{5} = \dfrac{11}{5}$. Écris ta réponse sous forme de fraction irréductible si nécessaire.

*Réponse :* $x = 2$

**Item 25** — Au départ, Charles et Emilien encodent le même nombre sur leur calculatrice. Charles multiplie ce nombre par 8 puis ajoute 7 ; Emilien multiplie ce nombre par 6 puis ajoute 13. Ils s'aperçoivent que les deux calculatrices affichent le même résultat. DÉTERMINE le résultat affiché sur les deux calculatrices. ÉCRIS ton raisonnement et tous tes calculs.

*Réponse :* $31$ (en posant $x$ le nombre de départ : $8x + 7 = 6x + 13$, donc $2x = 6$, $x = 3$ ; résultat : $3 \cdot 8 + 7 = 31$).


### 2026

**Item 22a** — Justine a résolu l'équation $9x = 24 + 3x$ : Étape 1 : $9x + 3x = 24$ ; Étape 2 : $12x = 24$ ; Étape 3 : $x = \dfrac{24}{12}$ ; Étape 4 : $x = 2$. DÉTERMINE l'étape où Justine a commis une erreur.

*Réponse :* Étape n°1

**Item 22b** — Suite de la question 22 : JUSTIFIE ton choix.

*Réponse :* Elle aurait dû soustraire $3x$ aux deux membres : lorsque le terme $3x$ change de membre, il se transforme en $-3x$ (elle aurait dû calculer $9x - 3x = 24$).

**Item 23a** — RÉSOUS l'équation : $25 + 3x = -5x - 39$

*Réponse :* $x = -8$ ($3x + 5x = -39 - 25$ → $8x = -64$)

**Item 23b** — RÉSOUS l'équation : $-3(x + 2) = 4 - x$

*Réponse :* $x = -5$ ($-3x - 6 = 4 - x$ → $-3x + x = 4 + 6$ → $-2x = 10$)

**Item 23c** — RÉSOUS l'équation : $\dfrac{5x}{4} = \dfrac{7}{3}$ (écris la réponse sous forme irréductible)

*Réponse :* $x = \dfrac{28}{15}$ ($5x \cdot 3 = 7 \cdot 4$ → $15x = 28$)

**Item 24** — Dans la figure ci-dessous, les mesures ne sont pas respectées. Un restaurant est composé d'une cuisine, d'une salle et de toilettes. Le restaurateur a oublié la superficie de chaque pièce mais se souvient que : la superficie totale du restaurant est de 220 m² ; la superficie de la salle est 3 fois plus grande que celle de la cuisine ; la superficie des toilettes est 20 m² plus petite que celle de la cuisine. DÉTERMINE la superficie de chaque pièce du restaurant. ÉCRIS ton raisonnement et tous tes calculs.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="560" height="380" viewBox="0 0 560 380">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="60.0,60.0 500.0,60.0 500.0,360.0 60.0,360.0" fill="none" stroke="currentColor" stroke-width="3"/>
<line x1="260.0" y1="60.0" x2="260.0" y2="360.0" stroke="currentColor" stroke-width="3"/>
<line x1="60.0" y1="210.0" x2="260.0" y2="210.0" stroke="currentColor" stroke-width="3"/>
<text x="160.0" y="130.0" text-anchor="middle" font-size="16" font-style="normal">Cuisine</text>
<text x="380.0" y="200.0" text-anchor="middle" font-size="16" font-style="normal">Salle</text>
<text x="160.0" y="290.0" text-anchor="middle" font-size="16" font-style="normal">Toilettes</text>
</g>
</svg>
</div>

*Réponse :* cuisine : 48 m² ; salle : 144 m² ; toilettes : 28 m² (en posant $x$ = superficie de la cuisine : $x + 3x + (x - 20) = 220$ → $5x = 240$ → $x = 48$)

---


## Retour

[Vue d'ensemble 2e](year-2-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
