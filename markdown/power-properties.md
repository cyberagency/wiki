# Propriétés des puissances

## Objectif d'apprentissage

Calculer et simplifier des expressions avec des puissances de nombres entiers (exposants entiers) en appliquant les règles du produit, du quotient, de la puissance d'une puissance et de la puissance d'un produit ou d'un quotient, et justifier chaque transformation.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Associativité](associativity.md)
- [Commutativité](commutativity.md)

---

## En bref

La puissance $a^n$ est une multiplication répétée : $a \times a \times \ldots \times a$ ($n$ facteurs). Les propriétés des puissances indiquent comment compter ces facteurs sans tout développer : on additionne les exposants pour un produit, on les soustrait pour un quotient, on les multiplie pour une puissance de puissance. Elles se vérifient toutes par simple comptage de facteurs.

---

## Définition

### Définition précise

Pour un entier $n \geq 2$ et un nombre $a$ :
$$a^n = \underbrace{a \times a \times \ldots \times a}_{n \text{ facteurs}}$$
avec $a^1 = a$, $a^0 = 1$ (si $a \neq 0$) et $a^{-n} = \dfrac{1}{a^n}$ (si $a \neq 0$).

**Propriétés** (pour $a$, $b$ des nombres et $m$, $n$ des entiers ; on suppose $a \neq 0$ et $b \neq 0$ dès qu'un exposant est négatif ou nul) :

1. Produit de puissances de même base : $a^m \times a^n = a^{m+n}$
2. Quotient de puissances de même base : $\dfrac{a^m}{a^n} = a^{m-n}$
3. Puissance d'une puissance : $(a^m)^n = a^{m \times n}$
4. Puissance d'un produit : $(a \times b)^n = a^n \times b^n$
5. Puissance d'un quotient : $\left(\dfrac{a}{b}\right)^n = \dfrac{a^n}{b^n}$

**Preuve (idée) :** tout vient du comptage des facteurs. $a^m \times a^n$ aligne $m$ facteurs puis $n$ facteurs : $m + n$ au total. $(a^m)^n$ répète $n$ blocs de $m$ facteurs : $m \times n$ au total. $(a \times b)^n$ contient $n$ facteurs $a$ et $n$ facteurs $b$ : $a^n \times b^n$ (l'associativité et la commutativité de la multiplication permettent de regrouper).

---

## Pourquoi cette notion est-elle utile ?

- **Écrire et lire de très grands nombres** : $2^{30}$ tient sur une ligne, alors que $1\,073\,741\,824$ est long à écrire ; la notation scientifique $a \times 10^n$ en découle.
- **Modéliser les croissances** : un doublement répété (bactéries, pliage d'une feuille, options de téléphone) s'écrit $2^n$.
- **Inverser le calcul** : les racines carrées ($\sqrt{a} = a^{1/2}$) prolongent ces règles, tout comme les exposants fractionnaires rencontrés en 4e.
- **Tout calcul d'aire ou de volume** : $c^2$ et $c^3$ sont des puissances ; les identités remarquables et les suites géométriques en dépendent.

---

## Méthode

1. **Identifier l'opération** : produit ou quotient de puissances de même base, puissance d'une puissance, ou puissance d'un produit/quotient.
2. **Appliquer la règle adaptée** en conservant la base, puis simplifier l'exposant.
3. **Vérifier les conditions** : base non nulle si un exposant est négatif ou nul ; ne pas confondre base et exposant.
4. **Traiter les exposants négatifs** : remplacer $a^{-n}$ par $\dfrac{1}{a^n}$ avant ou après simplification.
5. **Contrôler** : pour un petit nombre, refaire le calcul direct (par exemple $2^3 \times 2^5 = 8 \times 32 = 256$) ou vérifier l'ordre de grandeur.

---

## Exemple 1 — Application directe

**Énoncé :** Simplifier puis calculer : $2^3 \times 2^5$, $\dfrac{5^6}{5^4}$, $(3^2)^3$, $(2 \times 5)^3$, $7^0$, $2^{-3}$.

**Résolution :**
1. $2^3 \times 2^5 = 2^{3+5} = 2^8 = 256$.
2. $\dfrac{5^6}{5^4} = 5^{6-4} = 5^2 = 25$.
3. $(3^2)^3 = 3^{2 \times 3} = 3^6 = 729$.
4. $(2 \times 5)^3 = 2^3 \times 5^3 = 8 \times 125 = 1000$, que l'on peut aussi lire $10^3$.
5. $7^0 = 1$ et $2^{-3} = \dfrac{1}{2^3} = \dfrac{1}{8}$.

**Vérification :** $8 \times 32 = 256$ ; $15\,625 \div 625 = 25$ ; $9^3 = 729$ ; $8 \times 125 = 1000$ ; $\dfrac{1}{8} = 0{,}125$. Chaque résultat se retrouve par calcul direct, ce qui confirme les règles.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une culture bactérienne double de population chaque heure et part d'une seule bactérie. Combien y a-t-il de bactéries après 24 heures ?

**Résolution :**
- Modélisation : à chaque heure, la population est multipliée par $2$ : après $n$ heures, elle vaut $2^n$ bactéries.
- Calculs : $2^{24} = 2^{10} \times 2^{10} \times 2^4 = 1024 \times 1024 \times 16$.
  - $1024 \times 1024 = 1\,048\,576$ ;
  - $1\,048\,576 \times 16 = 16\,777\,216$.
- Vérification : $2^{24}$ se contrôle en remarquant que $2^{12} = 4096$ et $4096^2 = 16\,777\,216$ ; l'ordre de grandeur (environ $10^7$) est plausible pour un doublement toutes les heures.

**Conclusion :** il y a environ $16\,777\,216$ bactéries après 24 heures, soit plus de 16 millions.

---

## Erreurs fréquentes

- **Additionner les exposants dans un quotient** : $\dfrac{a^m}{a^n} \neq a^{m+n}$ — on les **soustrait**.
- **Multiplier les exposants dans un produit** : $a^m \times a^n \neq a^{m \times n}$ — on les **additionne**.
- **Distribuer sur l'addition** : $(a + b)^n \neq a^n + b^n$. Par exemple $(2+3)^2 = 25$ alors que $2^2 + 3^2 = 4 + 9 = 13$. La puissance ne se distribue que sur la multiplication et la division.
- **Confondre $a^{-n}$ et $-a^n$** : $2^{-3} = \dfrac18$, pas $-8$.
- **Écrire $0^0 = 1$** : $0^0$ n'est pas défini, et $0^{-n}$ est impossible (division par zéro).
- **Appliquer les règles à des bases différentes** : $2^3 \times 3^2$ ne se simplifie pas en $6^5$ ; la règle du produit exige la même base, et celle du produit de puissances exige le même exposant.

---

## À retenir

- Produit : $a^m \times a^n = a^{m+n}$ ; quotient : $\dfrac{a^m}{a^n} = a^{m-n}$ ; puissance : $(a^m)^n = a^{m \times n}$.
- Puissance d'un produit (ou d'un quotient) = produit (ou quotient) des puissances.
- $a^0 = 1$, $a^{-n} = \dfrac{1}{a^n}$ (avec $a \neq 0$).
- La puissance ne se distribue **jamais** sur l'addition.
- Ces règles prolongent la multiplication répétée et préparent racines, identités remarquables et suites géométriques.

---

## Référentiel officiel

* **Année du référentiel :** `S2`
* **Année :** 2e
* **Domaine :** Arithmétique (Champ 3)
* **Type :** Propriété

> FWB : Référentiel du tronc commun — Mathématiques (2e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Puissance d'un nombre](https://fr.wikipedia.org/wiki/Puissance_d%27un_nombre)
* [Wikipédia — Notation scientifique](https://fr.wikipedia.org/wiki/Notation_scientifique)
* [Khan Academy — Les exposants](https://fr.khanacademy.org) (rechercher « propriétés des exposants »)
* [Maths et tiques — Puissances](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Propriétés des racines carrées](square-root-properties.md)
- [Identités remarquables](remarkable-identities.md)
- [Suite géométrique](geometric-sequence.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 3** — Parmi les nombres suivants : $(-10)^3$, $(-10)^{-2}$, $(-10)^4$, $10^2$. (a) ENTOURE le plus petit nombre. (b) ENTOURE le plus grand nombre.

*Réponse :* plus petit : $(-10)^3$ ; plus grand : $(-10)^4$

**Item 10** — COMPLÈTE les puissances par un exposant naturel : (a) $(3^5)^2 = 3^{\ }$ ; (b) $2^8 \cdot 5^8 = 10^{\ }$ ; (c) $\dfrac{5^7}{5^3} = 5^{\ }$.

*Réponse :* 10 ; 8 ; 4


### 2024

**Item 4** — COCHE, dans chaque cas, la proposition correcte : (a) $10^3 + 10^2 =$ ... ; (b) $3 \cdot 10^{-2} =$ ...

*Réponse :* $10^3 + 10^2 = 1100$ ; $3 \cdot 10^{-2} = 0{,}03$

**Item 5** — COMPLÈTE les suites de nombres : (a) $105$, $90$, $75$, $60$, $45$, ... ; (b) $\dfrac{1}{2}$, $-\dfrac{1}{4}$, $\dfrac{1}{8}$, ..., ..., $\dfrac{1}{32}$, $-\dfrac{1}{64}$ ; (c) $1$, $3$, $7$, $13$, ..., $31$.

*Réponse :* $30$ ; $-\dfrac{1}{16}$ ; $21$

**Item 36** — EFFECTUE : (a) $(a^5)^3$ ; (b) $\dfrac{12a^7}{11a^5}$ ; (c) $\left(\dfrac{a}{2}\right)^3$ ; (d) $2b^3 \cdot 3b^4$.

*Réponse :* $a^{15}$ ; $\dfrac{12a^2}{11}$ ; $\dfrac{a^3}{8}$ ; $6b^7$


### 2025

**Item 2** — COMPARE les deux expressions en utilisant les symboles $<$, $>$ ou $=$ : (a) $2^5$ ___ $5^2$ ; (b) $3{,}4 \cdot 10^3$ ___ $3400$ ; (c) $10^{-5}$ ___ $(-10)^5$.

*Réponse :* $>$ ; $=$ ; $>$ ($2^5 = 32 > 25 = 5^2$ ; $3{,}4 \cdot 10^3 = 3400$ ; $10^{-5} = 0{,}00001 > -100000 = (-10)^5$).

**Item 5** — ENTOURE, pour chaque expression, celle qui lui correspond : (a) $-\dfrac{25}{5}$ ; (b) $-6^2$ ; (c) $\dfrac{2^7}{2^3}$.

*Réponse :* $-5$ ; $-36$ ; $2^4$ (soit $16$)

**Item 37** — ENTOURE, pour chaque expression littérale, celle qui lui correspond : (a) $(5a^3)^2$ ; (b) $5a^3 \cdot 5a^2$ ; (c) $(5a \cdot a)^3$ ; (d) $\dfrac{25a^7}{5a^2}$.

*Réponse :* $25a^6$ ; $25a^5$ ; $125a^6$ ; $5a^5$


### 2026

**Item 29** — ENTOURE, pour chaque expression littérale, celle qui lui est équivalente : (a) $(-ab)^5$ ; (b) $(-x^4)^3$ ; (c) $\left(\dfrac{2x^3}{y}\right)^3$

*Réponse :* $-a^5b^5$ ; $-x^{12}$ ; $\dfrac{8x^9}{y^3}$

**Item 30** — On demande à deux élèves de réduire l'expression $a^5 \cdot a^3$. Hana répond $a^8$ ; Cyril répond $a^{15}$. L'un des deux élèves a raison. JUSTIFIE la réponse correcte par une propriété, une règle ou une formule.

*Réponse :* Hana a raison : $a^5 \cdot a^3 = a^{5+3} = a^8$ (pour multiplier des puissances de même base, on conserve la base et on additionne les exposants).

---

## Retour

[Vue d'ensemble 2e](year-2-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
