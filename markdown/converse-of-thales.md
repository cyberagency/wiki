# Réciproque de Thalès

## Objectif d'apprentissage

Énoncer les hypothèses de la réciproque de Thalès, vérifier l'égalité de deux rapports de longueurs issus d'un même sommet et conclure au parallélisme de deux droites, y compris pour contrôler une construction dans une situation contextualisée.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Théorème de Thalès](thales-theorem.md)
- [Proportionnalité directe](direct-proportionality.md)

---

## En bref

Le théorème de Thalès calcule des longueurs quand on sait que les droites sont parallèles ; sa réciproque fait le chemin inverse : si deux points placés sur deux côtés partant d'un même sommet découpent des segments proportionnels, alors la droite qui les relie est parallèle au troisième côté. C'est un outil de vérification du parallélisme à partir de simples mesures de longueurs.

---

## Définition

### Définition précise

Soit un triangle $ABC$, $D$ un point de la droite $(AB)$ et $E$ un point de la droite $(AC)$, distincts de $A$.

**Hypothèses :**
1. les points $A$, $B$, $D$ d'une part et $A$, $C$, $E$ d'autre part sont dans le **même ordre** (tous les deux sur les segments $[AB]$, $[AC]$, ou tous les deux sur les prolongements) ;
2. $\dfrac{AD}{AB} = \dfrac{AE}{AC}$.

**Conclusion :** $(DE) \parallel (BC)$.

**Contraposée :** si $\dfrac{AD}{AB} \neq \dfrac{AE}{AC}$, alors les droites $(DE)$ et $(BC)$ ne sont pas parallèles.

**Preuve (idée) :** par $D$ passe une unique droite parallèle à $(BC)$ ; elle coupe $(AC)$ en $E'$. Par le théorème de Thalès, $\dfrac{AE'}{AC} = \dfrac{AD}{AB}$. Si ce rapport vaut aussi $\dfrac{AE}{AC}$, alors $AE' = AE$ et le point $E'$ est confondu avec $E$ : la droite est bien $(DE)$.

---

## Pourquoi cette notion est-elle utile ?

- **Prouver un parallélisme sans mesurer d'angles** : il suffit de quatre mesures de longueurs, faciles à réaliser sur le terrain avec un mètre.
- **Contrôler une construction** : vérifier qu'une traverse, une planche ou un renfort est parallèle à un autre élément (cadre, ferme de toit, charpente).
- **Compléter le théorème de Thalès** : les deux énoncés forment une paire « sens direct » / « sens réciproque », comme le couple Pythagore / réciproque de Pythagore.
- **Fonder la similarité** : deux triangles dont les côtés correspondants sont proportionnels sont des agrandissements-réductions l'un de l'autre ; la réciproque garantit que leurs côtés sont parallèles.

---

## Méthode

1. **Identifier la configuration** : deux droites $(AB)$ et $(AC)$ sécantes en $A$, avec $D \in (AB)$ et $E \in (AC)$. Vérifier que les quatre longueurs $AD$, $AB$, $AE$, $AC$ partent bien du sommet commun $A$.
2. **Vérifier l'ordre des points** : $D$ entre $A$ et $B$ et $E$ entre $A$ et $C$, ou tous les deux sur les prolongements dans le même sens.
3. **Écrire les deux rapports** $\dfrac{AD}{AB}$ et $\dfrac{AE}{AC}$ (dans la même unité) et les simplifier.
4. **Comparer** : si les rapports sont égaux, conclure $(DE) \parallel (BC)$ ; sinon, conclure que les droites ne sont pas parallèles.
5. **Vérifier la cohérence** : si $D$ et $E$ sont à l'intérieur des côtés, les deux rapports doivent être inférieurs à $1$.

---

## Exemple 1 — Application directe

**Énoncé :** Dans le triangle $ABC$, on place $D \in [AB]$ avec $AD = 2$ cm et $AB = 6$ cm, puis $E \in [AC]$ avec $AE = 3$ cm et $AC = 9$ cm. Que peut-on dire des droites $(DE)$ et $(BC)$ ?

