# Distributivité

## Objectif d'apprentissage

Développer un produit de la forme $a \times (b + c)$ en somme $a \times b + a \times c$, et factoriser une somme comportant un facteur commun, dans des calculs numériques et des situations de comptage.

---

## Prérequis

- [Commutativité](commutativity.md)
- [Associativité](associativity.md)
- [Aire du rectangle](rectangle-area.md)

---

## En bref

La distributivité relie multiplication et addition : multiplier une somme revient à additionner les produits. Pour tous nombres $a$, $b$, $c$ :

$$ a \times (b + c) = a \times b + a \times c $$

C'est la propriété qui permet de calculer de tête $7 \times 15$ en faisant $7 \times 10 + 7 \times 5$, et de factoriser plus tard en algèbre.

---

## Définition

### Définition précise

**Distributivité de la multiplication sur l'addition :** pour tous nombres $a$, $b$, $c$ :

$$ a \times (b + c) = a \times b + a \times c $$

**Forme développée (double) :**

$$ (a + b) \times (c + d) = a \times c + a \times d + b \times c + b \times d $$

**Hypothèses :** $a$, $b$, $c$, $d$ nombres entiers ou décimaux ; la propriété vaut aussi pour la soustraction : $a \times (b - c) = a \times b - a \times c$.
**Conclusion :** multiplier d'abord puis additionner, ou additionner puis multiplier, donne le même résultat.
**Preuve (idée) :** un rectangle de côtés $a$ et $(b + c)$ se découpe en deux rectangles de côtés $a \times b$ et $a \times c$ ; l'aire totale est la somme des deux aires.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet le calcul mental : $6 \times 15 = 6 \times (10 + 5) = 60 + 30 = 90$.
- Elle explique les identités remarquables $(a+b)^2$, $(a-b)^2$, $(a+b)(a-b)$, étudiées ensuite.
- Elle fonde la factorisation : reconnaître le facteur commun dans $a \times b + a \times c$ pour retrouver $a \times (b + c)$.
- Dans la vie courante, calculer le prix de plusieurs articles identiques revient à distribuer : $8$ boîtes de $3$ + $8$ boîtes de $2$ = $8 \times 5$ boîtes.

---

## Méthode

1. **Reconnaître** la structure : un produit d'un nombre par une somme (ou une somme de produits avec un facteur commun).
2. **Développer** : multiplier chaque terme de la parenthèse par le facteur extérieur, en gardant les signes.
3. **Additionner** les produits obtenus.
4. **Vérifier** en recalculant l'expression initiale sans développer (résoudre d'abord la parenthèse) : les deux résultats doivent coïncider.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer $7 \times (5 + 3)$ de deux manières et comparer.

**Résolution :**

