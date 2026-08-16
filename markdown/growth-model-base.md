# Modèle de croissance

## Objectif d'apprentissage

Distinguer un modèle de croissance linéaire (ajout d'une quantité constante) d'un modèle de croissance exponentielle (multiplication par un facteur constant), calculer la valeur d'une grandeur au bout de $n$ étapes et interpréter le résultat dans une situation concrète.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Fonction du premier degré](linear-function.md)
- [Relation $y = ax$](relation-y-equals-ax.md)
- [Propriétés des puissances](power-properties.md)

---

## En bref

Un **modèle de croissance** décrit l'évolution d'une grandeur au fil des étapes (années, jours, cycles de production). Deux modèles de base reviennent sans cesse :

- **croissance linéaire** : on ajoute une quantité constante à chaque étape ;
- **croissance exponentielle** : on multiplie par un facteur constant à chaque étape.

L'intuition : dans le modèle linéaire, le graphe est une droite ; dans le modèle exponentiel, la croissance « décolle » de plus en plus vite (ou, si le facteur est inférieur à 1, décroît de plus en plus lentement).

---

## Définition

### Définition précise

Soit une grandeur $u_n$ mesurée à l'étape $n$ (avec $n = 0, 1, 2, \dots$).

**Modèle linéaire :** il existe une constante $b$ telle que

$$ u_{n+1} = u_n + b. $$

Le terme général est $u_n = u_0 + n \cdot b$.

**Modèle exponentiel :** il existe une constante $a > 0$ telle que

$$ u_{n+1} = a \cdot u_n. $$

Le terme général est $u_n = u_0 \cdot a^n$.

**Hypothèses :** $b$ et $a$ sont constants d'une étape à l'autre ; dans le modèle exponentiel, $a > 0$ (un capital, une population ou une masse ne deviennent pas négatifs).
**Conclusion :** selon le modèle choisi, on calcule la grandeur à n'importe quelle étape directement, sans énumérer toutes les étapes intermédiaires.

**Lien avec les pourcentages :** une évolution de $p\,\%$ par étape se traduit par $a = 1 + \dfrac{p}{100}$. Exemple : une hausse de $2\,\%$ par an donne $a = 1{,}02$ ; une baisse de $5\,\%$ par an donne $a = 0{,}95$.

---

## Pourquoi cette notion est-elle utile ?

- Elle force à distinguer deux régimes très différents : un salaire qui augmente d'un montant fixe chaque année (linéaire) et un capital placé à intérêts composés (exponentiel).
- Les intérêts bancaires, la croissance d'une population, la désintégration radioactive ou la dépréciation d'un véhicule suivent tous un modèle exponentiel.
- Elle prépare les suites étudiées en 5e : une suite arithmétique est un modèle linéaire, une suite géométrique est un modèle exponentiel.
- Dans la progression FWB, elle relie les fonctions du premier degré déjà connues (dont le graphe est une droite) aux modèles de croissance des chapitres suivants.

---

## Méthode

1. **Lire la phrase du problème** : la grandeur augmente-t-elle d'un montant fixe par étape (linéaire) ou d'un pourcentage ou d'un facteur fixe (exponentiel) ?
2. **Identifier les constantes** : valeur initiale $u_0$, ajout $b$ par étape ou facteur $a$ par étape.
3. **Convertir un pourcentage en facteur** : $a = 1 + \dfrac{p}{100}$ pour une hausse, $a = 1 - \dfrac{p}{100}$ pour une baisse.
4. **Appliquer le terme général** : $u_n = u_0 + n \cdot b$ ou $u_n = u_0 \cdot a^n$.
5. **Contrôler** : comparer l'ordre de grandeur au cas linéaire — pour $a > 1$, le modèle exponentiel dépasse toujours le modèle linéaire à long terme.

---

## Exemple 1 — Croissance linéaire ou exponentielle d'un capital

**Énoncé :** On place $1\,000$ €. Premier cas : intérêts simples de $2\,\%$ par an, soit $20$ € versés chaque année. Deuxième cas : intérêts composés de $2\,\%$ par an. Comparer les deux montants après 5 ans.

**Résolution :**
- Cas linéaire : $b = 20$ € par an, donc $u_5 = 1\,000 + 5 \times 20 = 1\,100$ €.
- Cas exponentiel : $a = 1{,}02$, donc $u_5 = 1\,000 \times 1{,}02^5$.
- Calcul de $1{,}02^5$ : $1{,}02^2 = 1{,}0404$, $1{,}02^3 = 1{,}061208$, puis $1{,}0404 \times 1{,}061208 = 1{,}10408\dots$
- $u_5 = 1\,000 \times 1{,}10408 = 1\,104{,}08$ €.

**Vérification :** les intérêts composés rapportent plus que les intérêts simples ($1\,104{,}08 > 1\,100$), ce qui est logique : les deux modèles coïncident la première année, puis les intérêts composés produisent eux-mêmes des intérêts. Énumération : $1\,000 \to 1\,020 \to 1\,040{,}40 \to 1\,061{,}21 \to 1\,082{,}43 \to 1\,104{,}08$.

---

## Exemple 2 — Croissance d'une population de bactéries

**Énoncé :** Une culture bactérienne compte $100$ bactéries au départ et double toutes les 3 heures. Combien en contient-elle après 12 heures ?

**Résolution :**
- Modélisation : chaque période de 3 h multiplie l'effectif par $a = 2$. En 12 h, il y a $12 \div 3 = 4$ périodes.
- Calcul : $u_4 = 100 \times 2^4 = 100 \times 16 = 1\,600$ bactéries.
- Énumération de contrôle : $100 \to 200 \to 400 \to 800 \to 1\,600$.

**Vérification :** $1\,600$ est un ordre de grandeur plausible (croissance rapide mais pas irréaliste sur 12 h). Piège : le doublement se produit toutes les 3 h, pas toutes les heures — on ne multiplie donc pas par $2^{12}$.

---

## Erreurs fréquentes

- **Confondre taux et facteur** : une hausse de $2\,\%$ se traduit par $a = 1{,}02$, pas par $a = 0{,}02$ (ni par $a = 2$).
- **Appliquer un modèle linéaire à une croissance en pourcentage** : les intérêts composés ne s'obtiennent pas en additionnant $5 \times 20$ € ; il faut multiplier le capital par $1{,}02$ chaque année.
- **Compter les périodes de travers** : en 12 h avec un doublement toutes les 3 h, il y a 4 périodes, pas 12.
- **Oublier la valeur initiale** : on calcule le facteur $2^4 = 16$ et on oublie de multiplier par $u_0 = 100$.
- **Croire que l'exponentiel reste proche du linéaire** : pour $a > 1$, l'écart devient énorme à long terme (c'est le principe de l'effet « boule de neige » d'une dette).

---

## À retenir

- Modèle linéaire : $u_{n+1} = u_n + b$, terme général $u_n = u_0 + n \cdot b$.
- Modèle exponentiel : $u_{n+1} = a \cdot u_n$, terme général $u_n = u_0 \cdot a^n$.
- Pourcentage : hausse de $p\,\%$ ⟶ $a = 1 + \dfrac{p}{100}$ ; baisse de $p\,\%$ ⟶ $a = 1 - \dfrac{p}{100}$.
- Vérifier systématiquement si l'ajout est constant (linéaire) ou si le facteur est constant (exponentiel).
- Prochaine étape : les suites arithmétique et géométrique formalisent ces deux modèles.

---

## Référentiel officiel

* **UAA :** `5BUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Fonctions
* **Type :** Modèle

> FWB : Programme de mathématiques (5e), orientations Math de base (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Croissance exponentielle (rechercher « croissance exponentielle »)](https://fr.khanacademy.org)
* [Wikipédia — Croissance exponentielle](https://fr.wikipedia.org/wiki/Croissance_exponentielle)
* [Wikipédia — Intérêts composés](https://fr.wikipedia.org/wiki/Intérêts_composés)
* [Maths-et-tiques — Suites et croissance (rechercher « croissance »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Suite géométrique](geometric-sequence.md)
- [Suite arithmétique](arithmetic-sequence.md)
- [Propriétés des puissances et des exponentielles](exponential-properties.md)
- [Fonctions réciproques logarithme et exponentielle](log-exp-inverse.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
