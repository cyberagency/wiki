# Identités remarquables

## Objectif d'apprentissage

Reconnaître et appliquer les trois identités remarquables dans les deux sens (développement et factorisation), les utiliser pour du calcul mental exact et pour ramener des équations à une forme factorisée.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Distributivité](distributivity.md)
- [Propriétés des puissances](power-properties.md)

---

## En bref

Trois égalités vraies pour toutes valeurs de $a$ et $b$ permettent de développer (ou de factoriser) sans faire la double distribution à chaque fois :
$$(a+b)^2 = a^2 + 2ab + b^2, \qquad (a-b)^2 = a^2 - 2ab + b^2, \qquad (a+b)(a-b) = a^2 - b^2$$
Elles transforment un calcul « long » en un calcul presque immédiat : $101^2 = (100+1)^2 = 10\,201$.

---

## Définition

### Définition précise

Soit $a$ et $b$ deux nombres (ou deux expressions algébriques quelconques).

**Hypothèses :** aucune restriction : les trois égalités sont valables pour toutes les valeurs réelles de $a$ et $b$ — c'est en cela qu'elles sont « remarquables ».

**Conclusion :**
$$ (a+b)^2 = a^2 + 2ab + b^2 $$
$$ (a-b)^2 = a^2 - 2ab + b^2 $$
$$ (a+b)(a-b) = a^2 - b^2 $$

**Preuve (idée) :** chaque identité se vérifie par double distribution. Par exemple, $(a+b)^2 = (a+b)(a+b) = a^2 + ab + ab + b^2 = a^2 + 2ab + b^2$. On peut aussi le « voir » : l'aire d'un carré de côté $a+b$ se découpe en quatre régions d'aires $a^2$, $ab$, $ab$ et $b^2$.

---

## Pourquoi cette notion est-elle utile ?

- **Calcul mental exact** : $98^2 = (100-2)^2 = 10\,000 - 400 + 4 = 9\,604$ se fait de tête, sans calculatrice.
- **Factoriser pour résoudre** : $x^2 - 9 = (x-3)(x+3)$, puis la règle du produit nul donne $x = 3$ ou $x = -3$.
- **Préparer le second degré** : la mise sous forme canonique et la résolution des équations du second degré (4e) s'appuient sur ces identités.
- **Géométrie et aires** : la différence de deux carrés mesure directement des couronnes carrées ou des aires de solives.

---

## Méthode

**1. Reconnaître la forme** : carré d'une somme, carré d'une différence, ou différence de deux carrés ? La présence de $2ab$ dans le développement est l'indice d'un carré.

**2. Identifier $a$ et $b$** : tout le terme, coefficient compris. Dans $(5x+2)^2$, on a $a = 5x$ et $b = 2$.

**3. Appliquer la formule dans le bon sens** :
- développer : passer de $(a+b)^2$ à $a^2 + 2ab + b^2$ ;
- factoriser : reconnaître $a^2 - b^2$ et écrire $(a+b)(a-b)$.

**4. Vérifier le double produit** : dans $(a-b)^2$, le double produit est $-2ab$ (signe négatif), jamais positif.

**5. Contrôler** : re-développer le résultat, ou tester avec une valeur numérique simple (ex. $a=1$, $b=1$).

---

## Exemple 1 — Application directe

**Énoncé :** Développer et réduire les expressions $A = (5x+2)^2$, $B = (3x-7)^2$ et $C = (4x+1)(4x-1)$.

**Résolution :**
1. $A = (5x+2)^2$ : identité du carré d'une somme avec $a=5x$, $b=2$ :
   $$A = (5x)^2 + 2 \cdot 5x \cdot 2 + 2^2 = 25x^2 + 20x + 4$$
2. $B = (3x-7)^2$ : identité du carré d'une différence avec $a=3x$, $b=7$ :
   $$B = (3x)^2 - 2 \cdot 3x \cdot 7 + 7^2 = 9x^2 - 42x + 49$$
3. $C = (4x+1)(4x-1)$ : différence de deux carrés avec $a=4x$, $b=1$ :
   $$C = (4x)^2 - 1^2 = 16x^2 - 1$$

**Vérification :** par double distribution, $(5x+2)(5x+2) = 25x^2 + 10x + 10x + 4 = 25x^2 + 20x + 4$ ✓ ; $(3x-7)^2 = 9x^2 - 21x - 21x + 49 = 9x^2 - 42x + 49$ ✓ ; $(4x+1)(4x-1) = 16x^2 - 4x + 4x - 1 = 16x^2 - 1$ ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une pièce carrée de $5$ m de côté est recouverte en son centre d'un tapis carré de $3$ m de côté. Calculer l'aire de sol visible en utilisant une identité remarquable, puis calculer $98^2$ de tête par la même technique.

