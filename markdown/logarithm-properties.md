# Propriétés logarithmiques

## Objectif d'apprentissage

Utiliser les propriétés du logarithme (produit, quotient, puissance, changement de base) pour transformer et simplifier des expressions logarithmiques, et les appliquer à la résolution d'équations et de problèmes concrets.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés des puissances](power-properties.md)
- [Propriétés exponentielles](exponential-properties.md)
- [Limite d'une fonction](function-limit.md)

---

## En bref

Le logarithme de base $a$ est l'inverse de la fonction exponentielle de base $a$ : $\log_a x$ est l'exposant qu'il faut donner à $a$ pour obtenir $x$. Les propriétés logarithmiques transforment produit en somme, quotient en différence et puissance en facteur : c'est ce qui « fait tomber » les exposants dans les équations.

---

## Définition

### Définition précise

Soit $a>0$, $a\neq 1$. Pour $x>0$, on définit $\log_a x$ par :

> $$ y = \log_a x \iff a^y = x $$

Les propriétés principales (pour $x>0$, $y>0$, $k\in\mathbb R$) :

> $$ \log_a 1 = 0, \qquad \log_a a = 1, \qquad \log_a(a^x)=x $$
> $$ \log_a(xy)=\log_a x+\log_a y, \qquad \log_a\!\left(\frac{x}{y}\right)=\log_a x-\log_a y, \qquad \log_a(x^k)=k\,\log_a x $$

**Changement de base :** $\log_a x=\dfrac{\log_b x}{\log_b a}$ pour toute base $b>0$, $b\neq 1$.

**Hypothèses :** les quantités dont on prend le logarithme doivent être strictement positives.
**Conclusion :** toute expression en $\log_a$ d'un produit, quotient ou puissance se réécrit comme somme, différence ou facteur.
**Cas particulier :** le logarithme népérien $\ln=\log_e$ et le logarithme décimal $\log=\log_{10}$ sont les deux bases usuelles.

---

## Pourquoi cette notion est-elle utile ?

- Elle résout les équations où l'inconnue est en exposant : $2^{t/4}=8$ devient une simple équation linéaire.
- Elle linéarise les données : les graphiques semi-logarithmiques (échelles de Richter, décibels, pH) reposent sur $\log$.
- Elle simplifie les grands produits en sciences : un produit de facteurs devient une somme.
- En FWB, elle suit les [Propriétés exponentielles](exponential-properties.md) et prépare [Logarithme et exponentielle réciproques](log-exp-inverse.md).

---

## Méthode

1. **Vérifier** que toutes les expressions sous un logarithme sont strictement positives.
2. **Décomposer** les nombres : $\log_3 81$ devient $\log_3(3^4)=4$.
3. **Appliquer** les règles dans l'ordre : produit/quotient en premier, puis puissance $k\log_a x$.
4. **Changer de base** si la calculatrice ou l'énoncé impose une autre base.
5. **Vérifier** en réinjectant dans la définition : $\log_a x = v \iff a^v = x$.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer $A=\log_3 81-\log_3 9+\log_3 1$.

**Résolution :**

$81=3^4$ donc $\log_3 81=4$ ; $9=3^2$ donc $\log_3 9=2$ ; $\log_3 1=0$.

$$ A=4-2+0=2 $$

**Vérification :** la règle du quotient donne $\log_3 81-\log_3 9=\log_3\frac{81}{9}=\log_3 9=2$, puis $+0$. On retrouve $2$. De plus $\log_3 9=2$ car $3^2=9$. ✓

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un placement double de valeur tous les 4 ans. La valeur suit $V(t)=1000\cdot 2^{t/4}$ ($t$ en années, $V$ en euros). Après combien de temps la valeur atteint-elle 8000 € ?

**Résolution :**

- Modélisation : résoudre $1000\cdot 2^{t/4}=8000$.
- Calculs : $2^{t/4}=8$. On prend le logarithme de base 2 des deux membres :
  $\log_2\!\left(2^{t/4}\right)=\log_2 8 \Rightarrow \dfrac{t}{4}\,\log_2 2 = 3 \Rightarrow \dfrac{t}{4}=3 \Rightarrow t=12$ années.
- Vérification : $V(12)=1000\cdot 2^{12/4}=1000\cdot 2^3=1000\cdot 8=8000$ €. Cohérent : pour doubler il faut 4 ans, donc trois doublements (×8) demandent 12 ans.

---

## Erreurs fréquentes

- **Écrire $\log_a(x+y)=\log_a x+\log_a y$** : la règle ne vaut que pour un produit.
- **Écrire $\log_a(x^k)=(\log_a x)^k$** : on sort l'exposant en facteur, $k\,\log_a x$.
- **Oublier le domaine** : $\log_a x$ n'existe que si $x>0$ ; $\log_a(-4)$ est indéfini.
- **Confondre $\log_a a=1$ et $\log_a 1=0$** : $\log_a a=1$ (car $a^1=a$), $\log_a 1=0$ (car $a^0=1$).
- **Mélanger les bases** : $\log_2 8 + \log_3 9$ ne se combine pas en un seul logarithme.

---

## À retenir

- $y=\log_a x \iff a^y=x$ ; $x>0$, $a>0$, $a\neq 1$.
- $\log_a(xy)=\log_a x+\log_a y$ ; $\log_a(x/y)=\log_a x-\log_a y$ ; $\log_a(x^k)=k\log_a x$.
- $\log_a 1=0$, $\log_a a=1$, $\log_a(a^x)=x$.
- Utilité majeure : faire « descendre » les exposants pour résoudre des équations.
- La suite naturelle est la réciprocité avec l'exponentielle : [Logarithme et exponentielle réciproques](log-exp-inverse.md).

---

## Référentiel officiel

* **UAA :** `6GUAA4`, `6SUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Analyse
* **Type :** Propriété

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Logarithme](https://fr.wikipedia.org/wiki/Logarithme)
- [Khan Academy — Logarithmes](https://fr.khanacademy.org) (rechercher « propriétés des logarithmes »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « fonction logarithme »)

---

## Liens avec d'autres notions

- [Propriétés des puissances](power-properties.md)
- [Propriétés exponentielles](exponential-properties.md)
- [Logarithme et exponentielle réciproques](log-exp-inverse.md)
- [Règles de dérivation](differentiation-rules.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
