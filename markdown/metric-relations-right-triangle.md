# Relations métriques du triangle rectangle

## Objectif d'apprentissage

Utiliser les relations métriques du triangle rectangle (théorème de la cathète, théorème de la hauteur, produit des cathètes) pour calculer une longueur inconnue — hauteur relative à l'hypoténuse, segment de l'hypoténuse ou cathète — et contrôler le résultat par les deux formules de l'aire.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des racines carrées](square-root-properties.md)

---

## En bref

Dans un triangle rectangle, la hauteur issue de l'angle droit découpe l'hypoténuse en deux segments. On obtient alors trois relations : chaque cathète est moyenne géométrique entre sa projection et l'hypoténuse, et la hauteur est moyenne géométrique des deux segments de l'hypoténuse. Connaître deux longueurs du triangle suffit alors pour tout calculer.

---

## Définition

### Définition précise

Soit $ABC$ un triangle rectangle en $A$, et $H$ le pied de la hauteur issue de $A$ sur l'hypoténuse $BC$. On note $BC = a$, $AB = c$, $AC = b$, $BH = m$, $CH = n$ et $AH = h$.

**Hypothèses :** $ABC$ est rectangle en $A$ ; $H$ est le pied de la hauteur issue de $A$ ; $H$ est situé entre $B$ et $C$ (donc $m + n = a$).

**Conclusion :**
$$ c^2 = m \cdot a \qquad \text{(théorème de la cathète)} $$
$$ b^2 = n \cdot a \qquad \text{(théorème de la cathète)} $$
$$ h^2 = m \cdot n \qquad \text{(théorème de la hauteur)} $$
$$ a \cdot h = b \cdot c \qquad \text{(produit des cathètes)} $$

**Preuve (idée) :** la hauteur partage le triangle rectangle en deux triangles rectangles $ABH$ et $ACH$, tous deux semblables au grand triangle $ABC$ (ils ont deux angles égaux : l'angle droit et un angle commun). En écrivant les proportions entre côtés homologues des triangles semblables, on obtient $\frac{m}{c}=\frac{c}{a}$, soit $c^2 = ma$ ; les autres relations s'obtiennent de la même façon.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer une hauteur sans la mesurer** : la hauteur relative à l'hypoténuse s'obtient par un simple produit, ce qui est précieux quand le point de chute est inaccessible.
- **Relier les trois triangles d'une même figure** : la similitude entre les trois triangles rectangles est le fil conducteur, repris en géométrie et en trigonométrie en 4e.
- **Donner du sens à la moyenne géométrique** : la hauteur est la moyenne géométrique de $m$ et $n$ ; ce concept revient en statistique et en suite géométrique.
- **Applications concrètes** : charpente et pente de toit (hauteur sous faîtage), topographie, découpes en menuiserie où l'on connaît l'hypoténuse et les projections.

---

## Méthode

**1. Vérifier le cadre** : triangle rectangle, angle droit identifié, hypoténuse localisée, hauteur issue de l'angle droit tracée (pied $H$ sur l'hypoténuse).

**2. Nommer les grandeurs** : $a$ (hypoténuse), $m$ et $n$ (segments de l'hypoténuse avec $m+n=a$), $c$ et $b$ (cathètes), $h$ (hauteur).

**3. Choisir la relation qui relie les données à l'inconnue** :
- cathète + segment + hypoténuse → $c^2 = m \cdot a$ ;
- hauteur + deux segments → $h^2 = m \cdot n$ ;
- aire double → $a \cdot h = b \cdot c$.

**4. Résoudre** : si l'inconnue est au carré, prendre la racine carrée (longueurs positives).

**5. Contrôler** : $m + n = a$, et l'aire du triangle doit être la même calculée par les cathètes ou par la base-hypoténuse.

---

## Exemple 1 — Application directe

**Énoncé :** Le triangle $ABC$ est rectangle en $A$, avec $AB = 6$ cm, $AC = 8$ cm et $BC = 10$ cm. La hauteur $[AH]$ est issue de $A$. Calculer $BH$, $CH$ et $AH$.

**Résolution :**
1. Hypothénuse $a = 10$ cm ; cathètes $c = AB = 6$ cm et $b = AC = 8$ cm.
2. Théorème de la cathète pour $AB$ : $c^2 = m \cdot a$, donc $6^2 = BH \times 10$, d'où $BH = \dfrac{36}{10} = 3{,}6$ cm.
3. Théorème de la cathète pour $AC$ : $b^2 = n \cdot a$, donc $8^2 = CH \times 10$, d'où $CH = \dfrac{64}{10} = 6{,}4$ cm.
4. Théorème de la hauteur : $h^2 = BH \times CH = 3{,}6 \times 6{,}4 = 23{,}04$, donc $AH = \sqrt{23{,}04} = 4{,}8$ cm.

**Vérification :** $BH + CH = 3{,}6 + 6{,}4 = 10 = BC$ ✓. Aire par les cathètes : $\frac{6 \times 8}{2} = 24$ cm² ; aire par la base : $\frac{10 \times 4{,}8}{2} = 24$ cm² ✓. La hauteur (4,8 cm) est bien plus petite que chaque cathète, comme attendu.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un fronton de façade a la forme d'un triangle rectangle. Sa base (l'hypoténuse) mesure $25$ m et la hauteur issue de l'angle droit la partage en deux segments de $9$ m et $16$ m. Calculer la hauteur du fronton et les deux autres côtés du triangle.

