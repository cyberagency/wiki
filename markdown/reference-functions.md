# Propriétés des fonctions de référence

## Objectif d'apprentissage

Connaître les propriétés essentielles des fonctions de référence (constante, identité, affine, carré, cube, inverse, valeur absolue, racine carrée) : domaine, monotonie, parité, signe et allure du graphe, et reconnaître quelle fonction de référence modélise une situation donnée.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Fonction affine](linear-function.md)
- [Relation y = ax](relation-y-equals-ax.md)
- [Propriétés des racines carrées](square-root-properties.md)
- [Propriétés des puissances](power-properties.md)

---

## En bref

Les fonctions de référence sont le « catalogue » des graphes de base : $x \mapsto x$ (droite), $x \mapsto x^2$ (parabole), $x \mapsto x^3$, $x \mapsto \dfrac1x$ (hyperbole), $x \mapsto \sqrt{x}$, $x \mapsto |x|$. Toute fonction étudiée au secondaire se ramène à l'une d'elles par translation, étirement ou déformation. Connaître leur allure et leurs propriétés permet d'enchaîner : dérivée, limites, périodicité.

---

## Définition

### Définition précise

Une **fonction de référence** est une fonction dont le graphe sert de modèle de base.

> **Tableau des fonctions de référence :**
>
> | Fonction | Domaine | Monotonie | Parité | Signe |
> |---|---|---|---|---|
> | $f(x) = x$ | $\mathbb R$ | croissante | impaire | comme $x$ |
> | $f(x) = x^2$ | $\mathbb R$ | décroissante sur $]-\infty,0]$, croissante sur $[0,+\infty[$ | paire | $\ge 0$ |
> | $f(x) = x^3$ | $\mathbb R$ | croissante | impaire | comme $x$ |
> | $f(x) = \dfrac1x$ | $\mathbb R^*$ | décroissante sur $]-\infty,0[$ et sur $]0,+\infty[$ | impaire | comme $x$ |
> | $f(x) = \sqrt{x}$ | $[0,+\infty[$ | croissante | — | $\ge 0$ |
> | $f(x) = \lvert x\rvert$ | $\mathbb R$ | décroissante puis croissante | paire | $\ge 0$ |
> | $f(x) = ax+b$ | $\mathbb R$ | croissante si $a>0$, décroissante si $a<0$, constante si $a=0$ | — | selon le signe |

**Hypothèses :** ces fonctions sont définies sur leurs domaines respectifs (attention à $\mathbb R^*$ pour $x \mapsto \frac1x$ et à $[0,+\infty[$ pour $x \mapsto \sqrt{x}$).

**Conclusion :** connaître le domaine, la monotonie, la parité, le signe et l'allure du graphe de chaque fonction de référence permet de décrire n'importe quelle fonction construite à partir d'elles.

---

## Pourquoi cette notion est-elle utile ?

- **Reconnaître un graphe** : une parabole tournée vers le haut évoque $x^2$, une hyperbole $1/x$, une « ligne brisée » la valeur absolue.
- **Modéliser** : l'aire d'un carré en fonction du côté ($x^2$), le volume d'un cube ($x^3$), le prix unitaire d'une dépense partagée ($1/x$), le côté d'un carré en fonction de son aire ($\sqrt{x}$).
- **Étudier les fonctions transformées** : $f(x) = (x-2)^2 + 1$ est une parabole translatée ; on exploite les propriétés de $x^2$ sans repartir de zéro.
- **Préparer l'analyse** : monotonie, extremum, asymptotes et dérivée s'étudient d'abord sur ces fonctions de base.

---

## Méthode

**1. Identifier la fonction de référence** présente dans l'expression (le « noyau » : carré, cube, inverse, racine, valeur absolue).

**2. Écrire le domaine** : pas de dénominateur nul pour $\frac1x$, pas de radicande négatif pour $\sqrt{x}$.

**3. Transposer les propriétés** : une translation horizontale ou verticale déplace le graphe sans changer sa forme ni sa monotonie ; un facteur $k > 0$ devant $x^2$ ne change ni le domaine ni la parité, seulement l'étirement.

**4. Vérifier sur quelques valeurs** : calculer $f$ en des points clés (0, 1, $-1$) et vérifier l'allure et les propriétés annoncées.

**5. Conclure par une phrase** : domaine, monotonie, parité, signe, allure du graphe.

---

## Exemple 1 — Application directe

**Énoncé :** Comparer les fonctions $f(x) = x^2$ et $g(x) = x^3$ sur l'intervalle $[0,2]$.

**Résolution :**
1. Valeurs : $f(0)=0$, $g(0)=0$ ; $f(1)=1$, $g(1)=1$ ; $f(2)=4$, $g(2)=8$.
2. Pour $0<x<1$ : $x^3 = x^2 \cdot x < x^2$ (multiplier par $x<1$ diminue). Exemple : $f(0{,}5)=0{,}25$ et $g(0{,}5)=0{,}125$.
3. Pour $x>1$ : $x^3 = x^2 \cdot x > x^2$. Exemple : $f(1{,}5)=2{,}25$ et $g(1{,}5)=3{,}375$.
4. En $x=0$ et $x=1$, les deux fonctions coïncident.

**Vérification :** $0{,}125 < 0{,}25$ et $3{,}375 > 2{,}25$ ✓ : la parabole $x^2$ domine l'hypercube $x^3$ entre 0 et 1, et l'inverse après 1. Les deux fonctions sont croissantes sur $[0,2]$, mais $x^3$ croît plus vite dès que $x>1$ : $g(2)-g(1) = 7 > f(2)-f(1) = 3$ ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un groupe de $n$ amis partage équitablement une note de restaurant de 180 €. Le montant payé par personne est $m(n) = \dfrac{180}{n}$.

a) Identifier la fonction de référence ; b) calculer le montant pour $n = 6$ et $n = 9$ ; c) conclure sur la monotonie.

**Résolution :**
- Modélisation : $m(n) = 180 \times \dfrac1n$ est une **fonction inverse** ($x \mapsto \dfrac1x$) multipliée par 180, définie pour $n \in \mathbb N^*$.
- Calculs :
  $$ m(6) = \frac{180}{6} = 30\ \text{€}, \qquad m(9) = \frac{180}{9} = 20\ \text{€} $$
- Vérification : la fonction inverse est décroissante sur $]0,+\infty[$ ; ici $9 > 6$ donne bien $m(9) = 20 < 30 = m(6)$ ✓. Pour $n$ très grand, la part tend vers 0 sans jamais être négative — comportement attendu d'une hyperbole ; et le produit $n \times m(n) = 180$ est constant, signature de la proportionnalité inverse (ici multipliée).

**Conclusion :** la part par personne est donnée par une fonction inverse décroissante.

---

## Erreurs fréquentes

- **Oublier le domaine de $\dfrac1x$** : en $x=0$ la fonction inverse n'existe pas ; « décroissante sur $\mathbb R$ » est faux, il faut séparer $]-\infty,0[$ et $]0,+\infty[$.
- **Dire que $x \mapsto x^2$ est croissante partout** : elle est décroissante sur $]-\infty,0]$ puis croissante sur $[0,+\infty[$ ; c'est une parabole, pas une droite.
- **Confondre $(-x)^2$ et $(-x)^3$** : $(-x)^2 = x^2$ (parité paire) mais $(-x)^3 = -x^3$ (parité impaire) ; ce n'est pas un détail, c'est l'allure du graphe.
- **Croire que $\sqrt{x}$ est définie pour tout réel** : $\sqrt{x}$ exige $x \ge 0$ ; $\sqrt{-4}$ n'existe pas dans $\mathbb R$.
- **Confondre fonction inverse et fonction affine décroissante** : $1/x$ est une hyperbole avec deux branches, pas une droite ; elle ne croise jamais l'axe des abscisses.

---

## À retenir

- Fonctions de référence : $x$, $x^2$, $x^3$, $\dfrac1x$, $\sqrt{x}$, $\lvert x\rvert$, $ax+b$.
- Pour chacune : domaine, monotonie, parité, signe, allure du graphe.
- $x^2$ paire (parabole), $x^3$ impaire, $1/x$ impaire avec deux branches, $\sqrt{x}$ seulement sur $[0,+\infty[$.
- Transpositions : $k\,f(x-h)+v$ déplace et étire le graphe sans changer ses propriétés structurelles.
- Ces fonctions de référence serviront de base à l'étude des [fonctions trigonométriques](trig-periodicity.md) et des fonctions dérivables.

---

## Référentiel officiel

* **UAA :** `4UAA4`
* **Année :** 4e
* **Domaine :** Fonctions
* **Type :** Propriété

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Fonction (mathématiques)](https://fr.wikipedia.org/wiki/Fonction_(math%C3%A9matiques))
* [Khan Academy — Fonctions](https://fr.khanacademy.org/math/algebre) (rechercher « fonctions de référence »)
* [Maths et tiques — Fonctions](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Fonction affine](linear-function.md)
- [Relation y = ax](relation-y-equals-ax.md)
- [Formule quadratique](quadratic-formula.md)
- [Asymptote](asymptote.md)
- [Périodicité des fonctions trigonométriques](trig-periodicity.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