**Résolution :**
- Modélisation : l'aire visible est la différence des aires des deux carrés : $A = 5^2 - 3^2$. C'est la forme $a^2 - b^2$.
- Calculs :
  $$A = 5^2 - 3^2 = (5-3)(5+3) = 2 \times 8 = 16\ \text{m}^2$$
  Par ailleurs : $98^2 = (100-2)^2 = 100^2 - 2 \cdot 100 \cdot 2 + 2^2 = 10\,000 - 400 + 4 = 9\,604$.
- Vérification : $5^2 - 3^2 = 25 - 9 = 16$ ✓, et le contrôle direct $98 \times 98 = 9\,604$ ✓. Les deux identités utilisées (différence de carrés, carré d'une différence) donnent les mêmes résultats que le calcul ordinaire.

**Conclusion :** il reste $16$ m² de sol visible autour du tapis, et $98^2 = 9\,604$. L'identité remarquable remplace une multiplication « longue » par deux ou trois opérations simples.

---

## Erreurs fréquentes

- **Oublier le double produit** : écrire $(a+b)^2 = a^2 + b^2$. Contre-exemple : $(3+4)^2 = 49$, alors que $9 + 16 = 25$. Le terme $2ab$ est obligatoire.
- **Se tromper de signe dans le carré d'une différence** : $(a-b)^2 = a^2 - 2ab + b^2$ : le double produit est négatif, le dernier terme $b^2$ reste positif.
- **Appliquer la différence de carrés à une somme** : $(a+b)^2 \neq a^2 - b^2$ : la troisième identité ne concerne que la forme $(a+b)(a-b)$.
- **Oublier le coefficient** : dans $(5x)^2$, c'est $25x^2$ et non $5x^2$ ; dans $2 \cdot (5x) \cdot 2$, on trouve $20x$, pas $10x$.
- **Confondre les deux sens** : développer va de la forme factorisée vers la forme développée ; factoriser fait le chemin inverse. L'égalité se lit dans les deux sens.

---

## À retenir

- $(a+b)^2 = a^2 + 2ab + b^2$
- $(a-b)^2 = a^2 - 2ab + b^2$
- $(a+b)(a-b) = a^2 - b^2$
- Le double produit $2ab$ est le piège principal : ne jamais l'oublier, ne jamais se tromper de signe.
- Utilité : calcul mental, factorisation, résolution d'équations, simplification de fractions.
- La factorisation par $a^2 - b^2$ ouvre directement sur la règle du produit nul.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Algèbre (Champ 3)
* **Type :** Identité

> FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Identité remarquable](https://fr.wikipedia.org/wiki/Identit%C3%A9_remarquable)
* [Khan Academy — Algèbre](https://fr.khanacademy.org/math/algebra) (rechercher « identités remarquables »)
* [Maths et tiques — Identités remarquables](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Distributivité](distributivity.md)
- [Règle du produit nul](zero-product-rule.md)
- [Propriétés des puissances](power-properties.md)
- [Propriétés des racines carrées](square-root-properties.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 35** — Lors d'une évaluation sur les produits remarquables, Lisa a écrit : $(6x + 5y)^2 = 36x^2 + 25y^2$. JUSTIFIE que Lisa a commis une erreur.

*Réponse :* Il manque le double produit : $(6x + 5y)^2 = 36x^2 + 60xy + 25y^2$ ; Lisa a omis le terme $60xy$.

**Item 36** — EFFECTUE les produits remarquables : (a) $(4 - 3b)^2$ ; (b) $(x - 8y)(x + 8y)$ ; (c) $(a^2 + 5)^2$

*Réponse :* $16 - 24b + 9b^2$ ; $x^2 - 64y^2$ ; $a^4 + 10a^2 + 25$


### 2024

**Item 10** — EFFECTUE les produits remarquables : (a) $(7x + 5)^2$ ; (b) $(2y - 3)(2y + 3)$.

*Réponse :* $49x^2 + 70x + 25$ ; $4y^2 - 9$


### 2025

**Item 36** — EFFECTUE les produits remarquables : (a) $(5c + 3b)^2$ ; (b) $(a - 2b)(a + 2b)$.

*Réponse :* $25c^2 + 30bc + 9b^2$ ; $a^2 - 4b^2$


### 2026

**Item 16** — EFFECTUE les produits remarquables : (a) $(6a - b)^2$ ; (b) $(9 + 4x)(9 - 4x)$

*Réponse :* $36a^2 - 12ab + b^2$ ; $81 - 16x^2$

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
