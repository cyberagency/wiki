# Limite d'une fonction

## Objectif d'apprentissage

Déterminer la limite d'une fonction en un point et à l'infini, distinguer les cas où la limite est finie, infinie ou n'existe pas, et lever les formes indéterminées par factorisation ou simplification en utilisant les fonctions de référence.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Fonction du premier degré](linear-function.md) et les fonctions de référence ;
- [Propriétés des fonctions de référence](reference-functions.md) ;
- la factorisation (notamment les identités remarquables) — voir [Identités remarquables](remarkable-identities.md).

---

## En bref

« La limite de $f$ en $a$ est $L$ » signifie : quand $x$ se rapproche de $a$ (ou grandit), les valeurs $f(x)$ se rapprochent d'une valeur $L$ aussi près qu'on veut. La limite décrit le **comportement** de la fonction, pas nécessairement sa valeur en $a$ : elle est l'outil qui permet de parler de ce qui se passe « juste à côté » ou « très loin ».

$$\lim_{x \to a} f(x) = L \quad \text{et} \quad \lim_{x \to \infty} f(x) = L$$

---

## Définition

### Définition précise

Soit $f$ une fonction définie au voisinage de $a$ (sauf éventuellement en $a$).

> **Limite finie en $a$ :** $\displaystyle\lim_{x\to a} f(x) = L$ si $f(x)$ peut être rendu aussi proche de $L$ que l'on veut, pourvu que $x$ soit suffisamment proche de $a$.
>
> **Limite à l'infini :** $\displaystyle\lim_{x\to +\infty} f(x) = L$ si $f(x)$ se rapproche de $L$ quand $x$ devient très grand.
>
> **Limite infinie :** $\displaystyle\lim_{x\to a} f(x) = +\infty$ si $f(x)$ dépasse tout réel donné pour $x$ assez proche de $a$ (de même pour $-\infty$).

**Hypothèses :** $f$ doit être définie au voisinage de $a$ ; $a$ peut être une valeur interdite de $f$.
**Conclusion :** si la limite existe, elle est unique ; $f(a)$ peut différer de $\lim_{x\to a} f(x)$ (la limite ne dépend pas de la valeur en $a$).
**Preuve (idée) :** définition en $\varepsilon$ et $\delta$ (au programme de l'enseignement supérieur ; au secondaire, on l'utilise de façon intuitive et par les fonctions de référence).

---

## Pourquoi cette notion est-elle utile ?

- **Comprendre les valeurs interdites** : une fonction rationnelle « explose » à l'infini près d'un pôle — la limite infinie explique l'asymptote verticale (voir [Asymptote](asymptote.md)).
- **Lire le comportement à l'infini** : la limite horizontale ou oblique décrit comment le graphe se comporte « très loin ».
- **Fondement de la dérivation** : le nombre dérivé est une limite de taux de variation — voir [Nombre dérivé](derivative-number.md).
- **Préparer la continuité** : $f$ est continue en $a$ ssi $\lim_{x\to a} f(x) = f(a)$ — voir [Continuité](continuity.md).

---

## Méthode

**1. Repérer le type de question** : limite en une valeur finie (souvent une valeur interdite) ou à l'infini.

**2. Tenter la substitution directe :**
- si $a$ est dans le domaine et $f(a)$ existe : $\lim_{x\to a} f(x) = f(a)$ ;
- si $a$ est une valeur interdite et la limite est $\frac{c}{0}$ avec $c\neq 0$ : la limite est $+\infty$ ou $-\infty$ (étudier le signe du dénominateur autour de $a$) ;
- si le calcul donne $\frac{0}{0}$ : forme indéterminée → passer à l'étape 3.