**Résolution :**
- Modélisation : on connaît $m = 9$ m, $n = 16$ m et $a = 25$ m ; on cherche $h$, $c$ et $b$.
- Calculs :
  - hauteur : $h^2 = m \cdot n = 9 \times 16 = 144$, donc $h = 12$ m ;
  - côté adjacent au segment de $9$ m : $c^2 = m \cdot a = 9 \times 25 = 225$, donc $c = 15$ m ;
  - côté adjacent au segment de $16$ m : $b^2 = n \cdot a = 16 \times 25 = 400$, donc $b = 20$ m.
- Vérification : $15^2 + 20^2 = 225 + 400 = 625 = 25^2$ : les trois côtés respectent bien le théorème de Pythagore. Aire : $\frac{15 \times 20}{2} = 150$ m² $= \frac{25 \times 12}{2}$ ✓.

**Conclusion :** le fronton a une hauteur de $12$ m et des côtés de $15$ m et $20$ m. Les valeurs sont plausibles : chaque cathète est plus petite que l'hypoténuse de $25$ m.

---

## Erreurs fréquentes

- **Mélanger les projections** : pour la cathète $AB$, c'est $BH$ (le segment adjacent) qui intervient, pas $CH$. On écrit $c^2 = BH \cdot BC$ et non $c^2 = BH \cdot CH$.
- **Appliquer les relations hors triangle rectangle** : elles ne valent que pour un triangle rectangle et sa hauteur relative à l'hypoténuse.
- **Oublier le contrôle $m + n = a$** : c'est le premier réflexe de vérification ; un total différent de l'hypoténuse signale une erreur de calcul.
- **Confondre le théorème de la hauteur et celui de la cathète** : le premier relie $h$, $m$, $n$ ; le second relie une cathète, sa projection et l'hypoténuse.
- **Oublier la racine carrée** : une relation du type $h^2 = 23{,}04$ donne une longueur $h = 4{,}8$, pas $h = 23{,}04$.

---

## À retenir

- Notations : $ABC$ rectangle en $A$, $H$ pied de la hauteur sur l'hypoténuse, $m = BH$, $n = CH$, $a = BC$, $h = AH$.
- $c^2 = m \cdot a$, $b^2 = n \cdot a$, $h^2 = m \cdot n$, $a \cdot h = b \cdot c$.
- Conditions : triangle rectangle, hauteur issue de l'angle droit, $m + n = a$.
- Vérification systématique : $m + n = a$ et égalité des deux aires.
- Ces relations prolongent Pythagore et préparent la trigonométrie.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Géométrie (Champ 1)
* **Type :** Propriété

> FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Relations métriques](https://fr.wikipedia.org/wiki/Relations_m%C3%A9triques)
* [Alloprof — Les relations métriques dans le triangle rectangle](https://www.alloprof.qc.ca/fr/eleves/bv/mathematiques/les-relations-metriques-dans-le-triangle-rectangl-m1286)
* [Khan Academy — Géométrie](https://fr.khanacademy.org/math/geometrie) (rechercher « relations métriques triangle rectangle »)

---

## Liens avec d'autres notions

- [Théorème de Pythagore](pythagorean-theorem.md)
- [Réciproque de Pythagore](converse-pythagorean-theorem.md)
- [Théorème de Thalès](thales-theorem.md)
- [Propriétés des racines carrées](square-root-properties.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
