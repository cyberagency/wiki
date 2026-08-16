# Nombres irrationnels

## Objectif d'apprentissage

Reconnaître et classer les nombres irrationnels parmi les nombres réels, produire des exemples comme $\sqrt{2}$ et $\pi$, justifier pourquoi leur écriture décimale ne se termine jamais, et montrer qu'un nombre n'est pas rationnel par un raisonnement par l'absurde.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés des racines carrées](square-root-properties.md)
- [Théorème de Pythagore](pythagorean-theorem.md)
- [Propriétés des puissances](power-properties.md)

---

## En bref

Un nombre irrationnel est un nombre réel qui ne peut pas s'écrire comme fraction de deux entiers. Son écriture décimale est infinie et ne se répète jamais : $\sqrt{2} \approx 1{,}41421356\ldots$, $\pi \approx 3{,}14159\ldots$. La droite des nombres est ainsi complétée : sans les irrationnels, des longueurs pourtant simples comme la diagonale d'un carré de côté 1 n'auraient pas de mesure exacte.

---

## Définition

### Définition précise

**Nombre rationnel :** un nombre réel qui peut s'écrire sous la forme $\dfrac{p}{q}$, avec $p \in \mathbb{Z}$ et $q \in \mathbb{N}_0$.

**Nombre irrationnel :** un nombre réel qui n'est pas rationnel, c'est-à-dire qui ne peut pas s'écrire comme fraction de deux entiers.

**Caractérisation par l'écriture décimale :**
- l'écriture décimale est **finie** ou **infinie périodique** $\iff$ le nombre est rationnel ;
- l'écriture décimale est **infinie non périodique** $\iff$ le nombre est irrationnel.

**Exemples de repère :** $\sqrt{2}$, $\sqrt{3}$, $\pi$ sont irrationnels ; $\dfrac{3}{4} = 0{,}75$, $\sqrt{25} = 5$, $\dfrac{1}{3} = 0{,}333\ldots$ sont rationnels.

**Preuve (idée) de l'irrationalité de $\sqrt{2}$ :** supposons $\sqrt{2} = \dfrac{p}{q}$ avec la fraction irréductible. Alors $p^2 = 2q^2$, donc $p^2$ est pair, d'où $p$ pair : $p = 2k$. On obtient $4k^2 = 2q^2$, donc $q^2 = 2k^2$ et $q$ pair. $p$ et $q$ seraient tous deux pairs, ce qui contredit l'irréductibilité de la fraction. L'hypothèse de départ est fausse : $\sqrt{2}$ est irrationnel.

---

## Pourquoi cette notion est-elle utile ?

- **Mesurer des longueurs simples** : la diagonale d'un carré de côté 1 vaut $\sqrt{2}$, celle d'un carré de côté 12 vaut $12\sqrt{2}$ ; ces valeurs exactes ne s'écrivent pas en fraction.
- **Faire des calculs exacts** : on garde $\sqrt{2}$ sous forme de racine pour la précision, et on ne passe à une valeur approchée qu'en fin de calcul.
- **Comprendre l'ensemble des réels** : les rationnels et les irrationnels se partagent la droite des nombres ; c'est le socle des nombres réels utilisé ensuite en trigonométrie ($\pi$) et en analyse.
- **Modéliser le monde réel** : un cercle, une période ou une roue font intervenir $\pi$, irrationnel ; toute mesure concrète n'est donc qu'une approximation d'une valeur parfois irrationnelle.

---

## Méthode

**1. Tenter l'écriture $\dfrac{p}{q}$** : un entier, une fraction, un nombre décimal fini ou une décimale infinie périodique sont rationnels.

**2. Reconnaître les carrés parfaits** : $\sqrt{4}=2$, $\sqrt{25}=5$ : rationnels. Une racine carrée d'un entier qui n'est pas un carré parfait ($\sqrt{2}$, $\sqrt{7}$, $\sqrt{10}$) est irrationnelle.

**3. Repérer les constantes célèbres** : $\pi$, et les autres nombres « remarquables », sont irrationnels.

**4. Pour prouver qu'un nombre est irrationnel** : raisonner par l'absurde — supposer qu'il est rationnel, écrire la fraction irréductible, puis aboutir à une contradiction.

**5. Interpréter les valeurs de la calculatrice** : l'affichage arrondi (ex. $1{,}414213562$) n'est pas la valeur exacte.

---

## Exemple 1 — Application directe

**Énoncé :** Parmi les nombres suivants, lesquels sont rationnels, lesquels sont irrationnels : $\dfrac{3}{4}$ ; $\sqrt{4}$ ; $\sqrt{2}$ ; $1{,}5$ ; $\pi$ ?

