# Somme des angles d'un quadrilatère

## Objectif d'apprentissage

Calculer un angle manquant d'un quadrilatère connaissant les trois autres, et justifier la somme de $360^\circ$ en découpant la figure en triangles.

---

## Prérequis

- [Somme des angles d'un triangle](sum-of-triangle-angles.md)
- [Propriétés des triangles](triangle-properties.md)
- [Propriétés des angles et parallèles](angles-and-parallels.md)

---

## En bref

Dans tout quadrilatère simple (non croisé), la somme des quatre angles intérieurs vaut $360^\circ$. C'est deux fois la somme d'un triangle : un quadrilatère se découpe en deux triangles par l'une de ses diagonales.

---

## Définition

### Définition précise

**Théorème :** Soit un quadrilatère $ABCD$ simple (convexe ou non croisé). Si on note ses angles intérieurs $\hat A$, $\hat B$, $\hat C$, $\hat D$, alors :

$$ \hat A + \hat B + \hat C + \hat D = 360^\circ = 2\pi\ \text{rad} $$

**Hypothèses :** $ABCD$ est un quadrilatère simple ; la somme vaut $360^\circ$ quel que soit le type de quadrilatère (trapèze, parallélogramme, losange, rectangle, carré...).
**Conclusion :** la somme des quatre angles intérieurs est constante, égale à $360^\circ$.
**Preuve (idée) :** on trace une diagonale, par exemple $AC$. Elle partage le quadrilatère en deux triangles $ABC$ et $ACD$, dont la somme des angles vaut chacun $180^\circ$. Les angles $\hat B$ et $\hat D$ sont déjà dans les deux triangles, et les angles autour de la diagonale se recombinent exactement en $\hat A$ et $\hat C$ : total $180^\circ + 180^\circ = 360^\circ$.

---

## Pourquoi cette notion est-elle utile ?

- Elle généralise la propriété du triangle : on passe de $180^\circ$ à $2 \times 180^\circ$ par découpage en deux triangles.
- Elle permet de retrouver un angle manquant quand on mesure un terrain, une pièce ou une parcelle quadrangulaire (arpentage, plans).
- Elle sert de contrôle : des mesures d'angles relevées sur un quadrilatère dont la somme ne vaut pas $360^\circ$ sont forcément erronées.
- Elle permet de vérifier un plan ou une figure : quatre angles corrects totalisent toujours $360^\circ$, quelle que soit la forme du quadrilatère.
- Elle prépare les propriétés des parallélogrammes, où les angles opposés sont égaux et les angles consécutifs supplémentaires.
- Dans un parallélogramme, la propriété fournit un raccourci : un seul angle connu suffit, les trois autres en découlent par les règles de $360^\circ$ et de $180^\circ$.

---

## Méthode

1. **Identifier** les quatre angles intérieurs du quadrilatère (attention : ne pas compter les angles extérieurs).
2. **Additionner** les trois angles connus.
3. **Soustraire** cette somme de $360^\circ$ : le résultat est le quatrième angle.
4. **Vérifier** que la somme des quatre angles redonne $360^\circ$ et que chaque angle est compris strictement entre $0^\circ$ et $180^\circ$ (pour un quadrilatère convexe).

---

## Exemple 1 — Application directe

**Énoncé :** Un quadrilatère $PQRS$ a pour angles $\hat P = 90^\circ$, $\hat Q = 100^\circ$ et $\hat R = 80^\circ$. Calculer $\hat S$.

**Résolution :**

$\hat P + \hat Q + \hat R = 90^\circ + 100^\circ + 80^\circ = 270^\circ$

$\hat S = 360^\circ - 270^\circ = 90^\circ$

**Vérification :** $90^\circ + 100^\circ + 80^\circ + 90^\circ = 360^\circ$. Les trois premiers angles étant compris entre $0^\circ$ et $180^\circ$, le quatrième est plausible.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Pour dessiner le plan d'un potager quadrangulaire, on a relevé trois angles : $95^\circ$, $110^\circ$ et $85^\circ$. Quel est le quatrième angle ?

**Résolution :**
- Modélisation : le potager est assimilé à un quadrilatère simple ; la somme des quatre angles vaut $360^\circ$.
- Somme des angles connus : $95^\circ + 110^\circ + 85^\circ = 290^\circ$.
- Quatrième angle : $360^\circ - 290^\circ = 70^\circ$.
- Vérification : $95^\circ + 110^\circ + 85^\circ + 70^\circ = 360^\circ$ ; un angle de $70^\circ$ est bien un angle aigu plausible pour un terrain régulier.

---

## Erreurs fréquentes

- **Utiliser $180^\circ$ au lieu de $360^\circ$** : la somme d'un quadrilatère vaut deux fois celle d'un triangle, pas la même.
- **Oublier la condition « quadrilatère simple »** : un quadrilatère croisé (« nœud papillon ») ne suit pas la règle avec des angles intérieurs ordinaires.
- **Additionner plus de trois angles connus par erreur** : il n'y a que quatre angles ; compter le même angle deux fois fausse la somme.
- **Confondre angle intérieur et angle extérieur** : les angles extérieurs d'un quadrilatère convexe ont une autre propriété (leur somme vaut aussi $360^\circ$, mais ils ne sont pas les intérieurs).
- **Annoncer un angle négatif ou supérieur à $180^\circ$** : signe d'une addition des trois connus erronée ; recompter avant de conclure.
- **Oublier que le découpage par la diagonale sert de preuve** : tracer la diagonale et additionner $180^\circ + 180^\circ$ est le meilleur moyen de justifier le $360^\circ$, et d'éviter de le confondre avec la somme d'un triangle.
- **Confondre quadrilatère et triangle dans une figure composée** : dans une figure mixte, bien repérer quels angles appartiennent à quel polygone avant d'utiliser $180^\circ$ ou $360^\circ$.
- **Additionner les angles intérieurs et extérieurs ensemble** : rester sur les quatre angles intérieurs ; un angle extérieur se calcule séparément par $180^\circ$ moins l'angle intérieur adjacent.

---

## À retenir

- Dans tout quadrilatère simple : $\hat A + \hat B + \hat C + \hat D = 360^\circ$.
- Origine : deux triangles découpés par une diagonale, $2 \times 180^\circ$.
- Application : trois angles connus suffisent pour trouver le quatrième.
- Quadrilatère croisé : la règle des $360^\circ$ ne s'applique pas aux angles intérieurs ordinaires.
- Contrôle d'un relevé : quatre angles correctement mesurés doivent redonner exactement $360^\circ$.
- Écriture : $\hat A + \hat B + \hat C + \hat D = 360^\circ$, toujours avec l'unité en degrés.
- Piège majeur : ne pas appliquer la règle des $180^\circ$ (triangles) à un quadrilatère.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Géométrie (Champ 1)
* **Type :** Propriété

> FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Angles d'un quadrilatère](https://fr.khanacademy.org) (rechercher « somme des angles d'un quadrilatère »)
* [Wikipédia — Quadrilatère](https://fr.wikipedia.org/wiki/Quadrilat%C3%A8re)
* [maths-et-tiques — Somme des angles d'un quadrilatère](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Somme des angles d'un triangle](sum-of-triangle-angles.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)
- [Propriétés des triangles](triangle-properties.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