Méthode 1 (parenthèse d'abord) : $7 \times (5 + 3) = 7 \times 8 = 56$.

Méthode 2 (développement) : $7 \times (5 + 3) = 7 \times 5 + 7 \times 3 = 35 + 21 = 56$.

**Vérification :** les deux méthodes donnent $56$ ; la distributivité est vérifiée.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une cantine sert 15 repas par jour pendant 8 jours. Chaque repas coûte 6 €. Quel est le montant total ? Utiliser la distributivité pour calculer $6 \times 15$.

**Résolution :**
- Modélisation : le montant total est $15 \times 6$ €.
- On écrit $15 = 10 + 5$, donc $6 \times 15 = 6 \times (10 + 5) = 6 \times 10 + 6 \times 5 = 60 + 30 = 90$ €.
- Vérification : calcul direct $15 \times 6 = 90$ € ; les deux voies donnent $90$ €, ce qui confirme la distributivité.

---

## Erreurs fréquentes

- **Ne distribuer que sur un seul terme** : écrire $a \times (b + c) = a \times b + c$ ; il faut multiplier $a$ par $b$ ET par $c$.
- **Oublier les signes** : $a \times (b - c) = a \times b - a \times c$ ; distribuer une soustraction change le signe du second produit.
- **Confondre distributivité et associativité** : la distributivité répartit une multiplication sur une addition ; l'[associativité](associativity.md) ne fait que regrouper.
- **Appliquer la distributivité à une addition de produits sans facteur commun** : $a \times b + c \times d$ ne se factorise pas en $(a + c) \times (b + d)$.
- **Oublier de vérifier par la parenthèse** : calculer $7 \times (5 + 3)$ directement donne $56$, un bon contrôle contre les erreurs de développement.

---

## À retenir

- Formule : $a \times (b + c) = a \times b + a \times c$.
- Développer : de $a \times (b + c)$ vers $a \times b + a \times c$.
- Factoriser : de $a \times b + a \times c$ vers $a \times (b + c)$.
- Valable aussi pour la soustraction.
- Piège majeur : multiplier les deux termes de la parenthèse, pas un seul.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Arithmétique (Champ 3)
* **Type :** Propriété

> FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — La distributivité](https://fr.khanacademy.org) (rechercher « distributivité »)
* [Wikipédia — Distributivité](https://fr.wikipedia.org/wiki/Distributivit%C3%A9)
* [maths-et-tiques — Distributivité et calcul mental](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Commutativité](commutativity.md)
- [Associativité](associativity.md)
- [Identités remarquables](remarkable-identities.md)
- [Aire du rectangle](rectangle-area.md)
- [Proportionnalité directe](direct-proportionality.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 17** — FACTORISE (au maximum) en utilisant la mise en évidence : (a) $50t + 35$ ; (b) $11nx - 33n$

*Réponse :* $5(10t + 7)$ ; $11n(x - 3)$

**Item 18** — EFFECTUE : (a) $7b + 4a - 6b - a$ ; (b) $4c - (2a - 6b)$ ; (c) $(2x + 3) \cdot 4y$ ; (d) $(5 - 3a)(7b + 1)$

*Réponse :* $3a + b$ ; $4c - 2a + 6b$ ; $8xy + 12y$ ; $35b + 5 - 21ab - 3a$


### 2024

**Item 9** — EFFECTUE : (a) $7a + 4b - 5a - 3b$ ; (b) $3a^2 - a^2$ ; (c) $5a - (x - 2)$ ; (d) $-3a \cdot (2d + 5m)$ ; (e) $(4a - 3b)(3x + 2)$.

*Réponse :* $2a + b$ ; $2a^2$ ; $5a - x + 2$ ; $-6ad - 15am$ ; $12ax + 8a - 9bx - 6b$


### 2025

**Item 35** — EFFECTUE : (a) $2b - 5b - 4b$ ; (b) $3x \cdot 4y \cdot 2$ ; (c) $8a + 7a^2 - 2a - 4a^2$ ; (d) $(-5)(2x - 3)$ ; (e) $(4a + 1)(3b - 2)$ ; (f) $3x - (7y + 1)$.

*Réponse :* $-7b$ ; $24xy$ ; $6a + 3a^2$ ; $-10x + 15$ ; $12ab - 8a + 3b - 2$ ; $3x - 7y - 1$


### 2026

**Item 15** — EFFECTUE : (a) $7b^3 - 3y - 6b^3$ ; (b) $8n - (7b - 9)$ ; (c) $-3x \cdot (2y + 4a - 1)$ ; (d) $6a^2 \cdot 3ab$ ; (e) $(-2t + 4)(5 + 3m)$ ; (f) $4a + (-10b - 3)$

*Réponse :* $b^3 - 3y$ ; $8n - 7b + 9$ ; $-6xy - 12ax + 3x$ ; $18a^3b$ ; $-10t - 6mt + 20 + 12m$ ; $4a - 10b - 3$

**Item 17** — COCHE la proposition correcte après avoir mis en évidence au maximum : (a) $12ab - 4ac$ ; (b) $18t + 9$.

*Réponse :* $12ab - 4ac = 4a(3b - c)$ (3e proposition) ; $18t + 9 = 9(2t + 1)$ (1re proposition)

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
