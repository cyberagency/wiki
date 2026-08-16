# Formule de Bayes / Théorème de Bayes

## Objectif d'apprentissage

Énoncer et appliquer la formule de Bayes pour « inverser » une probabilité conditionnelle : calculer $P(A \mid B)$ à partir de $P(B \mid A)$, de la probabilité a priori $P(A)$ et de la probabilité totale $P(B)$, en utilisant un arbre pondéré et en interprétant le résultat dans un contexte concret.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Probabilité conditionnelle](conditional-probability.md)
- [Formule des probabilités totales](law-of-total-probability.md)

---

## En bref

La formule de Bayes répond à la question « sachant ce qui est arrivé, quelle est la probabilité que la cause soit telle ou telle ? ». Elle renverse le conditionnement : on connaît $P(B \mid A)$ et on cherche $P(A \mid B)$.

---

## Définition

### Définition précise

Soient $A$ et $B$ deux événements avec $P(B) > 0$.

**Formule de Bayes :**
$$P(A \mid B) = \frac{P(B \mid A)\, P(A)}{P(B)}$$

**Hypothèses :** $P(B) > 0$ ; si $A_1, \dots, A_n$ forment une partition de l'univers (les « causes » possibles), on utilise la formule des probabilités totales :
$$P(B) = \sum_{i=1}^{n} P(B \mid A_i)\, P(A_i)$$
et la forme généralisée :
$$P(A_j \mid B) = \frac{P(B \mid A_j)\, P(A_j)}{\displaystyle\sum_{i=1}^{n} P(B \mid A_i)\, P(A_i)}$$

**Preuve (idée) :** elle découle directement de la définition de la probabilité conditionnelle appliquée deux fois : $P(A \cap B) = P(B \mid A) P(A) = P(A \mid B) P(B)$, d'où l'on isole $P(A \mid B)$.

---

## Pourquoi cette notion est-elle utile ?

- **Interpréter les tests** (médical, dépistage, contrôle qualité) : un test « fiable » peut donner un résultat très différent de ce qu'on croit quand l'événement est rare — Bayes quantifie ce phénomène.
- **Diagnostiquer une cause** : dans une chaîne de production, un défaut observé provient de quelle machine ? Bayes attribue la responsabilité proportionnellement aux « causes ».
- **Moteur du filtrage et de l'IA** : les algorithmes de filtrage de spam, de recommandation et les classificateurs naïfs bayésiens reposent sur cette formule.
- **Corriger les intuitions** : c'est un outil de pensée critique contre les biais de raisonnement (confusion entre $P(A \mid B)$ et $P(B \mid A)$).

---

## Méthode

**1. Identifier les « causes »** $A_i$ (les événements dont on connaît la probabilité a priori) et l'événement « observé » $B$.

**2. Construire l'arbre pondéré** : premier niveau = les $A_i$ avec $P(A_i)$ ; second niveau = $P(B \mid A_i)$ et $P(\bar{B} \mid A_i)$.

**3. Calculer $P(B)$** par la formule des probabilités totales (somme des produits de chaque branche menant à $B$).

**4. Appliquer Bayes** : numérateur = la branche qui mène à $B$ via la cause cherchée ; dénominateur = $P(B)$ total.

**5. Vérifier** : $P(A_j \mid B)$ doit être plus grand que $P(A_j)$ si le test augmente la croyance en $A_j$, plus petit sinon ; la somme des $P(A_i \mid B)$ sur toutes les causes doit valoir 1.

---

## Exemple 1 — Application directe

**Énoncé :** Un test de dépistage d'une maladie rare : la maladie touche 1 % de la population ($P(M) = 0{,}01$). Le test est positif chez 95 % des malades ($P(T^+ \mid M) = 0{,}95$) et chez 5 % des personnes saines ($P(T^+ \mid \bar{M}) = 0{,}05$). Un patient est testé positif : quelle est la probabilité qu'il soit réellement malade ?

**Résolution :**
1. Causes : $M$ et $\bar{M}$ ; événement observé : $T^+$.
2. Probabilité totale de $T^+$ :
   $$P(T^+) = P(T^+ \mid M)P(M) + P(T^+ \mid \bar{M})P(\bar{M}) = 0{,}95 \times 0{,}01 + 0{,}05 \times 0{,}99 = 0{,}0095 + 0{,}0495 = 0{,}059$$
