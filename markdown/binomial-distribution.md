# Loi binomiale

## Objectif d'apprentissage

Reconnaître une épreuve de Bernoulli répétée indépendamment, modéliser le nombre de succès par la loi binomiale $B(n, p)$, calculer $P(X = k)$ à l'aide des coefficients binomiaux et utiliser l'espérance $np$ dans des situations concrètes.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Probabilité conditionnelle](conditional-probability.md) (événements et indépendance) ;
- [Espérance mathématique](expected-value.md) (moyenne d'une loi) ;
- la notion de coefficient binomial $\binom{n}{k}$ et la symétrie du triangle de Pascal.

---

## En bref

Une expérience a deux issues (succès $S$ de probabilité $p$, échec $E$ de probabilité $1-p$) et on la répète $n$ fois indépendamment. Le nombre $X$ de succès suit la loi binomiale : sa probabilité d'obtenir exactement $k$ succès est

$$P(X = k) = \binom{n}{k} p^{k} (1-p)^{n-k}$$

---

## Définition

### Définition précise

Soit une expérience aléatoire à deux issues $S$ et $E$, avec $P(S) = p$ et $P(E) = 1 - p$, répétée $n$ fois de façon indépendante. Soit $X$ le nombre de succès obtenus.

**Loi binomiale de paramètres $n$ et $p$, notée $B(n, p)$ :**
$$P(X = k) = \binom{n}{k} p^{k} (1-p)^{n-k} \quad \text{pour } k = 0, 1, \dots, n$$

**Hypothèses :** répétitions indépendantes ; probabilité $p$ constante d'une répétition à l'autre ; $n$ répétitions (schéma de Bernoulli).
**Conclusion :** $X$ prend ses valeurs dans $\{0, 1, \dots, n\}$ et la somme des probabilités vaut $\sum_{k=0}^{n} P(X=k) = 1$.
**Preuve (idée) :** chaque suite de $k$ succès et $n-k$ échecs a la probabilité $p^{k}(1-p)^{n-k}$ ; il y a $\binom{n}{k}$ façons de choisir les positions des $k$ succès.

---

## Pourquoi cette notion est-elle utile ?

- **Modéliser les situations binaires répétées** : tirs au but, défauts sur une chaîne de production, réponses à un QCM, tirages avec remise.
- **Compter les façons d'arranger les succès** : le coefficient $\binom{n}{k}$ résume tout le dénombrement.
- **Fondement de la statistique inférentielle** : la loi binomiale est le pont entre probabilité et estimation (proportion, sondages).
- **Préparer la loi normale** : quand $n$ est grand, $B(n, p)$ s'approche par une loi normale (approximation de De Moivre-Laplace).

---

## Méthode

**1. Vérifier le schéma de Bernoulli** : deux issues, $n$ répétitions, indépendance, $p$ constant.

**2. Identifier les paramètres** : $n$ (nombre de répétitions) et $p$ (probabilité du succès), puis formuler la question en termes de $X$ : $P(X = k)$, $P(X \le k)$, $P(X \ge k)$.

**3. Calculer le coefficient binomial** : $\binom{n}{k} = \dfrac{n!}{k!\,(n-k)!}$ ou via le triangle de Pascal.

**4. Appliquer la formule** en remplaçant $n$, $k$, $p$.

**5. Vérifier** : $0 \le P(X = k) \le 1$ ; pour une question en « au moins » ou « au plus », on additionne les probabilités des valeurs concernées (la somme totale sur $k = 0, \dots, n$ vaut $1$).

---

## Exemple 1 — Application directe

**Énoncé :** Une joueuse de basket réussit 70 % de ses lancers francs, indépendamment les uns des autres. Elle tire 5 lancers. Quelle est la probabilité qu'elle en réussisse exactement 3 ?

**Résolution :**
1. Schéma de Bernoulli : $n = 5$, $p = 0{,}7$.
2. Coefficient : $\binom{5}{3} = \dfrac{5!}{3!\,2!} = 10$.
3. Calcul :
   $$P(X = 3) = \binom{5}{3} (0{,}7)^{3} (0{,}3)^{2} = 10 \times 0{,}343 \times 0{,}09 = 10 \times 0{,}03087 = 0{,}3087$$

**Vérification :** $0{,}3087$ est bien dans $[0; 1]$ ✓. À titre de contrôle, l'espérance est $np = 5 \times 0{,}7 = 3{,}5$ : la valeur la plus probable est donc proche de 3 ou 4, cohérent avec $P(X=3) \approx 0{,}31$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un examen comporte 12 questions à choix multiple, chacune avec 6 propositions dont une seule correcte. Un candidat répond entièrement au hasard. Quelle est la probabilité qu'il obtienne exactement 4 bonnes réponses ?

**Résolution :**
- Modélisation : $n = 12$ questions indépendantes, $p = \frac{1}{6}$ (probabilité de tomber juste).
- Calcul du coefficient : $\binom{12}{4} = \dfrac{12!}{4!\,8!} = 495$.
- Calcul :
  $$P(X = 4) = \binom{12}{4} \left(\frac{1}{6}\right)^{4} \left(\frac{5}{6}\right)^{8} = 495 \times \frac{1}{1296} \times \frac{390625}{1679616}$$
  $$P(X = 4) = 495 \times \frac{1}{1296} \times 0{,}232568 \approx 495 \times 0{,}00017944 \approx 0{,}0888$$
- Vérification : $P(X = 4) \approx 8{,}9\ \%$, ce qui est plausible : avec $np = 12 \times \frac{1}{6} = 2$ bonnes réponses attendues en moyenne, les probabilités doivent culminer près de 2 et rester modérées pour $k = 4$ ✓.

**Conclusion :** le candidat au hasard a environ 8,9 % de chances d'obtenir exactement 4 bonnes réponses sur 12.

---

## Erreurs fréquentes

- **Oublier le coefficient binomial** : $p^{k}(1-p)^{n-k}$ seul ne compte qu'un seul arrangement, pas les $\binom{n}{k}$ façons de placer les succès.
- **Inverser $p$ et $1-p$** : identifier correctement le « succès » ; si $p$ est la probabilité de l'échec, la formule doit l'utiliser comme probabilité de succès.
- **Ignorer les hypothèses** : sans indépendance ou avec $p$ variable, la formule ne s'applique pas (ex. tirage sans remise).
- **Ne pas distinguer $P(X = k)$, $P(X \le k)$ et $P(X \ge k)$** : pour « au plus 4 », on somme $P(X=0) + \dots + P(X=4)$.
- **Utiliser $np$ pour autre chose que l'espérance** : $np$ est la moyenne, pas le nombre exact de succès obtenu.

---

## À retenir

- $X \sim B(n, p)$ : $P(X = k) = \binom{n}{k} p^{k} (1-p)^{n-k}$.
- Deux issues, $n$ répétitions indépendantes, $p$ constant : voilà le schéma de Bernoulli.
- Espérance : $E(X) = np$ ; valeur(s) la(s) plus probable(s) près de $np$.
- Somme sur toutes les valeurs : $\sum_{k=0}^{n} P(X = k) = 1$.
- Pour « au plus » ou « au moins », additionner les probabilités correspondantes.

---

## Référentiel officiel

* **UAA :** `6GUAA2`, `6BUAA2`, `6SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Probabilités
* **Type :** Loi de probabilité

FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Base + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Loi binomiale](https://fr.wikipedia.org/wiki/Loi_binomiale)
* [Khan Academy — Mathématiques : probabilités](https://fr.khanacademy.org/math) (rechercher « loi binomiale »)
* [Maths et tiques — Loi binomiale](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Espérance mathématique](expected-value.md)
- [Loi normale](normal-distribution.md)
- [Variance et écart-type](variance-and-standard-deviation.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
