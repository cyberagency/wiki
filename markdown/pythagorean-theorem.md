# Théorème de Pythagore

## Objectif d'apprentissage

Énoncer le théorème de Pythagore avec ses hypothèses, calculer une longueur manquante dans un triangle rectangle (hypoténuse ou cathète) en choisissant correctement l'opération, et l'utiliser pour résoudre des problèmes contextualisés nécessitant de reconnaître ou de construire un triangle rectangle.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des racines carrées](square-root-properties.md)

---

## En bref

Dans un triangle rectangle, le carré de la longueur de l'hypoténuse est égal à la somme des carrés des longueurs des deux autres côtés : $a^2 + b^2 = c^2$. C'est la formule qui permet de « calculer une distance » dès qu'on a un angle droit.

---

## Définition

### Définition précise

Soit un triangle rectangle dont l'hypoténuse (le côté opposé à l'angle droit) a pour longueur $c$, et dont les cathètes (les deux côtés formant l'angle droit) ont pour longueurs $a$ et $b$.

**Hypothèses :** le triangle est rectangle (un angle droit de $90°$).

**Conclusion :**
$$a^2 + b^2 = c^2$$

**Preuve (idée) :** on construit un carré de côté $a+b$. En le découpant de deux façons différentes (quatre triangles rectangles identiques plus un carré central), on montre que l'aire du carré construit sur l'hypoténuse ($c^2$) vaut la somme des aires des carrés construits sur les cathètes ($a^2 + b^2$). Cette démonstration par découpage d'aires est une démonstration « sans un mot » : elle se voit et se vérifie par comptage d'aires.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer une distance dans le plan** : toute distance entre deux points se ramène à l'hypoténuse d'un triangle rectangle (différence d'abscisses et d'ordonnées comme cathètes) — c'est le fondement de la formule de la distance entre deux points.
- **Vérifier qu'un angle est droit** : la réciproque du théorème sert à tester si un triangle (ou une construction réelle) est rectangle à partir des seules longueurs.
- **Outil transversal** : indispensable en géométrie, trigonométrie, mais aussi en sciences (composantes de forces, ondes) et dans la vie courante (échelle contre un mur, diagonale d'un écran, câblage).
- **Articulation de la progression** : il relie les propriétés des triangles (1re) et les racines carrées (3e) aux relations métriques et à la trigonométrie (4e).

---

## Méthode

**1. Vérifier le triangle rectangle** : identifier l'angle droit et l'hypoténuse (le côté opposé à l'angle droit, le plus long).

**2. Nommer** : $c$ = hypoténuse, $a$ et $b$ = cathètes.

**3. Choisir l'opération :**
- pour calculer l'hypoténuse : $c = \sqrt{a^2 + b^2}$ ;
- pour calculer une cathète connaissant l'autre et l'hypoténuse : $a = \sqrt{c^2 - b^2}$.

**4. Vérifier l'ordre de grandeur :** l'hypoténuse est plus longue que chaque cathète ; le résultat doit être cohérent (ex. pour des cathètes 6 et 8, l'hypoténuse est 10, pas 7 ni 14).

---

## Exemple 1 — Application directe

**Énoncé :** Un triangle $ABC$ est rectangle en $A$, avec $AB = 6$ cm et $AC = 8$ cm. Calculer $BC$.

**Résolution :**
1. Le triangle est rectangle en $A$ : l'hypoténuse est $BC$.
2. D'après le théorème de Pythagore :
   $$BC^2 = AB^2 + AC^2 = 6^2 + 8^2 = 36 + 64 = 100$$
3. Donc $BC = \sqrt{100} = 10$ cm.

**Vérification :** l'hypoténuse (10 cm) est bien plus longue que chaque cathète (6 et 8 cm) ; et $36 + 64 = 100$ : la somme des carrés des cathètes redonne bien le carré de l'hypoténuse.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une échelle de 5 m est appuyée contre un mur vertical. Son pied est placé à 1,4 m du mur. À quelle hauteur le haut de l'échelle touche-t-il le mur ?

**Résolution :**
- Modélisation : le mur est vertical et le sol horizontal, donc le mur et le sol forment un angle droit. L'échelle, le mur et le sol dessinent un triangle rectangle dont l'hypoténuse est l'échelle (5 m) et dont une cathète est la distance au mur (1,4 m).
- On cherche la hauteur $h$, autre cathète :
  $$5^2 = h^2 + 1{,}4^2$$
  $$25 = h^2 + 1{,}96$$
  $$h^2 = 25 - 1{,}96 = 23{,}04$$
  $$h = \sqrt{23{,}04} = 4{,}8\ \text{m}$$
- Vérification : $4{,}8^2 + 1{,}4^2 = 23{,}04 + 1{,}96 = 25 = 5^2$. Le triangle est bien rectangle et l'échelle arrive à 4,8 m, ce qui est plausible (un peu moins que la longueur de l'échelle).

**Conclusion :** le haut de l'échelle touche le mur à 4,8 m du sol.

---

## Erreurs fréquentes

- **Additionner quand il faut soustraire** : pour une cathète, écrire $h^2 = 5^2 + 1{,}4^2$ donne $\sqrt{26{,}96}\approx 5{,}2$, impossible car la cathète serait plus longue que l'hypoténuse. La cathète se calcule par **soustraction** : $c^2 = a^2 + b^2$ avec $c$ l'hypoténuse.
- **Confondre cathète et hypoténuse** : appliquer la formule aux mauvais côtés. L'hypoténuse est toujours opposée à l'angle droit et c'est le plus grand côté.
- **Oublier la racine carrée** : conclure « $BC^2 = 100$ » au lieu de « $BC = 10$ ». On demande une longueur, pas un carré.
- **Appliquer le théorème hors d'un triangle rectangle** : la relation $a^2+b^2=c^2$ n'est valable que dans un triangle rectangle.
- **Erreurs d'unité** : mélanger cm et m sans convertir ; les trois longueurs doivent être dans la même unité avant d'élever au carré.

---

## À retenir

- Hypoténuse $c$, cathètes $a$ et $b$ : dans un triangle rectangle, $a^2 + b^2 = c^2$.
- Hypoténuse : $c = \sqrt{a^2+b^2}$ ; cathète : $a = \sqrt{c^2-b^2}$.
- Conditions : triangle rectangle, longueurs dans la même unité.
- La réciproque (et la contraposée) permettent de tester si un triangle est rectangle.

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

* [Wikipédia — Théorème de Pythagore](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_de_Pythagore)
* [Khan Academy — Le théorème de Pythagore](https://fr.khanacademy.org/math/geometrie) (rechercher « Pythagore »)
* [Maths et tiques — Théorème de Pythagore](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Réciproque de Pythagore](converse-pythagorean-theorem.md)
- [Contraposée de Pythagore](contrapositive-pythagorean-theorem.md)
- [Relations métriques du triangle rectangle](metric-relations-right-triangle.md)
- [Propriétés des racines carrées](square-root-properties.md)
- [Distance entre deux points](distance-two-points.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
