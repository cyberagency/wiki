# Règles de dérivation

## Objectif d'apprentissage

Dériver une fonction composée d'opérations simples (constante, puissance, somme, produit, quotient, fonction composée) et les fonctions trigonométriques de base, en appliquant les règles appropriées, sans repasser par la définition de la limite.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Nombre dérivé](derivative-number.md)
- [Dérivée et tangente](derivative-and-tangent.md)
- [Propriétés des puissances](power-properties.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## En bref

Les règles de dérivation transforment le calcul de la limite du taux de variation en une série de règles de calcul directes. Par exemple, dériver $f(x) = 3x^2 - 2x + 5$ donne instantanément $f'(x) = 6x - 2$, alors que la définition exigerait de développer et simplifier.

---

## Définition

### Règles fondamentales

Soit $u$ et $v$ deux fonctions dérivables et $k$ une constante.

| Règle | Formule |
|---|---|
| Constante | $(k)' = 0$ |
| Puissance | $(x^n)' = n\,x^{n-1}$ |
| Multiple | $(k\,u)' = k\,u'$ |
| Somme | $(u + v)' = u' + v'$ |
| Produit | $(u\,v)' = u'v + u\,v'$ |
| Quotient | $\left(\dfrac{u}{v}\right)' = \dfrac{u'v - u\,v'}{v^2}$ |
| Composée | $(f \circ g)' = (f' \circ g) \cdot g'$ |

**Fonctions trigonométriques :** $(\sin x)' = \cos x$, $(\cos x)' = -\sin x$, $(\tan x)' = \dfrac{1}{\cos^2 x} = 1 + \tan^2 x$.

**Hypothèses :** $u$, $v$ et $g$ dérivables sur l'intervalle considéré ; pour le quotient, $v \neq 0$ ; pour $\tan$, $\cos x \neq 0$.

---

## Pourquoi cette notion est-elle utile ?

- **Rapidité et fiabilité** : les règles remplacent un calcul de limite long et sujet aux erreurs par des étapes mécaniques.
- **Tangentes et vitesses** : pour calculer $f'(a)$ il suffit de dériver puis d'évaluer, au lieu de traiter chaque point séparément.
- **Étude de fonctions** : le signe de $f'$ permet de déterminer croissance et décroissance, préalable à l'étude des extremums.
- **Modèles à produit ou quotient** : aires dépendant du temps, concentrations, rendements — toutes les grandeurs du type « produit » ou « rapport » de deux quantités qui varient se dérivent par ces règles.

---

## Méthode

**1. Identifier la structure** de l'expression : somme, produit, quotient ou composée (éventuellement imbriquée).
**2. Choisir la règle** correspondant à la structure la plus externe.
**3. Calculer $u'$ et $v'$** (ou $g'$ et $f'$) séparément, en utilisant les règles internes.
**4. Appliquer la formule** choisie, en recopiant soigneusement chaque terme (signes compris).
**5. Simplifier** l'expression obtenue et vérifier sur une valeur simple (par exemple $x = 0$) que le résultat est plausible.

---

## Exemple 1 — Application directe

**Énoncé :** Dériver $f(x) = 3x^2 - 2x + 5$ et calculer $f'(2)$.

**Résolution :**
- Constante et puissances : $(3x^2)' = 3 \cdot 2x = 6x$, $(-2x)' = -2$, $(5)' = 0$.
- Somme : $f'(x) = 6x - 2$.
- Évaluation : $f'(2) = 6 \cdot 2 - 2 = 10$.

**Vérification :** par la définition, $\dfrac{f(2+h) - f(2)}{h} = \dfrac{10h + 3h^2}{h} = 10 + 3h \to 10$ quand $h \to 0$. Les deux méthodes coïncident.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une plaque rectangulaire a une largeur $w(t) = 2t + 1$ cm et une longueur $l(t) = t^2 + 3$ cm, avec $t$ en secondes. À quelle vitesse l'aire croît-elle à l'instant $t = 2$ s ?

**Résolution :**
- Modélisation : l'aire est $A(t) = w(t) \cdot l(t)$ ; la vitesse cherchée est $A'(2)$, obtenue par la règle du produit.
- Calculs : $w'(t) = 2$, $l'(t) = 2t$. Donc $A'(t) = 2(t^2+3) + (2t+1)(2t) = 2t^2 + 6 + 4t^2 + 2t = 6t^2 + 2t + 6$.
- À $t = 2$ : $A'(2) = 6 \cdot 4 + 4 + 6 = 34$ cm²/s.
- Vérification : en développant, $A(t) = (2t+1)(t^2+3) = 2t^3 + t^2 + 6t + 3$, d'où $A'(t) = 6t^2 + 2t + 6$ : résultats identiques.

À $t = 2$ s, l'aire augmente de 34 cm² par seconde.

---

## Erreurs fréquentes

- **Oublier la règle de la chaîne** — dériver $(3x-1)^4$ en $4(3x-1)^3$ sans multiplier par la dérivée de $3x-1$ ; la bonne réponse est $12(3x-1)^3$.
- **Erreur de signe au quotient** — confondre $\dfrac{u'v - uv'}{v^2}$ avec $\dfrac{uv' - u'v}{v^2}$.
- **Mélanger les dérivées de $\sin$ et $\cos$** — $(\cos x)' = -\sin x$ (le signe moins est systématiquement oublié).
- **Dériver une constante comme une variable** — $(k\,u)' = k\,u'$ et non $k'u + ku'$ avec $k' = 0$ inutile.
- **Appliquer la règle du quotient sans vérifier $v \neq 0$** — la formule n'est valable que là où le dénominateur ne s'annule pas.

---

## À retenir

- **Produit :** $(uv)' = u'v + uv'$ ; **quotient :** $\left(\dfrac{u}{v}\right)' = \dfrac{u'v - uv'}{v^2}$ ; **composée :** $(f \circ g)' = (f' \circ g)\,g'$.
- **Trigonométrie :** $(\sin x)' = \cos x$, $(\cos x)' = -\sin x$.
- Piège majeur : la règle de la chaîne doit être appliquée à chaque fonction « à l'intérieur ».
- Notion suivante : la dérivée comme outil de preuve → [Théorème de Rolle](rolles-theorem.md).

---

## Référentiel officiel

* **UAA :** `5GUAA4`, `5SUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Analyse
* **Type :** Méthode

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique

À vérifier contre le programme d'orientation.

---

## Ressources complémentaires

- [Wikipédia — Table de dérivées](https://fr.wikipedia.org/wiki/Table_de_dérivées)
- [Khan Academy fr — (rechercher « Règles de dérivation »)](https://fr.khanacademy.org)
- [Maths-et-tiques — (rechercher « Dérivation »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Nombre dérivé](derivative-number.md)
- [Dérivée et tangente](derivative-and-tangent.md)
- [Théorème de Rolle](rolles-theorem.md)
- [Théorème des accroissements finis](mean-value-theorem.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
