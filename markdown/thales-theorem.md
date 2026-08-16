# Théorème de Thalès

## Objectif d'apprentissage

Énoncer les conditions d'application du théorème de Thalès, établir les égalités de rapports dans une configuration triangulaire, calculer une longueur manquante et l'utiliser pour résoudre des problèmes contextualisés de proportionnalité géométrique.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Condition de parallélisme](parallelism-condition.md)
- [Proportionnalité directe](direct-proportionality.md)

---

## En bref

Dans un triangle, une droite parallèle à un côté coupe les deux autres côtés et découpe des segments **proportionnels** : c'est une version géométrique de la proportionnalité. Si $(DE) \parallel (BC)$, alors $\dfrac{AD}{AB}=\dfrac{AE}{AC}=\dfrac{DE}{BC}$.

---

## Définition

### Définition précise

Soit un triangle $ABC$, $D$ un point du côté $[AB]$ et $E$ un point du côté $[AC]$.

**Hypothèses :** $(DE) \parallel (BC)$.

**Conclusion :**
$$\frac{AD}{AB}=\frac{AE}{AC}=\frac{DE}{BC}$$

Le rapport commun est le **rapport d'agrandissement-réduction** : le triangle $ADE$ est une réduction (ou un agrandissement) du triangle $ABC$, de rapport $k = \dfrac{AD}{AB}$.

