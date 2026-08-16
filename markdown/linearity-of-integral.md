# Linéarité de l'intégrale

## Objectif d'apprentissage

Décomposer une intégrale définie par linéarité (somme de fonctions et facteur constant) pour simplifier les calculs, et appliquer cette propriété à des problèmes d'aires ou de grandeurs cumulées.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Intégrale définie](definite-integral.md)
- [Règles de dérivation](differentiation-rules.md)

---

## En bref

L'intégrale se comporte comme une somme : elle passe à travers les combinaisons linéaires. $\int_a^b (f+g) = \int_a^b f + \int_a^b g$ et $\int_a^b kf = k\int_a^b f$. Cette propriété évite d'intégrer des expressions compliquées d'un bloc : on traite chaque terme séparément.

---

## Définition

### Définition précise

Soient $f$ et $g$ continues sur $[a,b]$ et $k$ un réel. Alors

> $$ \int_a^b \big(f(x)+g(x)\big)\,dx = \int_a^b f(x)\,dx + \int_a^b g(x)\,dx $$
> $$ \int_a^b k\,f(x)\,dx = k \int_a^b f(x)\,dx $$

**Hypothèses :** $f$ et $g$ intégrables (continues) sur $[a,b]$ ; $k$ constant.
**Conclusion :** l'intégrale d'une combinaison linéaire $k_1 f + k_2 g$ vaut $k_1\int f + k_2\int g$.
**Preuve (idée) :** une somme de Riemann de $f+g$ se réécrit comme somme des sommes de Riemann de $f$ et de $g$, et un facteur constant se met en évidence ; on passe à la limite.

---

## Pourquoi cette notion est-elle utile ?

- Elle découpe une intégrale « monstrueuse » en morceaux simples : $\int(3x^2+2x)$ devient $\int 3x^2 + \int 2x$.
- Elle justifie qu'un polynôme s'intègre terme à terme.
- En physique, elle exprime la superposition : la distance due à plusieurs forces est la somme des distances dues à chacune.
- Elle permet de décomposer une grandeur totale en contributions d'effets distincts (coûts cumulés, bilans d'énergie).
- Elle réorganise une intégrale pour faire apparaître des morceaux calculables par aires simples (rectangle, trapèze).
- En FWB, elle est la propriété clé qui rend pratique la [Formule de Newton-Leibniz](newton-leibniz-formula.md).

---

## Méthode

1. **Décomposer** l'expression : séparer les termes en somme/différence.
2. **Sortir** les constantes : chaque facteur numérique devient coefficient de l'intégrale.
3. **Intégrer** chaque morceau séparément.
4. **Additionner** les résultats en conservant les signes.
5. **Vérifier** en intégrant sans linéarité (ou en dérivant le résultat) si l'expression est simple.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer $\int_0^1 \left(3x^2+2x\right)\,dx$ par linéarité.

**Résolution :**

$\int_0^1 (3x^2+2x)\,dx = 3\int_0^1 x^2\,dx + 2\int_0^1 x\,dx = 3\cdot\frac{1}{3} + 2\cdot\frac{1}{2} = 1+1 = 2$.

On a utilisé $\int_0^1 x^2\,dx=\frac13$ et $\int_0^1 x\,dx=\frac12$.

**Vérification :** une primitive de $3x^2+2x$ est $x^3+x^2$ ; en $1$ : $1+1=2$ ; en $0$ : $0$. L'intégrale vaut bien $2$. ✓

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une voiture a une vitesse $v(t)=3t^2+2$ (m/s). Quelle distance parcourt-elle entre $t=1$ et $t=3$ secondes ?

**Résolution :**

- Modélisation : distance $=\int_1^3 (3t^2+2)\,dt$.
- Calculs : par linéarité,
  $\int_1^3 (3t^2+2)\,dt = 3\int_1^3 t^2\,dt + 2\int_1^3 1\,dt$.
  $3\int_1^3 t^2\,dt = 3\cdot\left[\frac{t^3}{3}\right]_1^3 = \left[t^3\right]_1^3 = 27-1 = 26$.
  $2\int_1^3 1\,dt = 2\cdot(3-1)=4$.
  Total : $26+4=30$ m.
- Vérification : une primitive est $t^3+2t$ ; en $3$ : $27+6=33$ ; en $1$ : $1+2=3$ ; différence $33-3=30$ m. Cohérent.

---

## Erreurs fréquentes

- **Écrire $\int (f\cdot g) = \int f \cdot \int g$** : la linéarité vaut pour la somme, pas pour le produit.
- **Sortir une fonction de l'intégrale** : $\int k(x)f(x)\,dx \neq k(x)\int f(x)\,dx$ ; seul un facteur constant sort.
- **Oublier le facteur constant** : $\int 3x^2\,dx = 3\int x^2\,dx$, pas $\int x^2\,dx$.
- **Distribuer la linéarité à des bornes** : la propriété concerne l'intégrande, pas les bornes.
- **Additionner des intégrales sur des intervalles différents** : la linéarité suppose les mêmes bornes $a,b$.
- **Appliquer la linéarité à une intégrale aux bornes infinies** : les règles usuelles supposent des bornes finies.

---

## À retenir

- $\int_a^b (f+g)=\int_a^b f+\int_a^b g$ et $\int_a^b kf = k\int_a^b f$.
- La linéarité vaut pour les combinaisons linéaires, jamais pour les produits ou quotients.
- Elle rend le calcul des intégrales de polynômes immédiat terme à terme.
- Elle se combine avec [Formule de Newton-Leibniz](newton-leibniz-formula.md) et [Théorème fondamental de l'analyse](fundamental-theorem-of-calculus.md) pour calculer les intégrales.
- Forme générale : $\int_a^b (k_1 f + k_2 g) = k_1\int_a^b f + k_2\int_a^b g$.

---

## Référentiel officiel

* **UAA :** `6GUAA3`, `6SUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Analyse
* **Type :** Propriété

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Intégrale](https://fr.wikipedia.org/wiki/Int%C3%A9grale)
- [Khan Academy — Calcul intégral](https://fr.khanacademy.org) (rechercher « propriétés des intégrales définies »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « intégrale »)

---

## Liens avec d'autres notions

- [Intégrale définie](definite-integral.md)
- [Formule de Newton-Leibniz](newton-leibniz-formula.md)
- [Théorème fondamental de l'analyse](fundamental-theorem-of-calculus.md)
- [Règles de dérivation](differentiation-rules.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
