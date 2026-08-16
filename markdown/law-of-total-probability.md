# Formule des probabilités totales

## Objectif d'apprentissage

Décomposer un événement selon une partition de l'univers et calculer sa probabilité en sommant les probabilités des branches correspondantes d'un arbre pondéré, afin de traiter les situations où l'on connaît des probabilités conditionnelles plutôt que la probabilité directe de l'événement.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Probabilité conditionnelle](conditional-probability.md) ;
- la règle des probabilités composées $P(A \cap B) = P(A)\, P(B \mid A)$ ;
- la notion de partition d'un univers.

---

## En bref

Quand un événement $B$ peut se produire de plusieurs façons (par plusieurs « causes » $A_1, A_2, \dots, A_n$ qui recouvrent tout l'univers), sa probabilité totale est la somme des probabilités de chaque chemin qui mène à $B$ dans l'arbre pondéré.

$$P(B) = P(A_1)\, P(B \mid A_1) + P(A_2)\, P(B \mid A_2) + \dots + P(A_n)\, P(B \mid A_n)$$

---

## Définition

### Définition précise

Soit $A_1, A_2, \dots, A_n$ une **partition** de l'univers $\Omega$ : les $A_i$ sont deux à deux disjoints et leur réunion est $\Omega$. Soit $B$ un événement quelconque.

**Formule des probabilités totales :**
$$P(B) = \sum_{i=1}^{n} P(A_i)\, P(B \mid A_i)$$

**Hypothèses :** la famille $(A_i)$ doit être une partition (chaque issue appartient à un seul $A_i$) et chaque $P(A_i) > 0$ pour que les probabilités conditionnelles soient définies.
**Conclusion :** on obtient la probabilité (globale) de $B$ en pondérant les probabilités conditionnelles $P(B \mid A_i)$ par les probabilités $P(A_i)$ des causes.
**Preuve (idée) :** comme les $A_i$ sont disjoints, les événements $A_i \cap B$ le sont aussi, et $B = \bigcup_i (A_i \cap B)$. Donc $P(B) = \sum_i P(A_i \cap B) = \sum_i P(A_i)\, P(B \mid A_i)$.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer $P(B)$ sans la connaître directement** : dans les arbres pondérés à deux niveaux, la probabilité d'un événement du second niveau est la somme des produits des branches.
- **Préparer la formule de Bayes** : le dénominateur de la formule de Bayes est exactement $P(B)$ calculé par cette formule.
- **Modéliser des sources multiples** : défauts provenant de plusieurs machines, passagers venant de plusieurs lignes, patients de plusieurs groupes à risque.
- **Vérifier les arbres** : la somme des probabilités de toutes les feuilles de l'arbre doit valoir 1, ce qui est une conséquence directe de la formule.

---

## Méthode

**1. Identifier les « causes »** $A_i$ : les événements du premier niveau de l'arbre qui partitionnent l'univers (par exemple $F$ et $\bar{F}$).

**2. Vérifier la partition** : chaque issue de l'univers doit appartenir à un seul $A_i$.

**3. Construire l'arbre pondéré** : premier niveau = $P(A_i)$ ; second niveau = $P(B \mid A_i)$ (et $P(\bar{B} \mid A_i)$).

**4. Sommer les chemins menant à $B$** : multiplier les probabilités le long de chaque branche, puis additionner.

**5. Vérifier** : la somme de toutes les feuilles vaut $1$ ; chaque terme est dans $[0; 1]$ ; $0 \le P(B) \le 1$.

---

## Exemple 1 — Application directe

**Énoncé :** Un bus arrive en retard selon son origine. Parmi les voyageurs, 60 % viennent de la ligne A (retard 10 % des jours), 30 % de la ligne B (retard 20 %) et 10 % de la ligne C (retard 5 %). Quelle est la probabilité qu'un voyageur pris au hasard subisse un retard ?

**Résolution :**
1. Partition : $A$, $B$, $C$ (lignes) ; événement $R$ = « retard ».
2. Formule des probabilités totales :
   $$P(R) = P(A)\, P(R \mid A) + P(B)\, P(R \mid B) + P(C)\, P(R \mid C)$$
   $$P(R) = 0{,}60 \times 0{,}10 + 0{,}30 \times 0{,}20 + 0{,}10 \times 0{,}05 = 0{,}06 + 0{,}06 + 0{,}005 = 0{,}125$$

**Vérification :** $P(R) = 12{,}5\ \%$, comprise entre le plus petit et le plus grand des taux de retard pondérés ($5\ \%$ et $20\ \%$) ✓. Sur 1000 trajets, on s'attend à $125$ retards.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une usine fabrique des pièces sur deux machines. La machine $M_1$ produit 70 % des pièces et 4 % de pièces défectueuses ; la machine $M_2$ en produit 30 % avec 2 % de défectueuses. On prélève une pièce au hasard. Quelle est la probabilité qu'elle soit défectueuse ?

**Résolution :**
- Modélisation : partition $\{M_1, M_2\}$ ; événement $D$ = « pièce défectueuse ».
- Calculs :
  $$P(D) = P(M_1)\, P(D \mid M_1) + P(M_2)\, P(D \mid M_2) = 0{,}70 \times 0{,}04 + 0{,}30 \times 0{,}02 = 0{,}028 + 0{,}006 = 0{,}034$$
- Vérification : arbre à deux niveaux : $P(M_1 \cap D) = 0{,}028$, $P(M_1 \cap \bar{D}) = 0{,}672$, $P(M_2 \cap D) = 0{,}006$, $P(M_2 \cap \bar{D}) = 0{,}294$. Somme des feuilles : $0{,}028 + 0{,}672 + 0{,}006 + 0{,}294 = 1{,}000$ ✓. Donc $3{,}4\ \%$ des pièces sont défectueuses.

**Conclusion :** la probabilité qu'une pièce prélevée au hasard soit défectueuse est de $3{,}4\ \%$.

---

## Erreurs fréquentes

- **Sommer les probabilités conditionnelles sans les pondérer** : $P(D \mid M_1) + P(D \mid M_2) = 0{,}06$ est faux ; il faut multiplier chaque branche par $P(M_i)$.
- **Oublier une branche de la partition** : si la partition compte trois causes, il faut trois produits.
- **Utiliser une famille qui n'est pas une partition** : des causes qui se chevauchent conduisent à compter deux fois les issues.
- **Confondre les niveaux de l'arbre** : $P(A_i)\, P(B \mid A_i)$ et non $P(A_i)\, P(B)$.
- **Vérifier seulement le résultat, pas la somme des feuilles** : la somme des probabilités de toutes les feuilles doit faire $1$.

---

## À retenir

- $P(B) = \displaystyle\sum_{i=1}^{n} P(A_i)\, P(B \mid A_i)$, pour une partition $(A_i)$ de l'univers.
- Dans un arbre pondéré, la probabilité d'un événement du second niveau est la somme des produits des branches qui y mènent.
- La somme des probabilités de toutes les feuilles de l'arbre vaut 1.
- Cette formule fournit le dénominateur de la formule de Bayes.
- Ne jamais sommer des probabilités conditionnelles non pondérées.

---

## Référentiel officiel

* **UAA :** `6GUAA1`, `6BUAA1`, `6SUAA1` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Probabilités
* **Type :** Formule

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Loi des probabilités totales](https://fr.wikipedia.org/wiki/Loi_des_probabilit%C3%A9s_totales)
* [Khan Academy — Mathématiques : probabilités](https://fr.khanacademy.org/math) (rechercher « probabilités totales »)
* [Maths et tiques — Probabilités conditionnelles](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Probabilité conditionnelle](conditional-probability.md)
- [Formule de Bayes / Théorème de Bayes](bayes-theorem.md)
- [Espérance mathématique](expected-value.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
