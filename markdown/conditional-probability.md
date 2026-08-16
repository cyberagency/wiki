# Probabilité conditionnelle

## Objectif d'apprentissage

Calculer une probabilité conditionnelle $P(A \mid B)$ par la formule, par un tableau croisé ou par un arbre pondéré, et interpréter correctement « la probabilité de $A$ sachant $B$ » dans des situations contextualisées.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- les probabilités de base : univers, événement, probabilité d'une issue équiprobable ;
- les fractions et la notion « parmi » (effectifs et proportions).

Aucune autre leçon du wiki ne précède directement cette notion : elle constitue le socle des probabilités conditionnelles de 6e.

---

## En bref

On connaît parfois la probabilité d'un événement $A$, mais une information supplémentaire change la donne : « sachant que $B$ est réalisé ». La probabilité conditionnelle $P(A \mid B)$ mesure la probabilité de $A$ dans le **sous-univers** $B$ : on ne regarde plus que les cas où $B$ est réalisé.

$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$

---

## Définition

### Définition précise

Soient $A$ et $B$ deux événements d'un même univers, avec $P(B) > 0$.

**Probabilité conditionnelle de $A$ sachant $B$ :**
$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$

**Hypothèses :** $P(B) > 0$ (on ne conditionne jamais par un événement impossible) ; $A \cap B$ est l'intersection des deux événements.
**Conclusion :** $P(A \mid B)$ est une probabilité : elle appartient à $[0; 1]$ et la somme sur tous les résultats de $B$ vaut $1$.
**Preuve (idée) :** si l'univers est réduit à $B$, seules les issues de $A \cap B$ restent favorables à $A$ ; on divise donc les effectifs de $A \cap B$ par ceux de $B$. Dans le cas équiprobable : $P(A \mid B) = \dfrac{|A \cap B|}{|B|}$.

---

## Pourquoi cette notion est-elle utile ?

- **Interpréter une information partielle** : en médecine, en assurance, en contrôle qualité, on raisonne presque toujours « sachant que » (sachant qu'un test est positif, sachant qu'un client est absent).
- **Distinguer $P(A \mid B)$ et $P(B \mid A)$** : ce sont deux nombres en général différents ; leur confusion est à la source de nombreux raisonnements faux.
- **Fondement des autres notions de probabilité de 6e** : la formule des probabilités totales et la formule de Bayes ne sont que des déclinaisons de cette définition.
- **Calculer l'intersection quand une branche est connue** : $P(A \cap B) = P(B)\, P(A \mid B)$ est la règle des probabilités composées, utilisée dans tous les arbres pondérés.

---

## Méthode

**1. Identifier les événements** $A$ et $B$, et l'ordre du conditionnement : on lit « $A$ sachant $B$ » = dénominateur $P(B)$.

**2. Choisir l'outil adapté :**
- tableau croisé des effectifs : $P(A \mid B) = \dfrac{\text{effectif de } A \cap B}{\text{effectif total de } B}$ ;
- arbre pondéré : $P(A \mid B) = \dfrac{P(B \cap A)}{P(B)}$, en lisant les probabilités sur les branches ;
- formule directe si $P(A \cap B)$ et $P(B)$ sont connues.

**3. Calculer** et simplifier la fraction.

**4. Vérifier** : $0 \le P(A \mid B) \le 1$ ; si l'événement $B$ est certain ($P(B) = 1$), on doit retrouver $P(A)$.

---

## Exemple 1 — Application directe

**Énoncé :** On lance deux dés équilibrés. Soit $B$ l'événement « la somme des faces est au moins 8 » et $A$ l'événement « les deux faces sont paires ». Calculer $P(A \mid B)$.

**Résolution :**
1. Univers : $6 \times 6 = 36$ issues équiprobables.
2. Effectif de $B$ : couples dont la somme vaut 8, 9, 10, 11 ou 12 :
   $(2,6),(3,5),(3,6),(4,4),(4,5),(4,6),(5,3),(5,4),(5,5),(5,6),(6,2),(6,3),(6,4),(6,5),(6,6)$ → $|B| = 15$.