**Résolution :**
1. Les points sont bien dans l'ordre : $D$ entre $A$ et $B$, $E$ entre $A$ et $C$.
2. Premier rapport : $\dfrac{AD}{AB} = \dfrac{2}{6} = \dfrac13$.
3. Second rapport : $\dfrac{AE}{AC} = \dfrac{3}{9} = \dfrac13$.
4. Les deux rapports sont égaux : $\dfrac{AD}{AB} = \dfrac{AE}{AC}$, donc $(DE) \parallel (BC)$.

**Vérification :** on contrôle aussi avec les portions restantes : $\dfrac{AD}{DB} = \dfrac{2}{4} = \dfrac12$ et $\dfrac{AE}{EC} = \dfrac{3}{6} = \dfrac12$ : les segments sont découpés dans le même rapport, ce qui confirme la cohérence. Les deux rapports sont bien inférieurs à $1$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une ferme de toit a la forme d'un triangle $ABC$ dont la base est $[BC]$. Un renfort $[DE]$ relie le montant $[AB]$ à $1{,}2$ m de $A$ et le montant $[AC]$ à $1{,}5$ m de $A$. On mesure $AB = 3{,}6$ m et $AC = 4{,}5$ m. Le renfort $[DE]$ est-il parallèle au sol $[BC]$ ?

**Résolution :**
- Modélisation : $D \in [AB]$, $E \in [AC]$, points dans l'ordre. On compare $\dfrac{AD}{AB}$ et $\dfrac{AE}{AC}$.
- Calculs :
  - $\dfrac{AD}{AB} = \dfrac{1{,}2}{3{,}6} = \dfrac13$ ;
  - $\dfrac{AE}{AC} = \dfrac{1{,}5}{4{,}5} = \dfrac13$.
- Les deux rapports sont égaux : par la réciproque de Thalès, $(DE) \parallel (BC)$ : le renfort est bien horizontal.
- Vérification : si le montage avait été décalé avec $AE = 2$ m, on aurait $\dfrac{2}{4{,}5} \approx 0{,}44 \neq \dfrac13$ : le renfort n'aurait pas été parallèle. L'égalité exacte des rapports est indispensable.

**Conclusion :** le renfort $[DE]$ est parallèle au sol $[BC]$.

---

## Erreurs fréquentes

- **Prendre $\dfrac{AD}{DB}$ au lieu de $\dfrac{AD}{AB}$** — les dénominateurs doivent être les longueurs complètes des côtés issus de $A$, pas les portions restantes.
- **Comparer des rapports croisés** — $\dfrac{AD}{AC}$ contre $\dfrac{AE}{AB}$ n'a aucun sens : chaque rapport met en jeu deux longueurs du même côté.
- **Oublier la condition d'ordre** — en configuration « papillon » (droites qui se croisent), les points doivent être dans le même ordre sur les deux droites.
- **Utiliser la réciproque alors que le parallélisme est déjà connu** — on ne démontre rien de nouveau ; c'est le théorème direct qu'il faut alors employer pour calculer des longueurs.
- **Confondre théorème et réciproque** — le théorème suppose le parallélisme et calcule des longueurs ; la réciproque suppose l'égalité des rapports et prouve le parallélisme.
- **Mélanger les unités** (mètres et centimètres) dans les rapports.

---

## À retenir

- Hypothèses : $D \in (AB)$, $E \in (AC)$, même ordre des points, $\dfrac{AD}{AB} = \dfrac{AE}{AC}$.
- Conclusion : $(DE) \parallel (BC)$.
- Contraposée : rapports inégaux ⇒ droites non parallèles.
- Le théorème direct calcule des longueurs ; la réciproque démontre un parallélisme.
- L'égalité doit être exacte : une petite erreur de mesure change la conclusion.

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

* [Wikipédia — Théorème de Thalès](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_de_Thal%C3%A8s) (la réciproque y est traitée)
* [Khan Academy — Le théorème de Thalès](https://fr.khanacademy.org/math/geometrie) (rechercher « réciproque de Thalès »)
* [Maths et tiques — Théorème de Thalès](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Réciproque de Pythagore](converse-pythagorean-theorem.md)
- [Théorème de Thalès](thales-theorem.md)
- [Propriétés des agrandissements et réductions](scaling-properties.md)
- [Propriétés des angles et parallèles](angles-and-parallels.md)

---

## Retour

[Vue d'ensemble 2e](year-2-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
