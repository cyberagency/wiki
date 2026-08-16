# Suite géométrique

## Objectif d'apprentissage

Reconnaître une suite géométrique, déterminer sa raison à partir de termes connus, et calculer ses termes à partir de la définition par récurrence ou du terme général.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Suite arithmétique](arithmetic-sequence.md)
- [Propriétés des puissances](power-properties.md)
- [Modèle de croissance](growth-model-base.md)

---

## En bref

Une **suite géométrique** est une suite de nombres où l'on passe d'un terme au suivant en **multipliant toujours par la même quantité**, appelée **raison** $q$. Exemple : $2, 6, 18, 54, \dots$ (on multiplie par $3$ à chaque fois). C'est la version « discrète » du modèle de croissance exponentielle.

---

## Définition

### Définition précise

Soit une suite $(u_n)$ de premier terme $u_1$ (ou $u_0$). La suite est **géométrique** s'il existe une constante réelle $q \neq 0$, appelée **raison**, telle que

$$ u_{n+1} = q \cdot u_n \quad \text{pour tout } n \geq 1. $$

Le terme général s'écrit :

$$ u_n = u_1 \cdot q^{\,n-1}. $$

**Hypothèses :** $q$ est le même pour toutes les paires de termes consécutifs ; $q \neq 0$ (sinon la suite serait nulle dès le deuxième terme).
**Conclusion :** la suite est entièrement déterminée par $u_1$ et $q$ ; chaque terme s'obtient en multipliant le précédent par $q$.

**Sens de variation selon $q$ (pour $u_1 > 0$) :**
- $q > 1$ : la suite est **croissante** ;
- $0 < q < 1$ : la suite est **décroissante** ;
- $q = 1$ : la suite est **constante** ;
- $q < 0$ : les termes **alternent de signe**.

**Reconnaître une suite géométrique :** on calcule le quotient $\dfrac{u_{k+1}}{u_k}$ ; s'il est le même pour toutes les paires consécutives, la suite est géométrique et ce quotient est $q$.

---

## Pourquoi cette notion est-elle utile ?

- Elle modélise toute évolution par **pourcentage constant** : intérêts composés, croissance d'une population, dépréciation d'un bien, dédoublement d'une culture.
- Un taux de $p\,\%$ par période se traduit par $q = 1 \pm \dfrac{p}{100}$ : la suite géométrique est l'outil naturel dès qu'un pourcentage s'applique à un montant qui change.
- Elle permet de comparer des croissances : suite arithmétique (ajout) versus suite géométrique (multiplication), et de constater que la géométrique « écrase » l'autre à long terme.
- Dans la progression FWB, elle prolonge le modèle de croissance exponentielle et prépare les fonctions exponentielles et leurs logarithmes.

---

## Méthode

1. **Vérifier le type de suite** : calculer les quotients $\dfrac{u_{k+1}}{u_k}$ entre deux ou trois paires consécutives ; s'ils sont égaux, la suite est géométrique de raison $q$ égale à ce quotient.
2. **Convertir un pourcentage en raison** : hausse de $p\,\%$ ⟶ $q = 1 + \dfrac{p}{100}$ ; baisse de $p\,\%$ ⟶ $q = 1 - \dfrac{p}{100}$.
3. **Écrire la récurrence** : $u_{n+1} = q \cdot u_n$, puis enchaîner les multiplications.
4. **Utiliser le terme général** : $u_n = u_1 \cdot q^{\,n-1}$ pour un terme éloigné.
5. **Contrôler** : retirer $q$ à rebours (diviser) doit redonner les premiers termes ; vérifier le signe quand $q < 0$.

---

## Exemple 1 — Termes successifs et raison

**Énoncé :** Soit une suite géométrique de premier terme $u_1 = 2$ et de raison $q = 3$. Calculer les cinq premiers termes.

**Résolution :**
- Récurrence : $u_{n+1} = 3\,u_n$.
- $u_2 = 2 \times 3 = 6$ ; $u_3 = 6 \times 3 = 18$ ; $u_4 = 18 \times 3 = 54$ ; $u_5 = 54 \times 3 = 162$.
- Suite : $2, 6, 18, 54, 162$.

