# Propriétés des positions relatives

## Objectif d'apprentissage

Identifier et énoncer les positions relatives de deux droites, d'une droite et d'un plan, et de deux plans dans l'espace, en utilisant des solides concrets (cube, prisme) et le vocabulaire précis : parallèle, sécante, perpendiculaire, gauches, coplanaire.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Angles et droites parallèles](angles-and-parallels.md)
- [Volume du parallélépipède rectangle](rectangular-prism-volume.md)
- [Distance point-plan](distance-point-to-plane.md)

---

## En bref

Dans l'espace, deux droites peuvent être **sécantes**, **parallèles**, **gauches** (ni l'un ni l'autre : elles ne se rencontrent pas et ne sont pas coplanaires) ou **confondues**. Une droite et un plan peuvent être sécants (en un point), **parallèles** (aucun point commun) ou la droite peut être **contenue** dans le plan. Deux plans peuvent être sécants (selon une droite) ou **parallèles** (ou confondus). La nouveauté par rapport au plan est l'apparition des droites **gauches**.

---

## Définition

### Définition précise

**Deux droites dans l'espace :**

- **coplanaire** : il existe un plan contenant les deux droites ;
- **sécantes** : coplanaires et ayant un point commun ;
- **parallèles** : coplanaires et sans point commun (ou confondues) ;
- **gauches** : non coplanaires — elles ne sont ni sécantes ni parallèles.

**Droite et plan :**

- la droite est **contenue** dans le plan (tous ses points y sont) ;
- la droite et le plan sont **sécants** en un point unique ;
- la droite et le plan sont **parallèles** : aucun point commun (la droite est parallèle à une droite du plan).

**Deux plans :**

- **sécants** selon une droite (leur intersection est une droite) ;
- **parallèles** (aucun point commun) ou **confondus**.

**Hypothèses :** figures de l'espace (solides) ; les définitions du plan ne suffisent pas, il faut visualiser la troisième dimension.

**Conclusion :** toute paire d'objets (droites, droite/plan, plans) tombe dans l'une des catégories ci-dessus, sans ambiguïté.

---

## Pourquoi cette notion est-elle utile ?

- **Décrire le monde réel** : murs, plafond, arêtes de pièces et de meubles sont des droites et des plans ; comprendre leurs positions permet de lire et dessiner des plans d'architecte.
- **Modéliser les solides** : l'étude du cube et des prismes (aires, volumes) commence par les positions relatives de leurs faces et arêtes.
- **Passer du plan à l'espace** : le concept nouveau de droites gauches n'existe pas en géométrie plane ; il prépare la géométrie vectorielle et analytique de l'espace.
- **Constructions géométriques** : sections de solides par des plans, projections — reposent sur ces positions relatives.

---

## Méthode

**1. Nommer les objets** (droites, plans) dans le solide étudié.

**2. Vérifier s'ils sont coplanaires** : chercher un plan qui les contient tous les deux (une face du solide, un plan diagonal).

