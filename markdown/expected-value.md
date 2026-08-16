# Espérance mathématique

## Objectif d'apprentissage

Calculer l'espérance d'une variable aléatoire discrète comme somme pondérée des valeurs par leurs probabilités, l'interpréter comme moyenne à long terme et l'utiliser pour comparer des stratégies ou des jeux.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Probabilité conditionnelle](conditional-probability.md) et la notion de variable aléatoire ;
- les statistiques descriptives (moyenne d'une série) — voir [Statistique à deux variables](bivariate-statistics-base.md) ;
- les probabilités de base : univers, événement, distribution de probabilité.

---

## En bref

À chaque résultat d'une expérience, on associe un nombre (gain, note, durée). L'espérance est la **moyenne des valeurs pondérée par leurs probabilités** : c'est le résultat moyen que l'on obtiendrait après un très grand nombre de répétitions.

$$E(X) = \sum_{i} x_i \, P(X = x_i)$$

---

## Définition

### Définition précise

Soit $X$ une variable aléatoire discrète prenant les valeurs $x_1, x_2, \dots, x_n$ avec probabilités $p_1, p_2, \dots, p_n$.

**Espérance mathématique de $X$ :**
$$E(X) = \sum_{i=1}^{n} x_i \, p_i = x_1 p_1 + x_2 p_2 + \dots + x_n p_n$$

**Hypothèses :** les $p_i$ sont des probabilités ($0 \le p_i \le 1$, $\sum_i p_i = 1$) ; $X$ ne prend qu'un nombre fini de valeurs.
**Conclusion :** $E(X)$ est une moyenne pondérée ; elle n'est pas nécessairement une valeur prise par $X$.
**Preuve (idée) :** après $N$ répétitions, la valeur $x_i$ apparaît environ $N p_i$ fois ; la moyenne empirique $\frac{1}{N}\sum_i x_i \cdot (N p_i) = \sum_i x_i p_i$ converge vers $E(X)$ quand $N$ devient grand (loi des grands nombres).

---

## Pourquoi cette notion est-elle utile ?

- **Évaluer un jeu ou une assurance** : un jeu est équitable si $E(\text{gain net}) = 0$ ; l'espérance décide de l'opportunité d'un paris.
- **Fixer un prix juste** : un assureur calcule la prime comme l'espérance des remboursements.
- **Comparer des stratégies** : deux plans de production, deux machines, deux placements — on retient celui d'espérance la plus favorable.
- **Moyenne d'une loi** : pour la loi binomiale $B(n, p)$, on obtient $E(X) = np$, outil central de la statistique.

---

## Méthode

**1. Définir la variable $X$** et lister ses valeurs possibles $x_i$.

**2. Construire la distribution de probabilité** : associer chaque $x_i$ à sa probabilité $p_i$ (vérifier $\sum p_i = 1$).

**3. Calculer la somme pondérée** : multiplier chaque valeur par sa probabilité, puis additionner.

**4. Interpréter** : comparer $E(X)$ à un seuil (coût du jeu, prime, gain nul) et non à une valeur singulière.

**5. Vérifier** : $E(X)$ doit être comprise entre la plus petite et la plus grande valeur de $X$ ; refaire le calcul avec les effectifs si les probabilités dérivent d'un dénombrement.

---

## Exemple 1 — Application directe

**Énoncé :** Un stand propose un jeu : on lance un dé équilibré. Si le résultat est 6, on gagne 12 € ; sinon, on ne gagne rien. La participation coûte 2 €. Le jeu est-il équitable ?

**Résolution :**
1. Variable $G$ = gain net (gain brut moins 2 €) : $G = 10$ si 6, $G = -2$ sinon.
2. Distribution : $P(G = 10) = \frac{1}{6}$, $P(G = -2) = \frac{5}{6}$.
3. Calcul :
   $$E(G) = 10 \times \frac{1}{6} + (-2) \times \frac{5}{6} = \frac{10}{6} - \frac{10}{6} = 0$$

**Vérification :** $E(G) = 0$ : en moyenne, on ne gagne ni ne perd rien à long terme. Le jeu est **équitable** ✓. Si la participation passait à 3 €, $E(G) = 12 \times \frac{1}{6} - 3 = -1$ €, le jeu deviendrait défavorable au joueur.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une compagnie d'assurance couvre un véhicule. Chaque année, la probabilité d'un sinistre est de 2 % et le remboursement moyen est alors de 3 000 €. Quelle prime doit-elle fixer pour que son bénéfice espéré soit de 40 € par contrat ?

**Résolution :**
- Modélisation : $X$ = remboursement annuel : $P(X = 3000) = 0{,}02$, $P(X = 0) = 0{,}98$.
- Calcul du remboursement moyen :
  $$E(X) = 3000 \times 0{,}02 + 0 \times 0{,}98 = 60\ \text{€}$$
- La prime $P$ doit dépasser l'espérance des remboursements de 40 € :
  $$P = E(X) + 40 = 60 + 40 = 100\ \text{€}$$
- Vérification : bénéfice espéré par contrat $= P - E(X) = 100 - 60 = 40$ € ✓. Sur 1000 contrats, le bénéfice attendu est de 40 000 €, avec des fluctuations d'une année à l'autre (résumé par la variance).

**Conclusion :** la prime doit être fixée à 100 € par an pour un bénéfice espéré de 40 € par contrat.

---

## Erreurs fréquentes

- **Pondérer par des effectifs au lieu des probabilités** : on doit diviser par le nombre total d'issues pour obtenir des probabilités.
- **Oublier les coûts dans le gain net** : le prix de participation doit être soustrait du gain brut.
- **Confondre espérance et valeur singulière** : $E(X) = 2{,}5$ pour un dé ne signifie pas qu'on obtiendra 2,5 ; c'est une moyenne à long terme.
- **Interpréter $E(X) > 0$ comme une certitude de gagner** : l'espérance est un résultat moyen, pas un résultat garanti.
- **Négliger les probabilités non nulles d'un événement à plusieurs valeurs** : chaque valeur de $X$ doit être listée avec sa probabilité.

---

## À retenir

- $E(X) = \sum_i x_i\, p_i$ : moyenne pondérée par les probabilités.
- Pour un jeu : équitable si $E(\text{gain net}) = 0$.
- Pour la loi binomiale $B(n, p)$ : $E(X) = np$.
- $E(X)$ est toujours entre la plus petite et la plus grande valeur de $X$.
- L'espérance éclaire la décision à long terme, pas le résultat d'un tirage isolé.

---

## Référentiel officiel

* **UAA :** `6GUAA2`, `6BUAA2`, `6SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Probabilités
* **Type :** Mesure

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Espérance mathématique](https://fr.wikipedia.org/wiki/Esp%C3%A9rance_math%C3%A9matique)
* [Khan Academy — Mathématiques : probabilités](https://fr.khanacademy.org/math) (rechercher « espérance »)
* [Maths et tiques — Variables aléatoires](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Variance et écart-type](variance-and-standard-deviation.md)
- [Loi binomiale](binomial-distribution.md)
- [Loi normale](normal-distribution.md)
- [Inégalité de Tchebychev](chebyshev-inequality.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