3. Intersection $A \cap B$ : couples à faces paires et somme $\ge 8$ : $(4,4),(4,6),(6,4),(6,6)$ → $|A \cap B| = 4$.
4. Calcul :
   $$P(A \mid B) = \frac{|A \cap B|}{|B|} = \frac{4}{15} \approx 0{,}267$$

**Vérification :** $0 < \frac{4}{15} < 1$ ✓. Sans l'information « somme $\ge 8$ », on aurait eu $P(A) = \frac{9}{36} = \frac{1}{4} = 0{,}25$ : l'information a légèrement augmenté la probabilité, ce qui est plausible car les grandes sommes favorisent les faces paires.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Sur 200 élèves d'une école, 60 sont fumeurs. Parmi les fumeurs, 45 toussent chaque matin ; parmi les non-fumeurs, 20 toussent. On choisit un élève au hasard. (a) Calculer la probabilité qu'il tousse sachant qu'il fume. (b) Calculer la probabilité qu'il fume sachant qu'il tousse. Comparer.

**Résolution :**
- Modélisation : $F$ = « fumeur », $T$ = « tousse ». On a $|F| = 60$, $|F \cap T| = 45$, $|\bar{F} \cap T| = 20$.
- (a) On restreint l'univers aux fumeurs :
  $$P(T \mid F) = \frac{|F \cap T|}{|F|} = \frac{45}{60} = 0{,}75$$
- (b) On restreint l'univers aux tousseurs ($|T| = 45 + 20 = 65$) :
  $$P(F \mid T) = \frac{|F \cap T|}{|T|} = \frac{45}{65} \approx 0{,}692$$
- Vérification : $0{,}75 \ne 0{,}692$ : les deux probabilités diffèrent, car les dénominateurs ne sont pas les mêmes. Le tabac est fortement associé à la toux ($75\ \%$ des fumeurs toussent), mais parmi les tousseurs, les fumeurs ne sont que $69{,}2\ \%$ car les non-fumeurs sont plus nombreux au départ.

---

## Erreurs fréquentes

- **Confondre $P(A \mid B)$ et $P(B \mid A)$** — les dénominateurs sont différents ; comparer $|F|$ et $|T|$ dans l'exemple ci-dessus montre l'écart.
- **Diviser par $P(A \cap B)$** au lieu de $P(B)$ — le dénominateur est toujours la probabilité de l'événement **conditionnant** (celui placé après « sachant »).
- **Conditionner par un événement impossible** : $P(B) = 0$ rend la formule sans objet.
- **Oublier que le conditionnement change l'univers** : on doit redistribuer les probabilités sur $B$, pas garder celles de l'univers entier.
- **Croire que « sachant $B$ » implique l'indépendance** : $P(A \mid B)$ n'est égal à $P(A)$ que si $A$ et $B$ sont indépendants.

---

## À retenir

- $P(A \mid B) = \dfrac{P(A \cap B)}{P(B)}$, avec $P(B) > 0$.
- Version équiprobable : $P(A \mid B) = \dfrac{|A \cap B|}{|B|}$ (tableau ou dénombrement).
- Règle des probabilités composées : $P(A \cap B) = P(B) \cdot P(A \mid B)$.
- On ne conditionne jamais par un événement impossible.
- $P(A \mid B)$ et $P(B \mid A)$ sont en général différents : identifier le conditionnant avant de calculer.

---

## Référentiel officiel

* **UAA :** `6GUAA1`, `6BUAA1`, `6SUAA1` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Probabilités
* **Type :** Concept

FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Base + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Probabilité conditionnelle](https://fr.wikipedia.org/wiki/Probabilit%C3%A9_conditionnelle)
* [Khan Academy — Mathématiques : probabilités](https://fr.khanacademy.org/math) (rechercher « probabilités conditionnelles »)
* [Maths et tiques — Probabilités conditionnelles](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Formule des probabilités totales](law-of-total-probability.md)
- [Formule de Bayes / Théorème de Bayes](bayes-theorem.md)
- [Espérance mathématique](expected-value.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
