# Asymptote

## Objectif d'apprentissage

Identifier et justifier les asymptotes verticales, horizontales et obliques d'une fonction à partir des limites, et décrire le comportement du graphe au voisinage de l'infini ou d'une valeur interdite.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Limite d'une fonction](function-limit.md)
- [Continuité](continuity.md)
- [Propriétés des fonctions de référence](reference-functions.md)
- [Fonction du premier degré](linear-function.md)

---

## En bref

Une **asymptote** est une droite dont le graphe d'une fonction se rapproche indéfiniment sans jamais l'atteindre (en général). Il en existe trois types : **verticale** (le graphe « monte à l'infini » le long d'une droite $x = a$), **horizontale** (le graphe se stabilise vers une valeur $y = b$), et **oblique** (le graphe se rapproche d'une droite $y = ax+b$ de pente non nulle).

---

## Définition

### Définition précise

Soit $f$ une fonction.

**Asymptote verticale $x = a$ :** au moins une des limites latérales en $a$ est infinie :

$$ \lim_{x \to a^-} f(x) = \pm\infty \quad \text{ou} \quad \lim_{x \to a^+} f(x) = \pm\infty. $$

En pratique, $a$ est souvent une valeur où le dénominateur d'une fraction s'annule.

**Asymptote horizontale $y = b$ :**

$$ \lim_{x \to +\infty} f(x) = b \quad \text{ou} \quad \lim_{x \to -\infty} f(x) = b. $$

Le graphe se stabilise vers la hauteur $b$ quand $x$ devient très grand en valeur absolue.

**Asymptote oblique $y = ax+b$ (avec $a \neq 0$) :**

$$ \lim_{x \to \pm\infty} \big( f(x) - (ax+b) \big) = 0. $$

Le graphe se rapproche de la droite sans jamais (généralement) la rejoindre.

**Hypothèses :** la fonction est définie au voisinage des valeurs considérées (sauf éventuellement en $a$) ; les limites doivent être calculées rigoureusement, pas devinées sur un graphique.
**Conclusion :** connaître les asymptotes décrit le comportement « aux bords » du graphe : ce qu'il devient très loin ou au voisinage d'une valeur interdite.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet de **prévoir le comportement à l'infini** : coût moyen qui se stabilise, concentration d'un médicament qui tend vers un plafond, population qui tend vers une capacité limite.
- Elle sert à **tracer correctement une courbe** : l'allure générale (branches infinies, stabilisation) se dessine avant tout calcul de points.
- Elle est exigée pour l'étude complète de fonctions (dérivées, tangentes, tableaux de variation) en 5e-6e et pour la compréhension des limites.
- Dans la progression FWB, elle articule la limite d'une fonction (page précédente) avec l'étude de fonctions rationnelles et la continuité.

---

## Méthode

1. **Chercher les asymptotes verticales** : repérer les valeurs hors domaine (dénominateur nul), calculer les limites à gauche et à droite en chacune.
2. **Chercher les asymptotes horizontales** : calculer les limites en $+\infty$ et en $-\infty$ ; si l'une est un nombre fini $b$, la droite $y=b$ est asymptote.
3. **Chercher une asymptote oblique** (si pas d'asymptote horizontale) : écrire la fonction sous la forme $ax+b + \dfrac{R(x)}{D(x)}$ où $\dfrac{R(x)}{D(x)} \to 0$ ; ou calculer $\lim \dfrac{f(x)}{x} = a$ puis $\lim (f(x) - ax) = b$.
4. **Vérifier** avec quelques valeurs numériques proches de l'infini ou de la valeur interdite.
5. **Tracer** : la courbe s'approche de la droite sans la toucher (sauf cas particuliers où elle la coupe).

---

## Exemple 1 — Asymptotes verticale et horizontale d'une fonction homographique

**Énoncé :** Déterminer les asymptotes de $f(x) = \dfrac{2x+1}{x-1}$.

**Résolution :**
- Domaine : $x - 1 = 0$, donc $x = 1$ est exclu.
- Asymptote verticale : $\lim_{x \to 1^+} \dfrac{2x+1}{x-1} = +\infty$ (numérateur voisin de $3 > 0$, dénominateur tend vers $0^+$) ; $\lim_{x \to 1^-} = -\infty$. La droite $x=1$ est asymptote verticale.
- Réécriture : $\dfrac{2x+1}{x-1} = 2 + \dfrac{3}{x-1}$ (car $2(x-1) + 3 = 2x + 1$).
- Asymptote horizontale : quand $x \to \pm\infty$, $\dfrac{3}{x-1} \to 0$, donc $f(x) \to 2$. La droite $y = 2$ est asymptote horizontale.

**Vérification :** valeurs numériques : $f(2) = 5$, $f(10) = \dfrac{21}{9} \approx 2{,}33$, $f(100) = \dfrac{201}{99} \approx 2{,}03$ : le graphe se rapproche bien de $y = 2$ par le haut. Côté vertical : $f(1{,}1) = \dfrac{3{,}2}{0{,}1} = 32$, très grand : le graphe « monte » le long de $x=1$.

---

## Exemple 2 — Asymptote horizontale d'un coût moyen

**Énoncé :** Une entreprise a un coût fixe de $1\,000$ € et un coût variable de $5$ € par unité. Le coût moyen par unité pour $n$ unités est $C(n) = \dfrac{1000 + 5n}{n}$. Vers quelle valeur tend ce coût moyen quand on produit beaucoup ?

**Résolution :**
- Modélisation : $C(n) = \dfrac{1000}{n} + 5$ (on sépare les deux termes).
- Calcul de la limite : quand $n \to +\infty$, $\dfrac{1000}{n} \to 0$, donc $C(n) \to 5$.
- La droite $y = 5$ (euros par unité) est l'asymptote horizontale ; le coût fixe devient négligeable à grande échelle.

**Vérification :** $C(100) = \dfrac{1500}{100} = 15$ € ; $C(1\,000) = \dfrac{6000}{1000} = 6$ € ; $C(10\,000) = \dfrac{51000}{10\,000} = 5{,}1$ € : le coût moyen s'approche bien de 5 € sans jamais descendre en dessous (le coût fixe se répartit, il ne disparaît pas). Notons aussi l'asymptote verticale en $n = 0$ : le coût moyen « explose » quand la production est minuscule.

---

## Erreurs fréquentes

- **Confondre valeur interdite et asymptote** : $x = a$ exclu du domaine ne donne une asymptote verticale que si la fonction tend vers l'infini en $a$ (un « trou » avec limite finie n'en est pas une).
- **Croire qu'une asymptote ne coupe jamais le graphe** : un graphe peut couper son asymptote horizontale en un point fini puis s'en approcher ensuite.
- **Confondre asymptote horizontale et pente** : $y = 2$ veut dire que la courbe se stabilise à la hauteur 2, pas qu'elle descend le long d'une droite inclinée.
- **Inverser les rôles dans la réécriture** : pour $f(x) = 2 + \dfrac{3}{x-1}$, l'asymptote horizontale est $y=2$, pas $y=3$.
- **Négliger le signe des limites latérales** : en $x=1$, la fonction tend vers $+\infty$ à droite et $-\infty$ à gauche ; les deux branches sont dessinées de part et d'autre de l'asymptote verticale.

---

## À retenir

- Asymptote verticale $x=a$ : limite infinie en $a$ (souvent dénominateur nul).
- Asymptote horizontale $y=b$ : $f(x) \to b$ quand $x \to \pm\infty$.
- Asymptote oblique $y=ax+b$ : $f(x) - (ax+b) \to 0$ quand $x \to \pm\infty$.
- Réécrire $f$ sous la forme « droite + petit terme qui tend vers 0 » est la méthode la plus sûre.
- Piège majeur : l'asymptote décrit un comportement limite ; elle peut être coupée en un point fini.

---

## Référentiel officiel

* **UAA :** `5GUAA3`, `5SUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Analyse
* **Type :** Concept

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Asymptotes (rechercher « asymptote »)](https://fr.khanacademy.org)
* [Wikipédia — Asymptote](https://fr.wikipedia.org/wiki/Asymptote)
* [Wikipédia — Fonction homographique](https://fr.wikipedia.org/wiki/Fonction_homographique)
* [Maths-et-tiques — Limites et asymptotes (rechercher « asymptote »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Limite d'une fonction](function-limit.md)
- [Continuité](continuity.md)
- [Dérivée et tangente](derivative-and-tangent.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