**3. S'ils sont coplanaires** : regarder s'ils ont un point commun → sécants, ou pas → parallèles (ou confondus s'ils ont tous leurs points communs).

**4. S'ils ne sont pas coplanaires** : conclure « droites gauches ».

**5. Pour une droite et un plan** : chercher si la droite a 0, 1 ou une infinité de points dans le plan → parallèle, sécante, contenue.

**6. Vérifier avec les propriétés** : une droite parallèle à une droite du plan est parallèle au plan (ou y est contenue) ; deux plans contenant la même droite sont sécants selon cette droite.

---

## Exemple 1 — Application directe

**Énoncé :** Dans le cube $ABCDEFGH$ (face inférieure $ABCD$, face supérieure $EFGH$, avec $E$ au-dessus de $A$, $F$ au-dessus de $B$, $G$ au-dessus de $C$, $H$ au-dessus de $D$), déterminer les positions relatives suivantes.

**Résolution :**
1. Droites $AB$ et $CD$ : toutes deux dans la face $ABCD$, même direction, sans point commun → **parallèles**.
2. Droites $AB$ et $EF$ : $AB$ et $EF$ sont dans la face verticale $ABFE$, même direction → **parallèles**.
3. Droites $AB$ et $CG$ : $CG$ est verticale au-dessus de $C$ ; $AB$ et $CG$ ne sont ni parallèles ni sécantes, et aucun plan ne les contient toutes deux → **droites gauches**.
4. Droite $AB$ et plan $ABCD$ : tous les points de $AB$ sont dans la face → **contenue** dans le plan.
5. Droite $AB$ et plan $DCGH$ : $AB$ est parallèle à $CD$ (droite du plan) et n'est pas contenue dans ce plan → **parallèle au plan**.
6. Droite $AE$ et plan $ABCD$ : l'arête verticale coupe la face au point $A$ et est perpendiculaire à la face → **sécante, perpendiculaire**.
7. Plans $ABCD$ et $EFGH$ : aucun point commun, faces opposées du cube → **parallèles**.
8. Plans $ABCD$ et $ABFE$ : se partagent l'arête $AB$ → **sécants selon la droite $AB$**.

**Vérification :** dans un cube, les arêtes opposées de chaque face sont parallèles ; les quatre arêtes « horizontales longues » $AB$, $DC$, $EF$, $HG$ sont toutes parallèles entre elles. La droite $CG$ est verticale alors que $AB$ est horizontale et n'intersecte aucune verticale de l'alignement $CG$ : ces deux droites ne sont ni parallèles ni sécantes, donc gauches ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une pièce rectangulaire (plancher, plafond, quatre murs) : décrire les positions relatives de ses éléments en vocabulaire précis.

**Résolution :**
- Modélisation : le plancher et le plafond sont deux plans ; chaque mur est un plan ; les arêtes de coin et le haut d'une porte sont des droites.
- Positions :
  - Plancher et plafond : plans **parallèles** (aucun point commun).
  - Plancher et mur : plans **sécants** selon la droite de base du mur.
  - Deux murs adjacents : plans **sécants** selon l'arête verticale du coin.
  - Arête verticale d'un coin et plancher : droite et plan **perpendiculaires**, sécants en un point unique.
  - Haut de la porte (segment horizontal) et plancher : droite **parallèle au plan** du plancher (aucun point commun).
  - Deux plinthes sur des murs opposés : droites **parallèles** (toutes deux parallèles à l'axe longitudinal de la pièce, coplanaires dans un plan horizontal imaginaire).
- Vérification : chaque affirmation est cohérente avec un parallélépipède rectangle : faces opposées parallèles, faces adjacentes sécantes le long d'une arête, arête verticale perpendiculaire à la base. Une porte ouverte à $90°$ illustre d'ailleurs une droite (son bord) perpendiculaire au plan du sol.

**Conclusion :** la pièce est entièrement décrite par des positions relatives : plans parallèles, plans sécants, droite perpendiculaire à un plan, droite parallèle à un plan.

---

## Erreurs fréquentes

- **Croire que deux droites non sécantes sont forcément parallèles** : c'est vrai dans le plan, faux dans l'espace — les droites gauches ne se rencontrent pas sans être parallèles.
- **Dire que $AB$ et $CG$ « se croisent en profondeur »** : deux droites de l'espace ne se coupent que si elles ont un point commun réel ; la vue en perspective peut suggérer une intersection qui n'existe pas.
- **Confondre « droite parallèle à un plan » et « droite dans le plan »** : une droite parallèle à un plan n'y touche pas ; une droite contenue y est entièrement.
- **Appliquer la transitivité du parallélisme sans condition** : si $d_1 \parallel d_2$ et $d_2 \parallel d_3$, alors $d_1 \parallel d_3$ seulement si les trois droites sont coplanaires.
- **Oublier le cas « confondues »** : deux plans peuvent coïncider ; deux droites aussi.

---

## À retenir

- Deux droites de l'espace : sécantes, parallèles, confondues ou **gauches** (nouveauté de la 3D).
- Droite et plan : contenue, sécante (en un point), ou parallèle.
- Deux plans : sécants selon une droite, parallèles, ou confondus.
- Toujours chercher un plan commun avant de conclure parallélisme/sécance.
- S'appuie sur [les droites parallèles du plan](angles-and-parallels.md) et se prolonge vers [la distance d'un point à un plan](distance-point-to-plane.md).

---

## Référentiel officiel

* **UAA :** `4UAA2`
* **Année :** 4e
* **Domaine :** Géométrie dans l'espace
* **Type :** Propriété

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Géométrie dans l'espace](https://fr.wikipedia.org/wiki/G%C3%A9om%C3%A9trie_dans_l%27espace)
* [Khan Academy — Géométrie dans l'espace](https://fr.khanacademy.org/math/geometrie) (rechercher « positions relatives dans l'espace »)
* [Maths et tiques — Géométrie dans l'espace](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Angles et droites parallèles](angles-and-parallels.md)
- [Volume du parallélépipède rectangle](rectangular-prism-volume.md)
- [Distance point-plan](distance-point-to-plane.md)
- [Volume du cylindre](cylinder-volume.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
