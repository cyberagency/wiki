# Règle du produit nul

## Objectif d'apprentissage

Résoudre une équation du type « produit de facteurs = 0 » en égalant chaque facteur à zéro, se ramener à cette forme par factorisation (facteur commun, identités remarquables), et vérifier les solutions obtenues dans l'équation de départ.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Règles d'équivalence des équations](equation-equivalence-rules.md)
- [Distributivité](distributivity.md)
- [Identités remarquables](remarkable-identities.md)

---

## En bref

Un produit de facteurs est nul si et seulement si l'un au moins de ses facteurs est nul :
$$A \times B = 0 \iff A = 0 \ \text{ou} \ B = 0$$
C'est la règle qui transforme une équation « compliquée » (avec un $x^2$) en deux équations du premier degré, chacune facile à résoudre.

---

## Définition

### Définition précise

Soit $A$ et $B$ deux expressions algébriques (dépendant de $x$), et un produit nul.

**Hypothèses :** le produit est égal à zéro (le second membre est exactement $0$, pas un autre nombre).

**Conclusion :**
$$ A \cdot B = 0 \iff A = 0 \ \text{ou} \ B = 0 $$

**Preuve (idée) :** deux sens. Si $A = 0$, alors $A \cdot B = 0 \cdot B = 0$ (et de même si $B=0$). Réciproquement, si le produit $A \cdot B$ est nul et que $A \neq 0$, alors en divisant les deux membres par $A$ on obtient $B = 0$ : l'un des deux facteurs est bien nul. La règle vaut aussi pour plus de deux facteurs : $A \cdot B \cdot C = 0 \iff A = 0$ ou $B = 0$ ou $C = 0$.

---

## Pourquoi cette notion est-elle utile ?

- **Résoudre les équations avec $x^2$** : on ne sait pas résoudre $x^2 - 9 = 0$ directement au premier degré, mais on sait résoudre $x-3 = 0$ et $x+3 = 0$.
- **Exploiter la factorisation** : facteur commun et identités remarquables produisent un produit nul ; la règle du produit nul en tire toutes les solutions.
- **Servir de socle au second degré** : la résolution générale des équations du second degré (4e) repose sur cette même idée de factorisation.
- **Modéliser des situations réelles** : une aire nulle, un projectile touchant le sol ou un bénéfice nul correspondent à un produit de facteurs égal à zéro.

---

## Méthode

**1. Mettre tous les termes d'un côté** : ramener l'équation à la forme $\ldots = 0$.

**2. Factoriser le premier membre** : mettre un facteur commun en évidence, ou utiliser une identité remarquable ($a^2 - b^2$, carré d'une somme ou d'une différence).

**3. Vérifier qu'on a bien un produit** : si le premier membre est une somme, la règle ne s'applique pas.

**4. Égaler chaque facteur à zéro** : remplacer « produit = 0 » par « facteur₁ = 0 ou facteur₂ = 0 ».

**5. Résoudre chaque équation du premier degré** par les règles d'équivalence.

**6. Vérifier chaque solution** dans l'équation initiale (un remplacement rend le produit nul).

---

## Exemple 1 — Application directe

**Énoncé :** Résoudre dans $\mathbb{R}$ l'équation $(3x-6)(x+4) = 0$.

**Résolution :**
1. Le second membre est $0$ et le premier est un produit : la règle du produit nul s'applique.
2. $(3x-6)(x+4) = 0 \iff 3x-6 = 0$ ou $x+4 = 0$.
3. Première équation : $3x - 6 = 0 \iff 3x = 6 \iff x = 2$.
4. Deuxième équation : $x + 4 = 0 \iff x = -4$.
5. Ensemble des solutions : $S = \{-4; 2\}$.

**Vérification :** pour $x = 2$ : $(6-6)(2+4) = 0 \times 6 = 0$ ✓. Pour $x = -4$ : $(-12-6)(-4+4) = (-18) \times 0 = 0$ ✓. Chaque solution annule bien l'un des facteurs, donc le produit.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un terrain rectangulaire a pour dimensions $(x+6)$ m et $(2x-8)$ m, avec $x > 0$. Pour quelle valeur de $x$ l'aire du terrain est-elle nulle ? Interpréter le résultat.

**Résolution :**
- Modélisation : l'aire est le produit longueur × largeur : $A = (x+6)(2x-8)$. On cherche $A = 0$.
- Calculs :
  $$(x+6)(2x-8) = 0 \iff x + 6 = 0 \ \text{ou} \ 2x - 8 = 0$$
  - $x + 6 = 0 \iff x = -6$, à écarter car on impose $x > 0$ (une longueur négative n'a pas de sens) ;
  - $2x - 8 = 0 \iff 2x = 8 \iff x = 4$.
- Vérification : pour $x = 4$ : $(4+6)(8-8) = 10 \times 0 = 0$ ✓. Pour $x = -6$ : $(0)(-20) = 0$ mais la valeur est hors du contexte (longueur négative).

**Conclusion :** l'aire s'annule pour $x = 4$ : à ce moment, la largeur $2x-8 = 0$ m et le terrain est « dégénéré » (il n'a plus de largeur). L'autre solution $x = -6$ est une solution mathématique à écarter par le sens du problème.

---

## Erreurs fréquentes

- **Appliquer la règle quand le produit n'est pas nul** : pour $A \cdot B = 5$, il ne faut surtout pas écrire $A = 0$ ou $B = 0$. La règle exige un membre exactement nul.
- **Diviser par un facteur contenant $x$** : dans $(x-2)(x+3) = 0$, diviser par $x-2$ supprime la solution $x = 2$. On ne divise jamais par une expression qui peut s'annuler.
- **Oublier une solution** : le « ou » de la règle produit deux équations, donc deux solutions ; en négliger une est l'erreur la plus coûteuse.
- **Appliquer la règle à une somme** : de $A + B = 0$, on ne déduit pas $A = 0$ et $B = 0$. Il faut d'abord factoriser.
- **Confondre « ou » et « et »** : $x = 2$ ou $x = -4$ signifie que les deux valeurs conviennent (chacune annule un facteur), pas qu'elles doivent être vraies ensemble.

---

## À retenir

- Règle du produit nul : $A \cdot B = 0 \iff A = 0$ ou $B = 0$ (généralisable à trois facteurs ou plus).
- Conditions d'utilisation : un produit dans un membre, exactement $0$ dans l'autre.
- Démarche : transposer → factoriser → égaler chaque facteur à zéro → vérifier.
- Pièges : ne jamais diviser par un facteur avec $x$, ne jamais appliquer la règle à une somme, ne pas oublier de solution.
- La factorisation par identité remarquable ($x^2-9 = (x-3)(x+3)$) se combine naturellement avec cette règle.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Algèbre (Champ 3)
* **Type :** Propriété

> FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Équation produit nul](https://fr.wikipedia.org/wiki/%C3%89quation_produit_nul)
* [Khan Academy — Algèbre](https://fr.khanacademy.org/math/algebra) (rechercher « équation produit nul »)
* [Maths et tiques — Équations et inéquations](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Identités remarquables](remarkable-identities.md)
- [Règles d'équivalence des équations](equation-equivalence-rules.md)
- [Formule quadratique](quadratic-formula.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