**Résolution :**
- $\dfrac{3}{4}$ : fraction d'entiers, donc rationnel.
- $\sqrt{4} = 2 = \dfrac{2}{1}$ : carré parfait, rationnel.
- $\sqrt{2}$ : 2 n'est pas un carré parfait, donc $\sqrt{2}$ est irrationnel.
- $1{,}5 = \dfrac{3}{2}$ : décimal fini, donc rationnel.
- $\pi \approx 3{,}14159265\ldots$ : écriture décimale infinie non périodique, donc irrationnel.

**Vérification :** $\sqrt{4}$ vaut bien $2$ (et non $4$ ou $-2$), $1{,}5$ s'écrit en fraction irréductible $\frac{3}{2}$ : le classement est correct. Seuls $\sqrt{2}$ et $\pi$ sont irrationnels.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un bassin carré de $12$ m de côté doit être entouré d'une clôture selon sa diagonale. Calculer la longueur exacte de cette diagonale, puis donner une valeur approchée au centimètre près. Pourquoi la valeur exacte ne peut-elle pas être affichée par une calculatrice ?

**Résolution :**
- Modélisation : la diagonale $d$ est l'hypoténuse d'un triangle rectangle dont les cathètes mesurent $12$ m. Par Pythagore : $d^2 = 12^2 + 12^2 = 144 + 144 = 288$.
- Calculs : $d = \sqrt{288} = \sqrt{144 \times 2} = 12\sqrt{2}$ m, valeur exacte.
  $$12\sqrt{2} \approx 12 \times 1{,}41421356\ldots \approx 16{,}97\ \text{m}$$
- Vérification : $(12\sqrt{2})^2 = 144 \times 2 = 288 = 12^2 + 12^2$ ✓. La valeur $16{,}97$ m est légèrement inférieure à $17$ m, cohérent car la diagonale est comprise entre le côté ($12$ m) et le double du côté ($24$ m).

**Conclusion :** la diagonale mesure exactement $12\sqrt{2}$ m $\approx 16{,}97$ m. La calculatrice n'affiche que des décimales arrondies : $12\sqrt{2}$ est irrationnel (si $12\sqrt{2}$ était rationnel, $\sqrt{2}$ le serait aussi), donc son écriture décimale ne s'arrête jamais et ne peut être rendue exacte.

---

## Erreurs fréquentes

- **Croire qu'un nombre « avec beaucoup de décimales » est irrationnel** : $0{,}5 = \frac12$ est rationnel ; l'irrationalité vient de l'absence de toute périodicité, pas du nombre de chiffres.
- **Confondre racine de carré parfait et racine d'un entier quelconque** : $\sqrt{9}=3$ (rationnel) mais $\sqrt{10}$ (irrationnel) ; vérifier systématiquement si le radicande est un carré parfait.
- **Écrire $\pi = 3{,}14$** : $3{,}14$ est une approximation de $\pi$, pas $\pi$ lui-même ; $\pi \approx 3{,}14$.
- **Croire que « réel » signifie « avec une écriture décimale finie »** : tous les décimaux finis sont réels, mais il existe des réels (irrationnels) dont l'écriture est infinie non périodique.
- **Confondre arrondi de calculatrice et valeur exacte** : $1{,}414213562$ n'est qu'une approximation de $\sqrt{2}$.

---

## À retenir

- Un nombre est irrationnel s'il ne s'écrit pas $\dfrac{p}{q}$ avec $p, q$ entiers : écriture décimale infinie non périodique.
- Rationnels : entiers, fractions, décimaux finis, décimaux périodiques, racines de carrés parfaits.
- Irrationnels : racines d'entiers non carrés parfaits ($\sqrt{2}$, $\sqrt{3}$), $\pi$.
- $\sqrt{a}$ est irrationnel si $a$ est un entier qui n'est pas un carré parfait.
- La démonstration de l'irrationalité de $\sqrt{2}$ par l'absurde est un modèle de raisonnement.
- Les réels = rationnels $\cup$ irrationnels.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Arithmétique (Champ 3)
* **Type :** Concept

> FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Nombre irrationnel](https://fr.wikipedia.org/wiki/Nombre_irrationnel)
* [Khan Academy — Les nombres réels](https://fr.khanacademy.org/math/algebra) (rechercher « nombres irrationnels »)
* [Maths et tiques — Les nombres et leurs écritures](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Propriétés des racines carrées](square-root-properties.md)
- [Théorème de Pythagore](pythagorean-theorem.md)
- [Propriétés des puissances](power-properties.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
