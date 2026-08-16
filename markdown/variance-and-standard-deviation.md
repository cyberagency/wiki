# Variance et écart-type

## Objectif d'apprentissage

Calculer la variance et l'écart-type d'une variable aléatoire ou d'une série statistique, les interpréter comme mesure de dispersion et les utiliser pour comparer des séries ou des distributions.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Espérance mathématique](expected-value.md) (moyenne d'une variable aléatoire) ;
- les statistiques descriptives : moyenne d'une série — voir [Statistique à deux variables](bivariate-statistics-base.md) ;
- le calcul avec les carrés et la racine carrée — voir [Propriétés de la racine carrée](square-root-properties.md).

---

## En bref

La moyenne seule ne dit pas tout : deux séries peuvent avoir la même moyenne mais être très différentes dans leur étalement. La variance mesure l'écart moyen quadratique des valeurs autour de l'espérance ; l'écart-type est sa racine carrée, exprimé dans la même unité que les données.

$$\sigma^2 = E\left((X - \mu)^2\right) \quad \text{et} \quad \sigma = \sqrt{\sigma^2}$$

---

## Définition

### Définition précise

Soit $X$ une variable aléatoire d'espérance $\mu = E(X)$.

**Variance de $X$ :**
$$\sigma^2 = E\left((X - \mu)^2\right) = \sum_{i} (x_i - \mu)^2\, p_i$$

**Formule de calcul (König-Huygens) :**
$$\sigma^2 = E(X^2) - \mu^2$$

**Écart-type :**
$$\sigma = \sqrt{\sigma^2}$$

**Hypothèses :** $X$ prend un nombre fini de valeurs ; $E(X^2) = \sum_i x_i^2\, p_i$ est finie.
**Conclusion :** $\sigma^2 \ge 0$ (somme de carrés) ; $\sigma$ est dans la même unité que $X$, ce qui rend l'écart-type plus lisible que la variance (en unité au carré).
**Preuve (idée) :** $E[(X - \mu)^2] = E(X^2 - 2\mu X + \mu^2) = E(X^2) - 2\mu E(X) + \mu^2 = E(X^2) - \mu^2$ par linéarité de l'espérance.

---

## Pourquoi cette notion est-elle utile ?

- **Comparer des séries de même moyenne** : deux groupes de notes peuvent avoir la même moyenne ; la variance révèle le groupe homogène et le groupe hétérogène.
- **Quantifier le risque** : en finance, l'écart-type d'un rendement mesure la volatilité ; en production, il mesure la régularité d'une machine.
- **Situer une observation** : l'écart-type sert d'unité naturelle — une valeur à plus de 2 ou 3 écarts-types de la moyenne est remarquable (voir [Inégalité de Tchebychev](chebyshev-inequality.md)).
- **Paramètre des lois** : la loi normale est entièrement décrite par sa moyenne $\mu$ et son écart-type $\sigma$.

---

## Méthode

**1. Calculer l'espérance $\mu$** : $\mu = \sum_i x_i p_i$ (ou moyenne de la série).

**2. Calculer $E(X^2)$** : somme des carrés des valeurs pondérés par les probabilités.

**3. Appliquer la formule de König-Huygens** : $\sigma^2 = E(X^2) - \mu^2$.

**4. Prendre la racine carrée** : $\sigma = \sqrt{\sigma^2}$.

**5. Vérifier** : $\sigma^2 \ge 0$ ; un écart-type nul signifie que toutes les valeurs sont identiques ; plus les valeurs sont dispersées, plus $\sigma$ est grand.

---

## Exemple 1 — Application directe

**Énoncé :** Soit $X$ la variable « somme obtenue sur un dé ». Calculer la variance et l'écart-type de $X$.

**Résolution :**
1. Espérance : $\mu = \frac{1}{6}(1+2+3+4+5+6) = \frac{21}{6} = 3{,}5$.
2. $E(X^2) = \frac{1}{6}(1^2+2^2+3^2+4^2+5^2+6^2) = \frac{1}{6}(91) = \frac{91}{6} \approx 15{,}1667$.
3. Variance :
   $$\sigma^2 = E(X^2) - \mu^2 = \frac{91}{6} - \left(\frac{7}{2}\right)^2 = \frac{91}{6} - \frac{49}{4} = \frac{182}{12} - \frac{147}{12} = \frac{35}{12} \approx 2{,}917$$
