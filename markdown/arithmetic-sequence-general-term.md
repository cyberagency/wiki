# Terme général suite arithmétique

## Objectif d'apprentissage

Exprimer le terme général $u_n$ d'une suite arithmétique en fonction de $n$ et l'utiliser pour calculer directement un terme éloigné ou retrouver le premier terme et la raison.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Suite arithmétique](arithmetic-sequence.md)
- [Fonction du premier degré](linear-function.md)
- [Propriétés des puissances](power-properties.md)

---

## En bref

Pour une suite arithmétique de premier terme $u_1$ et de raison $r$, le $n$-ième terme vaut

$$ u_n = u_1 + (n-1)\,r. $$

Au lieu d'additionner $r$ un très grand nombre de fois, on applique une seule formule. Le terme général est une **fonction affine de $n$**, de pente $r$ : les points $(n, u_n)$ sont alignés.

---

## Définition

### Définition précise

Soit une suite arithmétique de premier terme $u_1$ et de raison $r$. Pour tout entier $n \geq 1$ :

$$ u_n = u_1 + (n-1)\,r. $$

**Forme généralisée :** si l'on connaît un terme $u_p$ (pas forcément le premier) :

$$ u_n = u_p + (n-p)\,r. $$

**Hypothèses :** $r$ est constant ; la numérotation part de $u_1$ (si la suite commence à $u_0$, la formule devient $u_n = u_0 + n\,r$ — toujours préciser l'indice de départ).
**Conclusion :** la suite est entièrement déterminée par $u_1$ et $r$ ; le calcul de $u_n$ ne demande aucune énumération.

**Démonstration (idée) :** pour passer de $u_1$ à $u_n$, on ajoute $r$ à chaque pas : $u_2 = u_1 + r$, $u_3 = u_1 + 2r$, et après $n-1$ additions on obtient $u_n = u_1 + (n-1)r$.

---

## Pourquoi cette notion est-elle utile ?

- Elle remplace une longue énumération : calculer $u_{100}$ en partant de $u_1$ exige 99 additions ; la formule en exige une seule.
- Elle permet de **résoudre en sens inverse** : connaissant $u_p$ et $u_n$, on retrouve $r$ ; connaissant $u_n$ et $r$, on retrouve $u_1$.
- Le lien avec les fonctions affines est direct : étudier la suite revient à étudier la droite de pente $r$ passant par $(1, u_1)$.
- Dans la progression FWB, c'est l'outil qui rend les suites arithmétiques opérationnelles pour les problèmes concrets (épargne, gradins, distances de freinage).

---

## Méthode

1. **Repérer** $u_1$, $r$ et la valeur de $n$ demandée (attention à l'indice : $u_5$ correspond à $n=5$).
2. **Appliquer** $u_n = u_1 + (n-1)\,r$.
3. **Retrouver $r$ entre deux termes connus** : $u_n - u_p = (n-p)\,r$, donc $r = \dfrac{u_n - u_p}{n-p}$.
4. **Retrouver $u_1$** : réinjecter dans la formule avec un terme connu.
5. **Contrôler** : énumérer quelques termes autour du résultat ou vérifier sur un terme donné dans l'énoncé.

---

## Exemple 1 — Calcul direct d'un terme éloigné

**Énoncé :** Une suite arithmétique a pour premier terme $u_1 = -4$ et pour raison $r = 7$. Calculer $u_{20}$.

**Résolution :**
- On applique $u_n = u_1 + (n-1)r$ avec $n = 20$ :
- $u_{20} = -4 + (20-1) \times 7 = -4 + 19 \times 7$.
- $19 \times 7 = 133$, donc $u_{20} = -4 + 133 = 129$.

**Vérification :** on teste les premiers termes : $-4, 3, 10, 17, 24, \dots$ : la suite progresse bien par sauts de $7$. Ordre de grandeur : $u_{20}$ doit valoir environ $-4 + 20 \times 7 = 136$ ; $129$ est cohérent (exactement $19$ sauts, pas $20$).

---

## Exemple 2 — Retrouver le premier terme et la raison

**Énoncé :** Une suite arithmétique vérifie $u_4 = 26$ et $u_6 = 20$. Déterminer $r$, puis $u_1$ et $u_{10}$.

**Résolution :**
- Modélisation : entre $u_4$ et $u_6$, il y a $6-4 = 2$ sauts ; la suite diminue (de $26$ à $20$), donc $r$ sera négatif.
- Calcul de $r$ : $u_6 - u_4 = 2r$, soit $20 - 26 = 2r$, donc $2r = -6$ et $r = -3$.
- Calcul de $u_1$ : $u_4 = u_1 + 3r$, donc $26 = u_1 + 3 \times (-3) = u_1 - 9$, d'où $u_1 = 35$.
- Calcul de $u_{10}$ : $u_{10} = u_1 + 9r = 35 + 9 \times (-3) = 35 - 27 = 8$.

**Vérification :** énumération complète : $35, 32, 29, 26, 23, 20, 17, 14, 11, 8$. On retrouve bien $u_4 = 26$, $u_6 = 20$ et $u_{10} = 8$. Alternative : utiliser directement $u_{10} = u_6 + 4r = 20 - 12 = 8$, même résultat.

---

## Erreurs fréquentes

- **Confondre l'exposant et l'indice** : $u_n = u_1 + (n-1)r$ n'a rien à voir avec une puissance ; écrire $u_1 r^{n-1}$ est la formule géométrique.
- **Utiliser $n$ au lieu de $n-1$** : pour $u_{20}$, on ajoute $r$ 19 fois, pas 20 ; un saut de trop décale tout.
- **Diviser un écart par un mauvais nombre** : entre $u_4$ et $u_6$ il y a 2 sauts ($6-4$), pas 3 ni 1.
- **Oublier les signes** : $r = -3$ avec $u_1 = 35$ donne des termes qui descendent ; écrire $35 + 9 \times 3 = 62$ pour $u_{10}$ inverse le sens.
- **Changer de point de départ sans adapter la formule** : si la suite commence à $u_0$, la formule devient $u_0 + nr$, il faut rester cohérent avec l'indice de l'énoncé.

---

## À retenir

- Terme général : $u_n = u_1 + (n-1)\,r$.
- Forme généralisée : $u_n = u_p + (n-p)\,r$ ; en particulier $r = \dfrac{u_n - u_p}{n-p}$.
- Le terme général est une fonction affine de $n$ : pente $r$, ordonnée du premier point $u_1$.
- Piège majeur : le nombre de sauts est toujours la différence des indices ($n-p$), jamais $n$ lui-même.
- Suite logique : comparer avec le terme général géométrique $u_1\,q^{\,n-1}$, où l'on multiplie au lieu d'ajouter.

---

## Référentiel officiel

* **UAA :** `5GUAA2`, `5BUAA2`, `5SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Suites
* **Type :** Formule

FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Base + Scientifique (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Terme général d'une suite arithmétique (rechercher « suite arithmétique terme général »)](https://fr.khanacademy.org)
* [Wikipédia — Suite arithmétique](https://fr.wikipedia.org/wiki/Suite_arithmétique)
* [Maths-et-tiques — Suites arithmétiques (rechercher « suites arithmétiques »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Suite arithmétique](arithmetic-sequence.md)
- [Suite géométrique](geometric-sequence.md)
- [Fonction du premier degré](linear-function.md)
- [Modèle de croissance](growth-model-base.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 1** — Observe cette série de figures construites avec des segments : figure 1 → 4 segments ; figure 2 → 7 segments ; figure 3 → 10 segments. (a) COMPLÈTE le tableau : figure 4 → nombre de segments = ? (b) DÉTERMINE le nombre de segments nécessaires pour réaliser la figure n° 7 ; DÉTERMINE le numéro de la figure que tu pourras réaliser avec 37 segments ; PROPOSE une formule qui permet de calculer le nombre de segments nécessaires en fonction du numéro n de la figure.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="820" height="240" viewBox="0 0 820 240">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<line x1="60.0" y1="160.0" x2="160.0" y2="160.0" stroke="currentColor" stroke-width="2"/>
<line x1="60.0" y1="160.0" x2="60.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="160.0" y1="160.0" x2="160.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="60.0" y1="60.0" x2="160.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<text x="110.0" y="184.0" text-anchor="middle" font-size="14" font-style="normal">Figure 1</text>
<text x="110.0" y="206.0" text-anchor="middle" font-size="13" font-style="italic">4 segments</text>
<line x1="220.0" y1="160.0" x2="320.0" y2="160.0" stroke="currentColor" stroke-width="2"/>
<line x1="220.0" y1="160.0" x2="220.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="320.0" y1="160.0" x2="320.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="220.0" y1="60.0" x2="320.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="320.0" y1="160.0" x2="420.0" y2="160.0" stroke="currentColor" stroke-width="2"/>
<line x1="320.0" y1="160.0" x2="320.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="420.0" y1="160.0" x2="420.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="320.0" y1="60.0" x2="420.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<text x="320.0" y="184.0" text-anchor="middle" font-size="14" font-style="normal">Figure 2</text>
<text x="320.0" y="206.0" text-anchor="middle" font-size="13" font-style="italic">7 segments</text>
<line x1="480.0" y1="160.0" x2="580.0" y2="160.0" stroke="currentColor" stroke-width="2"/>
<line x1="480.0" y1="160.0" x2="480.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="580.0" y1="160.0" x2="580.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="480.0" y1="60.0" x2="580.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="580.0" y1="160.0" x2="680.0" y2="160.0" stroke="currentColor" stroke-width="2"/>
<line x1="580.0" y1="160.0" x2="580.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="680.0" y1="160.0" x2="680.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="580.0" y1="60.0" x2="680.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="680.0" y1="160.0" x2="780.0" y2="160.0" stroke="currentColor" stroke-width="2"/>
<line x1="680.0" y1="160.0" x2="680.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="780.0" y1="160.0" x2="780.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<line x1="680.0" y1="60.0" x2="780.0" y2="60.0" stroke="currentColor" stroke-width="2"/>
<text x="630.0" y="184.0" text-anchor="middle" font-size="14" font-style="normal">Figure 3</text>
<text x="630.0" y="206.0" text-anchor="middle" font-size="13" font-style="italic">10 segments</text>
</g>
</svg>
</div>

*Réponse :* 4e figure : 13 segments ; figure n° 7 : 22 segments ; 37 segments → figure n° 12 ; formule : $3n+1$


### 2025

**Item 23** — Une série d'hexagones réguliers dont les côtés mesurent 1 cm est construite ainsi : figure 1 → 6 segments, périmètre 6 cm ; figure 2 → 11 segments, 10 cm ; figure 3 → 16 segments, 14 cm. (a) DÉTERMINE, en cm, le périmètre de la figure numéro 6. (b) DÉTERMINE le nombre de segments nécessaires pour réaliser la figure numéro 13. (c) DÉTERMINE le numéro de la figure composée de 51 segments. (d) PROPOSE une formule qui permet de calculer le périmètre en fonction du numéro $n$ de la figure.

*Réponse :* 26 cm ; 66 segments ; figure 10 ; $4n + 2$ (nombre de segments : $5n + 1$ ; périmètre : $4n + 2$).


### 2026

**Item 21** — Une série de figures est constituée de carrés orange entourés de carrés bleus : figure 1 → 1 orange, 8 bleus ; figure 2 → 4 orange, 12 bleus ; figure 3 → ? ; figure 4 → 16 orange, 20 bleus. (a) DÉTERMINE le nombre de carrés orange que compte la figure numéro 12. (b) DÉTERMINE le numéro de la figure contenant 100 carrés orange. (c) DÉTERMINE le nombre de carrés bleus que compte la figure numéro 6. (d) PROPOSE une formule qui permet de calculer le nombre de carrés bleus en fonction du numéro n de la figure.

*Réponse :* 144 ; 10 ; 28 ; $4n + 4$ (figure 12 : $12^2 = 144$ carrés orange ; $10^2 = 100$ ; figure 6 : $4 \cdot 6 + 4 = 28$ carrés bleus)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