**Preuve (idée) :** $ADE$ et $ABC$ sont deux triangles superposables après un agrandissement-réduction de rapport $k$ (les côtés correspondants sont parallèles, donc les angles sont égaux) ; les longueurs de tous les côtés sont multipliées par le même nombre $k$.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer des longueurs inaccessibles** : mesurer indirectement une hauteur, une largeur ou une distance à partir d'une figure en triangle et d'une parallèle (ombre d'un arbre, largeur d'une rivière, hauteur d'un bâtiment).
- **Justifier des agrandissements-réductions** : le théorème de Thalès formalise la proportionnalité des longueurs dans les figures semblables, déjà rencontrée avec les agrandissements et réductions.
- **Préparer la réciproque et la trigonométrie** : la réciproque permet de prouver qu'un triangle est réduction d'un autre ; la proportionnalité des côtés annonce les rapports trigonométriques étudiés en 4e.
- **Donner du sens à la proportionnalité** : le théorème relie la proportionnalité numérique apprise en 1re à une situation géométrique concrète.

---

## Méthode

**1. Identifier la configuration :** un triangle, avec un point sur un côté, un point sur un autre côté, et la droite qui les relie **parallèle** au troisième côté.

**2. Écrire les trois rapports** en respectant l'ordre : les numérateurs portent les longueurs du petit triangle ($ADE$), les dénominateurs celles du grand ($ABC$) :
$$\frac{AD}{AB}=\frac{AE}{AC}=\frac{DE}{BC}$$

**3. Remplacer par les valeurs connues et résoudre** la proportion (produit en croix) pour trouver la longueur cherchée.

**4. Vérifier la cohérence :** la longueur trouvée doit être plus petite que sa correspondante dans le grand triangle si le rapport $k < 1$, plus grande si $k > 1$.

---

## Exemple 1 — Application directe

**Énoncé :** Dans le triangle $ABC$, on place $D \in [AB]$ tel que $AD = 2$ cm, $AB = 8$ cm, et $E \in [AC]$ tel que $(DE) \parallel (BC)$. On donne $AC = 12$ cm et $BC = 20$ cm. Calculer $AE$ et $DE$.

**Résolution :**
1. La droite $(DE)$ est parallèle à $(BC)$ : on peut appliquer le théorème de Thalès.
2. Écrivons les rapports :
   $$\frac{AD}{AB}=\frac{AE}{AC}=\frac{DE}{BC}$$
   avec $AD=2$, $AB=8$, $AC=12$, $BC=20$.
3. Rapport commun : $k=\dfrac{AD}{AB}=\dfrac{2}{8}=\dfrac14$.
4. Calcul de $AE$ : $\dfrac{AE}{12}=\dfrac14$, donc $AE=\dfrac{12}{4}=3$ cm.
5. Calcul de $DE$ : $\dfrac{DE}{20}=\dfrac14$, donc $DE=\dfrac{20}{4}=5$ cm.

**Vérification :** tous les rapports valent $\dfrac14$ : $\dfrac{AE}{AC}=\dfrac{3}{12}=\dfrac14$ et $\dfrac{DE}{BC}=\dfrac{5}{20}=\dfrac14$. Les longueurs du petit triangle sont bien le quart de celles du grand.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un élève de 1,70 m mesure l'ombre d'un arbre. Son ombre à lui mesure 2,5 m, l'ombre de l'arbre 7,5 m (le soleil est bas : les rayons sont parallèles). Quelle est la hauteur de l'arbre ?

**Résolution :**
- Modélisation : le sol, l'élève et son ombre forment un triangle rectangle ; l'arbre et son ombre forment un triangle plus grand, semblable (les rayons du soleil étant parallèles, l'angle au sommet est le même). On est dans une configuration de Thalès : l'élève joue le rôle de la « parallèle » à l'arbre.
- Rapport d'agrandissement : $k=\dfrac{\text{ombre de l'arbre}}{\text{ombre de l'élève}}=\dfrac{7{,}5}{2{,}5}=3$.
- Hauteur de l'arbre : $h = k \times 1{,}70 = 3 \times 1{,}70 = 5{,}10$ m.
- Vérification : un arbre de 5,10 m avec une ombre de 7,5 m est plausible (ombre environ 1,5 fois la hauteur) ; de plus, si l'ombre de l'élève (2,5 m) correspond à sa taille (1,70 m), le rapport ombre/taille est le même pour l'arbre : $\dfrac{7{,}5}{5{,}10}\approx 1{,}47 \approx \dfrac{2{,}5}{1{,}70}$. C'est cohérent.

**Conclusion :** l'arbre mesure environ 5,10 m de haut.

---

## Erreurs fréquentes

- **Confondre les rapports** : écrire $\dfrac{AD}{DB}$ au lieu de $\dfrac{AD}{AB}$. Les dénominateurs doivent porter les longueurs du **grand** triangle (côtés entiers), pas les portions restantes.
- **Inverser numérateur et dénominateur** : $\dfrac{AB}{AD}$ au lieu de $\dfrac{AD}{AB}$ — le rapport doit être inférieur à 1 lorsque $D$ est entre $A$ et $B$.
- **Utiliser des côtés qui ne se correspondent pas** : comparer $AD$ avec $AC$ par exemple. On compare les côtés issus du même sommet ($AD \leftrightarrow AB$, $AE \leftrightarrow AC$, $DE \leftrightarrow BC$).
- **Appliquer le théorème sans le parallélisme** : sans $(DE) \parallel (BC)$, les rapports ne sont pas égaux. Le parallélisme est une hypothèse indispensable.
- **Mélanger les configurations « triangle » et « papillon »** : lorsque les droites se croisent (configurations croisées), identifier soigneusement les sommets et les côtés correspondants avant d'écrire les rapports.

---

## À retenir

- Hypothèse : triangle + droite parallèle à un côté coupant les deux autres.
- Conclusion : $\dfrac{AD}{AB}=\dfrac{AE}{AC}=\dfrac{DE}{BC}$ (numérateurs = petit triangle, dénominateurs = grand).
- Le rapport commun $k$ est le rapport d'agrandissement-réduction.
- Le théorème permet de mesurer des longueurs inaccessibles (ombres, hauteurs, distances).

---

## Référentiel officiel

* **Année du référentiel :** `S2`
* **Année :** 2e
* **Domaine :** Géométrie (Champ 1)
* **Type :** Théorème

> FWB : Référentiel du tronc commun — Mathématiques (2e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Théorème de Thalès](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_de_Thal%C3%A8s)
* [Khan Academy — Le théorème de Thalès](https://fr.khanacademy.org/math/geometrie) (rechercher « Thalès »)
* [Maths et tiques — Théorème de Thalès](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Réciproque de Thalès](converse-of-thales.md)
- [Condition de parallélisme](parallelism-condition.md)
- [Proportionnalité directe](direct-proportionality.md)
- [Propriétés des agrandissements et réductions](scaling-properties.md)

---

## Retour

[Vue d'ensemble 2e](year-2-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
