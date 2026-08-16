# Réciproque de Pythagore

## Objectif d'apprentissage

Tester si un triangle, connu uniquement par la longueur de ses trois côtés, est rectangle en vérifiant l'égalité $c^2 = a^2 + b^2$ portant sur le côté le plus long, et justifier la conclusion en nommant l'angle droit trouvé.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Propriétés des triangles](triangle-properties.md)

---

## En bref

Si, dans un triangle, le carré du côté le plus long est égal à la somme des carrés des deux autres côtés, alors ce triangle est rectangle. C'est le « test de l'angle droit » : on décide qu'un angle est droit à partir des seules longueurs, sans instrument de mesure.

---

## Définition

### Définition précise

Soit un triangle dont les côtés mesurent $a$, $b$ et $c$, avec $c$ le plus long des trois.

**Hypothèses :** le triangle est quelconque (on ne sait pas encore s'il est rectangle) et $a^2 + b^2 = c^2$.

**Conclusion :** le triangle est rectangle, l'angle droit est opposé au côté $c$, qui est donc l'hypoténuse.

> **Réciproque du théorème de Pythagore :**
> $$ a^2 + b^2 = c^2 \quad \Longrightarrow \quad \text{le triangle est rectangle, d'hypoténuse } c $$

**Preuve (idée) :** on construit un triangle rectangle dont les cathètes mesurent $a$ et $b$. Par le théorème de Pythagore direct, son hypoténuse mesure $\sqrt{a^2+b^2} = c$. Les deux triangles ont leurs trois côtés deux à deux de même longueur : ils sont isométriques (cas d'égalité des triangles). Le triangle de départ a donc le même angle droit que le triangle construit.

---

## Pourquoi cette notion est-elle utile ?

- **Vérifier un angle droit sans équerre** : maçons et menuisiers contrôlent l'équerrage d'un mur, d'une dalle ou d'un cadre en mesurant trois longueurs seulement.
- **Résoudre le problème inverse du théorème de Pythagore** : le théorème calcule une longueur à partir d'un angle droit ; la réciproque retrouve l'angle droit à partir des longueurs.
- **Caractériser la nature d'un triangle** : elle complète les propriétés des triangles en donnant une condition numérique suffisante pour qu'un triangle soit rectangle.
- **Préparer la logique** : elle introduit la distinction entre un énoncé et sa réciproque, notion reprise avec la contraposée.

---

## Méthode

**1. Repérer le côté le plus long** : c'est le seul candidat possible pour être l'hypoténuse. On le note $c$ ; les deux autres sont notés $a$ et $b$.

**2. Calculer séparément** $c^2$ et $a^2 + b^2$. Garder deux calculs distincts, jamais mélangés.

**3. Comparer les deux résultats.**

**4. Conclure en citant la réciproque** : si $c^2 = a^2 + b^2$, le triangle est rectangle et l'angle droit est celui opposé à $c$.

**5. Nommer l'angle droit** : si $c = BC$, alors $\widehat{A}$ est l'angle droit.

---

## Exemple 1 — Application directe

**Énoncé :** Le triangle $MNP$ a pour côtés $MN = 7$ cm, $NP = 24$ cm et $PM = 25$ cm. Est-il rectangle ?

**Résolution :**
1. Le côté le plus long est $PM = 25$ cm : $c = 25$, $a = 7$, $b = 24$.
2. D'une part : $c^2 = 25^2 = 625$.
3. D'autre part : $a^2 + b^2 = 7^2 + 24^2 = 49 + 576 = 625$.
4. On a $c^2 = a^2 + b^2$ : d'après la réciproque du théorème de Pythagore, le triangle $MNP$ est rectangle, d'hypoténuse $PM$.

**Vérification :** l'angle droit est opposé à $PM$, donc $\widehat{N} = 90°$. On retombe bien sur le triplet pythagoricien 7-24-25 (multiple de structure, comme 3-4-5), et $25 > 24 > 7$ : le plus grand côté porte l'hypoténuse, cohérent.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Avant de couler une dalle rectangulaire, un ouvrier vérifie que le coin $A$ est bien droit. Il mesure au sol $AB = 6$ m, $AD = 4{,}5$ m, puis la diagonale $BD = 7{,}5$ m. Le coin $A$ est-il droit ?

**Résolution :**
- Modélisation : $AB$, $AD$ et $BD$ sont les trois côtés d'un triangle $ABD$ ; le coin $A$ est droit si ce triangle est rectangle en $A$, c'est-à-dire si $BD$ est l'hypoténuse.
- Calculs : le côté le plus long est $BD = 7{,}5$ m.
  $$BD^2 = 7{,}5^2 = 56{,}25$$
  $$AB^2 + AD^2 = 6^2 + 4{,}5^2 = 36 + 20{,}25 = 56{,}25$$
  Les deux résultats sont égaux.
- Vérification : $BD^2 = AB^2 + AD^2$, donc le triangle $ABD$ est rectangle en $A$ : le coin $A$ de la dalle est bien un angle droit.

**Conclusion :** la dalle est d'équerre en $A$. Ordre de grandeur cohérent : la diagonale $7{,}5$ m est plus longue que chaque côté ($6$ m et $4{,}5$ m).

---

## Erreurs fréquentes

- **Prendre le mauvais côté pour $c$** : si l'égalité est testée avec un côté qui n'est pas le plus long, on ne peut pas conclure. $c$ est toujours le plus grand côté.
- **Confondre théorème et réciproque** : le théorème direct sert à calculer une longueur dans un triangle déjà reconnu rectangle ; la réciproque sert à décider si un triangle est rectangle. Faire l'inverse est faux.
- **Additionner les carrés mais oublier de comparer** : l'étape décisive est la comparaison $c^2$ vs $a^2 + b^2$ ; écrire seulement « $49+576=625$ » sans conclure ne suffit pas.
- **Conclure avec des mesures arrondies** : en pratique, des mesures réelles ne donnent presque jamais une égalité parfaite ; la réciproque exige une égalité exacte (ou un encadrement justifié).
- **Oublier de nommer l'angle droit** : une réponse « le triangle est rectangle » doit préciser en quel sommet — celui opposé au plus grand côté.

---

## À retenir

- Réciproque de Pythagore : si $c$ est le plus grand côté d'un triangle et $a^2 + b^2 = c^2$, alors le triangle est rectangle, d'hypoténuse $c$.
- Elle exige **un triangle quelconque** dont on compare les trois longueurs : c'est un test, pas une formule de calcul de longueur.
- Piège majeur : toujours identifier le plus long côté avant d'écrire l'égalité.
- La suite logique : si l'égalité n'est pas vérifiée, c'est la contraposée qui s'applique.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Géométrie (Champ 1)
* **Type :** Théorème

> FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Théorème de Pythagore (section Réciproque)](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_de_Pythagore)
* [Khan Academy — Géométrie](https://fr.khanacademy.org/math/geometrie) (rechercher « réciproque de Pythagore »)
* [Maths et tiques — Théorème de Pythagore et sa réciproque](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Contraposée de Pythagore](contrapositive-pythagorean-theorem.md)
- [Relations métriques du triangle rectangle](metric-relations-right-triangle.md)
- [Réciproque de Thalès](converse-of-thales.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
