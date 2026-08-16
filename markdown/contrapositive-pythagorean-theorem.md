# Contraposée de Pythagore

## Objectif d'apprentissage

Établir qu'un triangle n'est pas rectangle lorsque l'égalité des carrés n'est pas vérifiée, distinguer clairement la contraposée de la réciproque du théorème de Pythagore, et utiliser ce critère pour déterminer la nature d'un triangle.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Réciproque de Pythagore](converse-pythagorean-theorem.md)
- [Propriétés des triangles](triangle-properties.md)

---

## En bref

Si, dans un triangle, le carré du côté le plus long n'est pas égal à la somme des carrés des deux autres côtés, alors ce triangle n'est pas rectangle. C'est le « test négatif » : il élimine l'hypothèse d'un angle droit, quand la réciproque la confirme.

---

## Définition

### Définition précise

Soit un triangle dont les côtés mesurent $a$, $b$ et $c$, avec $c$ le plus long des trois.

**Hypothèses :** le triangle est quelconque et $a^2 + b^2 \neq c^2$.

**Conclusion :** le triangle n'est pas rectangle.

**Contraposée du théorème de Pythagore :**
$$ a^2 + b^2 \neq c^2 \quad \Longrightarrow \quad \text{le triangle n'est pas rectangle} $$

**Preuve (idée) :** la contraposée d'une implication « si P alors Q » est « si non Q alors non P », et elle a exactement la même valeur de vérité. Si le triangle était rectangle, le théorème de Pythagore donnerait forcément $a^2 + b^2 = c^2$, ce qui contredit l'hypothèse. L'égalité étant fausse, le triangle ne peut pas être rectangle.

---

## Pourquoi cette notion est-elle utile ?

- **Trancher le cas « pas d'angle droit »** : la réciproque confirme un angle droit, la contraposée l'exclut ; ensemble, elles couvrent tous les cas de figure.
- **Contrôler une construction** : un cadre, une charpente ou un support triangulaire « qui devrait être d'équerre » et qui ne vérifie pas l'égalité est, de façon certaine, mal assemblé.
- **Déterminer la nature d'un triangle** : comparer $a^2+b^2$ à $c^2$ permet en 3e de distinguer triangle obtusangle et triangle acutangle, pas seulement « non rectangle ».
- **Entraîner au raisonnement logique** : la contraposée est une technique de démonstration réutilisée dans toute la suite du secondaire.

---

## Méthode

**1. Repérer le côté le plus long** : on le note $c$ ; c'est le seul qui peut être l'hypoténuse si le triangle était rectangle.

**2. Calculer $c^2$ et $a^2 + b^2$ séparément.**

**3. Comparer** : si les deux valeurs sont différentes, appliquer la contraposée.

**4. Conclure** : « le triangle n'est pas rectangle ». On peut préciser la nature de l'angle opposé à $c$ : s'il est obtus ($a^2+b^2 < c^2$), le triangle est obtusangle ; s'il est aigu ($a^2+b^2 > c^2$), le triangle est acutangle.

---

## Exemple 1 — Application directe

**Énoncé :** Le triangle $ABC$ a pour côtés $AB = 5$ cm, $AC = 7$ cm et $BC = 9$ cm. Est-il rectangle ?

**Résolution :**
1. Le côté le plus long est $BC = 9$ cm : $c = 9$, $a = 5$, $b = 7$.
2. D'une part : $c^2 = 9^2 = 81$.
3. D'autre part : $a^2 + b^2 = 5^2 + 7^2 = 25 + 49 = 74$.
4. On a $81 \neq 74$ : d'après la contraposée du théorème de Pythagore, le triangle $ABC$ n'est pas rectangle.
5. De plus $a^2+b^2 < c^2$ : l'angle opposé à $BC$, soit $\widehat{A}$, est obtus. Le triangle est obtusangle.

**Vérification :** $5^2+7^2 = 74$ et $9^2 = 81$ : l'écart n'est pas nul, donc aucun angle droit possible. Un triangle de côtés $5$, $7$, $9$ est effectivement obtusangle (l'angle le plus grand dépasse $90°$).

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un menuisier assemble trois planches de $30$ cm, $40$ cm et $55$ cm pour former un support triangulaire. Il veut que l'angle entre les planches de $30$ cm et $40$ cm soit droit. L'est-il ?

**Résolution :**
- Modélisation : l'angle entre les planches de $30$ cm et $40$ cm sera droit si le triangle est rectangle, avec pour hypoténuse le plus long côté, $55$ cm.
- Calculs : $c^2 = 55^2 = 3025$.
  $$a^2 + b^2 = 30^2 + 40^2 = 900 + 1600 = 2500$$
  $$3025 \neq 2500$$
- Vérification : l'égalité n'est pas vérifiée, donc d'après la contraposée le triangle n'est pas rectangle. Comme $a^2+b^2 < c^2$, l'angle opposé à la planche de $55$ cm est obtus ; l'angle entre les planches de $30$ cm et $40$ cm est plus petit qu'un angle droit.

**Conclusion :** le montage n'est pas d'équerre. Le menuisier doit corriger ses mesures (un vrai triangle rectangle de ce type serait $30$, $40$, $50$ : on aurait $30^2+40^2 = 50^2$).

---

## Erreurs fréquentes

- **Confondre contraposée et réciproque** : la réciproque conclut « le triangle est rectangle » quand l'égalité est vraie ; la contraposée conclut « le triangle n'est pas rectangle » quand elle est fausse. Les deux énoncés ne s'appliquent pas dans le même cas.
- **Utiliser un côté qui n'est pas le plus long** : comparer $7^2$ à $5^2+9^2$ dans l'exemple 1 n'apprend rien ; c'est toujours le plus grand côté qui doit jouer le rôle de $c$.
- **Conclure « obtus » sans comparer** : l'inégalité $a^2+b^2 < c^2$ indique un angle obtus, mais $a^2+b^2 > c^2$ indique un angle aigu ; dire seulement « pas rectangle » est insuffisant si la nature précise est demandée.
- **Se fier à des mesures arrondies** : une égalité « presque » vraie ne permet ni de conclure rectangle (réciproque) ni de conclure non rectangle (contraposée) sans justifier la précision.
- **Croire que la contraposée est « plus faible » que le théorème** : les deux sont équivalents logiquement ; la contraposée n'est pas une approximation.

---

## À retenir

- Contraposée de Pythagore : si $c$ est le plus grand côté d'un triangle et $a^2 + b^2 \neq c^2$, alors le triangle n'est pas rectangle.
- Comparaison systématique à faire : $c^2$ d'une part, $a^2+b^2$ d'autre part.
- Affinage : $a^2+b^2 < c^2$ → angle obtus ; $a^2+b^2 > c^2$ → angles aigus.
- À distinguer absolument de la réciproque, qui traite du cas d'égalité.
- Ce raisonnement (contraposée) sert aussi pour d'autres théorèmes, comme celui de Thalès.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Géométrie (Champ 1)
* **Type :** Théorème

FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Théorème de Pythagore (section Contraposée)](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_de_Pythagore)
* [Khan Academy — Géométrie](https://fr.khanacademy.org/math/geometrie) (rechercher « contraposée de Pythagore »)
* [Maths et tiques — Théorème de Pythagore et sa réciproque](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Réciproque de Pythagore](converse-pythagorean-theorem.md)
- [Relations métriques du triangle rectangle](metric-relations-right-triangle.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