4. Écart-type : $\sigma = \sqrt{\frac{35}{12}} \approx \sqrt{2{,}917} \approx 1{,}708$.

**Vérification :** $\sigma^2 \approx 2{,}917 > 0$ ✓. Interprétation : en moyenne, le résultat du dé s'écarte d'environ 1,7 de la valeur centrale 3,5.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Deux classes ont obtenu les notes suivantes à la même interrogation. Classe A : 10, 11, 9, 10, 10. Classe B : 5, 20, 6, 14, 5. Comparer leur moyenne et leur dispersion.

**Résolution :**
- Moyennes : classe A : $\mu_A = \frac{10+11+9+10+10}{5} = \frac{50}{5} = 10$ ; classe B : $\mu_B = \frac{5+20+6+14+5}{5} = \frac{50}{5} = 10$. Moyennes égales.
- Classe A : $E(X^2) = \frac{10^2+11^2+9^2+10^2+10^2}{5} = \frac{100+121+81+100+100}{5} = \frac{502}{5} = 100{,}4$ ;
  $\sigma_A^2 = 100{,}4 - 10^2 = 0{,}4$, $\sigma_A = \sqrt{0{,}4} \approx 0{,}63$.
- Classe B : $E(X^2) = \frac{5^2+20^2+6^2+14^2+5^2}{5} = \frac{25+400+36+196+25}{5} = \frac{682}{5} = 136{,}4$ ;
  $\sigma_B^2 = 136{,}4 - 100 = 36{,}4$, $\sigma_B = \sqrt{36{,}4} \approx 6{,}03$.
- Vérification : $\sigma_B \gg \sigma_A$ : la classe A est très homogène (notes autour de 10), la classe B très dispersée (notes de 5 à 20) malgré la même moyenne ✓. L'écart-type distingue des séries que la moyenne ne sépare pas.

**Conclusion :** moyenne identique (10) mais écarts-types très différents : 0,63 pour la classe A contre 6,03 pour la classe B.

---

## Erreurs fréquentes

- **Oublier de soustraire $\mu^2$** dans la formule de König-Huygens : $E(X^2)$ n'est pas la variance.
- **Confondre variance et écart-type** : la variance est en « unité au carré », l'écart-type en unité de la donnée.
- **Diviser par $n$ au lieu de $n-1$** selon le contexte : pour une série décrivant une population entière on utilise $n$ ; pour un échantillon, certains logiciels utilisent $n-1$. Rester cohérent dans un même exercice.
- **Interpréter la variance comme une distance moyenne** : l'écart-type (racine carrée) est la distance moyenne de référence, pas la variance.
- **Conclure que moyenne égale implique même distribution** : deux séries de même moyenne peuvent avoir des dispersions très différentes.

---

## À retenir

- $\sigma^2 = E\big((X - \mu)^2\big) = E(X^2) - \mu^2$.
- Écart-type : $\sigma = \sqrt{\sigma^2}$, dans la même unité que les données.
- La variance mesure la dispersion autour de la moyenne : $\sigma^2 = 0$ si toutes les valeurs sont identiques.
- Comparer des séries de même moyenne passe par l'écart-type.
- Pour la loi binomiale $B(n,p)$ : $\sigma^2 = np(1-p)$.

---

## Référentiel officiel

* **UAA :** `6GUAA2`, `6BUAA2`, `6SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Statistique
* **Type :** Mesure

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Variance](https://fr.wikipedia.org/wiki/Variance_(statistiques_et_probabilit%C3%A9s))
* [Wikipédia — Écart type](https://fr.wikipedia.org/wiki/%C3%89cart_type)
* [Khan Academy — Statistiques et probabilités](https://fr.khanacademy.org/math) (rechercher « variance et écart type »)
* [Maths et tiques — Statistiques](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Espérance mathématique](expected-value.md)
- [Loi normale](normal-distribution.md)
- [Inégalité de Tchebychev](chebyshev-inequality.md)
- [Loi binomiale](binomial-distribution.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