3. Formule de Bayes :
   $$P(M \mid T^+) = \frac{P(T^+ \mid M)\,P(M)}{P(T^+)} = \frac{0{,}0095}{0{,}059} \approx 0{,}161$$
4. Interprétation : environ **16 %** — pas 95 % !

**Vérification :** la somme des causes conditionnées doit valoir 1 : $P(\bar{M} \mid T^+) = \dfrac{0{,}0495}{0{,}059} \approx 0{,}839$ et $0{,}161 + 0{,}839 = 1$ ✓. Le résultat est contre-intuitif mais correct : la maladie étant rare, la plupart des positifs sont des faux positifs.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une usine fabrique des pièces avec deux machines. La machine $M_1$ produit 60 % des pièces et 2 % de pièces défectueuses ; la machine $M_2$ produit 40 % des pièces et 5 % de défectueuses. Une pièce prélevée au hasard est défectueuse. Quelle est la probabilité qu'elle provienne de $M_1$ ?

**Résolution :**
- Modélisation : causes = $M_1$ et $M_2$ (probabilités a priori $0{,}6$ et $0{,}4$) ; événement observé = $D$ (défectueuse).
- Probabilité totale d'une pièce défectueuse :
  $$P(D) = P(D \mid M_1)P(M_1) + P(D \mid M_2)P(M_2) = 0{,}02 \times 0{,}6 + 0{,}05 \times 0{,}4 = 0{,}012 + 0{,}02 = 0{,}032$$
- Formule de Bayes :
  $$P(M_1 \mid D) = \frac{P(D \mid M_1)\,P(M_1)}{P(D)} = \frac{0{,}012}{0{,}032} = 0{,}375$$
- Vérification : $P(M_2 \mid D) = \dfrac{0{,}02}{0{,}032} = 0{,}625$, et $0{,}375 + 0{,}625 = 1$ ✓. Bien que $M_2$ soit moins utilisée, elle est plus souvent fautive : sur 100 pièces défectueuses, 62,5 proviennent de $M_2$.

**Conclusion :** la probabilité que la pièce défectueuse provienne de $M_1$ est de 37,5 %.

---

## Erreurs fréquentes

- **Confondre $P(A \mid B)$ et $P(B \mid A)$** : c'est l'erreur classique (95 % de chance d'être malade si on confond sensibilité et valeur prédictive positive). Bayes sert précisément à distinguer les deux.
- **Oublier le dénominateur total** : écrire $P(A \mid B) = P(B \mid A) P(A)$ sans diviser par $P(B)$ — la somme des probabilités conditionnées ne vaudrait alors pas 1.
- **Utiliser la probabilité d'une seule branche comme $P(B)$** : le dénominateur doit additionner **toutes** les branches menant à $B$ (toutes les causes), pas seulement celle qui nous intéresse.
- **Mal identifier la probabilité a priori** : confondre $P(M)$ (prévalence, 1 %) avec $P(T^+ \mid M)$ (sensibilité, 95 %).
- **Résultats négatifs ou > 1** : une probabilité hors de $[0;1]$ signale une erreur de calcul ou de dénominateur.

---

## À retenir

- $P(A \mid B) = \dfrac{P(B \mid A)\,P(A)}{P(B)}$.
- Le dénominateur $P(B)$ se calcule par la formule des probabilités totales (toutes les causes).
- Distinguer sensibilité $P(T^+ \mid M)$ et valeur prédictive $P(M \mid T^+)$.
- La somme des $P(A_i \mid B)$ sur toutes les causes vaut 1.
- Cas « rare » : un test positif ne signifie pas automatiquement que l'événement est probable.

---

## Référentiel officiel

* **UAA :** `6GUAA1`, `6BUAA1`, `6SUAA1` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Probabilités
* **Type :** Théorème

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Théorème de Bayes](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_de_Bayes)
* [Khan Academy — Probabilités conditionnelles et théorème de Bayes](https://fr.khanacademy.org/math/probabilites) (rechercher « Bayes »)
* [Maths et tiques — Probabilités conditionnelles](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Probabilité conditionnelle](conditional-probability.md)
- [Formule des probabilités totales](law-of-total-probability.md)
- [Espérance mathématique](expected-value.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