**Vérification :** chaque quotient consécutif vaut bien $3$ : $\dfrac{6}{2}=3$, $\dfrac{18}{6}=3$, $\dfrac{54}{18}=3$, $\dfrac{162}{54}=3$. Retrouver $q$ à partir de deux termes : si $u_2 = 8$ et $u_5 = 64$, alors $u_5 = u_2\,q^{3}$ (3 sauts), donc $q^3 = \dfrac{64}{8} = 8$ et $q = 2$ ; on vérifie $4, 8, 16, 32, 64$.

---

## Exemple 2 — Population qui décroît de 5 % par an

**Énoncé :** Une ville compte $5\,000$ habitants et sa population diminue de $5\,\%$ par an. Combien reste-t-il d'habitants après 3 ans ?

**Résolution :**
- Modélisation : une baisse de $5\,\%$ donne $q = 1 - \dfrac{5}{100} = 0{,}95$. La population après $n$ ans est $u_n = 5\,000 \times 0{,}95^n$.
- Calcul : $u_3 = 5\,000 \times 0{,}95^3$.
- $0{,}95^2 = 0{,}9025$ ; $0{,}95^3 = 0{,}9025 \times 0{,}95 = 0{,}857375$.
- $u_3 = 5\,000 \times 0{,}857375 = 4\,286{,}875 \approx 4\,287$ habitants.

**Vérification :** énumération : $5\,000 \to 4\,750 \to 4\,512{,}5 \to 4\,286{,}875$. L'ordre de grandeur est plausible : trois baisses successives de $5\,\%$ réduisent d'environ $14\,\%$ (et non de $15\,\%$, car chaque baisse porte sur un montant plus petit). Le résultat final se **tronque** à $4\,287$ habitants : une population ne se coupe pas en fractions d'individu.

---

## Erreurs fréquentes

- **Confondre raison et addition** : écrire $u_{n+1} = u_n + q$ (formule arithmétique) au lieu de $u_{n+1} = q \cdot u_n$.
- **Confondre taux et raison** : une baisse de $5\,\%$ se traduit par $q = 0{,}95$, pas par $q = -0{,}05$ ni par $q = 0{,}05$.
- **Soustraire les pourcentages de tête** : trois baisses de $5\,\%$ ne font pas $-15\,\%$ ; on multiplie $0{,}95^3$, pas $1 - 3 \times 0{,}05$.
- **Compter les sauts de travers** : entre $u_2$ et $u_5$, il y a $5-2 = 3$ multiplications par $q$, d'où $q^3$, pas $q^4$.
- **Oublier la numérotation** : si le premier terme est $u_0$, alors $u_n = u_0\,q^{\,n}$ ; mélanger les deux notations fausse l'exposant.

---

## À retenir

- Définition : suite géométrique ⟺ $\dfrac{u_{k+1}}{u_k} = q$ (constante, $q \neq 0$).
- Récurrence : $u_{n+1} = q \cdot u_n$ ; terme général : $u_n = u_1\,q^{\,n-1}$.
- Pourcentage : hausse de $p\,\%$ ⟶ $q = 1 + \dfrac{p}{100}$ ; baisse ⟶ $q = 1 - \dfrac{p}{100}$.
- $q < 0$ : les signes alternent ; $|q| < 1$ : les termes tendent vers 0.
- Suite logique : la somme des termes d'une suite géométrique a une formule propre (page suivante).

---

## Référentiel officiel

* **UAA :** `5GUAA2`, `5BUAA2`, `5SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Suites
* **Type :** Concept

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Base + Scientifique (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Suites géométriques (rechercher « suites géométriques »)](https://fr.khanacademy.org)
* [Wikipédia — Suite géométrique](https://fr.wikipedia.org/wiki/Suite_géométrique)
* [Wikipédia — Croissance exponentielle](https://fr.wikipedia.org/wiki/Croissance_exponentielle)
* [Maths-et-tiques — Suites géométriques (rechercher « suites géométriques »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Somme d'une suite géométrique](geometric-series-sum.md)
- [Suite arithmétique](arithmetic-sequence.md)
- [Propriétés des puissances et des exponentielles](exponential-properties.md)
- [Modèle de croissance](growth-model-base.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