**3. Lever la forme indéterminée :**
- factoriser numérateur et dénominateur puis simplifier ;
- diviser par le terme dominant (à l'infini pour les polynômes et fractions rationnelles).

**4. Conclure** et vérifier la cohérence avec le graphe (asymptote verticale/horizontale éventuelle).

---

## Exemple 1 — Application directe

**Énoncé :** Calculer $\displaystyle\lim_{x\to 2} \frac{x^2 - 4}{x - 2}$.

**Résolution :**
1. Substitution : $\frac{2^2 - 4}{2 - 2} = \frac{0}{0}$ : forme indéterminée.
2. Factorisation : $x^2 - 4 = (x-2)(x+2)$ (différence de carrés).
3. Simplification : $\dfrac{x^2 - 4}{x - 2} = \dfrac{(x-2)(x+2)}{x-2} = x+2$ (pour $x \neq 2$).
4. Limite :
   $$\lim_{x\to 2} \frac{x^2 - 4}{x - 2} = \lim_{x\to 2} (x + 2) = 4$$

**Vérification :** pour $x$ proche de 2, par exemple $x = 1{,}9$ : $\frac{1{,}9^2-4}{1{,}9-2} = \frac{3{,}61-4}{-0{,}1} = \frac{-0{,}39}{-0{,}1} = 3{,}9$ ; et $x = 2{,}1$ : $\frac{4{,}41-4}{0{,}1} = \frac{0{,}41}{0{,}1} = 4{,}1$. Les valeurs approchent bien 4 ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** La concentration d'un médicament dans le sang (en mg/L) est modélisée par $C(t) = \dfrac{3t + 1}{t + 2}$ où $t$ est le temps en heures. Que devient la concentration à très long terme ?

**Résolution :**
- Modélisation : on cherche $\displaystyle\lim_{t\to +\infty} \frac{3t + 1}{t + 2}$.
- Calculs : on divise numérateur et dénominateur par $t$ (terme dominant) :
  $$\frac{3t + 1}{t + 2} = \frac{3 + \frac{1}{t}}{1 + \frac{2}{t}} \xrightarrow[t\to +\infty]{} \frac{3 + 0}{1 + 0} = 3$$
- Vérification : pour $t = 100$ : $C(100) = \frac{301}{102} \approx 2{,}95$ ; pour $t = 1000$ : $C(1000) = \frac{3001}{1002} \approx 2{,}995$ : les valeurs se rapprochent de 3 ✓.

**Conclusion :** à très long terme, la concentration tend vers 3 mg/L : le graphe de $C$ admet une asymptote horizontale d'équation $y = 3$.

---

## Erreurs fréquentes

- **Conclure que $\frac{0}{0}$ « n'a pas de limite »** : c'est une forme indéterminée qu'il faut lever par factorisation, pas une absence de limite.
- **Affirmer que $f(a)$ est la limite** : la limite en $a$ ignore la valeur $f(a)$ ; pour une fonction définie par morceaux, les deux peuvent différer.
- **Ignorer le signe autour d'une valeur interdite** : $\frac{1}{(x-2)^2} \to +\infty$ des deux côtés, mais $\frac{1}{x-2}$ diverge vers $+\infty$ d'un côté et $-\infty$ de l'autre.
- **Diviser par un terme qui s'annule** : dans la forme $\frac{0}{0}$, on simplifie $(x-2)$ — on ne peut le faire qu'après factorisation et en notant $x\neq 2$.
- **Confondre limite à l'infini et valeur atteinte** : la fonction peut tendre vers $L$ sans jamais l'atteindre.

---

## À retenir

- $\lim_{x\to a} f(x) = L$ : $f(x)$ se rapproche de $L$ quand $x$ approche $a$.
- Forme $\frac{0}{0}$ : factoriser puis simplifier.
- Forme $\frac{c}{0}$ ($c\neq 0$) : limite infinie, avec étude du signe.
- À l'infini : diviser par le terme dominant.
- La limite n'est pas la valeur en $a$ ; elle décrit le comportement.

---

## Référentiel officiel

* **UAA :** `5GUAA3`, `5SUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Analyse
* **Type :** Concept

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Limite d'une fonction](https://fr.wikipedia.org/wiki/Limite_d%27une_fonction)
* [Khan Academy — Analyse : limites](https://fr.khanacademy.org/math) (rechercher « limites »)
* [Maths et tiques — Limites de fonctions](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Continuité](continuity.md)
- [Asymptote](asymptote.md)
- [Nombre dérivé](derivative-number.md)
- [Intégrale définie](definite-integral.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
