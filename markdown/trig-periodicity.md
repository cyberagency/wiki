# Périodicité des fonctions trigonométriques

## Objectif d'apprentissage

Définir une fonction périodique, établir que $\sin$ et $\cos$ sont $2\pi$-périodiques, $\tan$ est $\pi$-périodique, et utiliser cette périodicité pour simplifier des calculs, résoudre des équations et modéliser des phénomènes.

---

## Prérequis

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)
- [Propriétés des fonctions de référence](reference-functions.md)
- [Limite d'une fonction](function-limit.md)

---

## En bref

Une fonction $f$ est $T$-périodique si $f(x+T)=f(x)$ pour tout $x$ du domaine. Pour $k\in\mathbb Z$ : $\sin(x+2k\pi)=\sin x$, $\cos(x+2k\pi)=\cos x$, $\tan(x+k\pi)=\tan x$ (là où $\tan$ est définie).

---

## Définition

### Définition précise

**Fonction périodique :** Soit $f$ définie sur $D$, $T>0$. $f$ est $T$-périodique si :
1. Pour tout $x\in D$, $x+T \in D$ et $x-T \in D$,
2. $f(x+T)=f(x)$ pour tout $x\in D$.

La plus petite telle $T>0$, si elle existe, s'appelle **période fondamentale**.

**Cas trigonométrique :**

Sur le cercle trigonométrique, ajouter $2\pi$ revient au même point.

$$ \sin(x+2k\pi)=\sin x, \quad \cos(x+2k\pi)=\cos x, \quad \forall x\in\mathbb R, \forall k\in\mathbb Z $$

$$ \tan(x+k\pi)=\tan x, \quad \forall x\neq \frac{\pi}{2}+k\pi $$

Période fondamentale : $2\pi$ pour $\sin$ et $\cos$, $\pi$ pour $\tan$.

**Interprétation graphique :** Le graphe se répète par translation horizontale de vecteur $(T,0)$.

---

## Pourquoi cette notion est-elle utile ?

- **Calcul :** ramener $\sin(\frac{13\pi}{2})$ à $\sin(\frac{\pi}{2})$.
- **Modélisation :** phénomènes cycliques (marées, son, courant alternatif, saisons) ont un modèle $A\sin(\omega t+\phi)$.
- **Équations :** $\sin x = \frac12$ a une infinité de solutions : $x = \frac{\pi}{6}+2k\pi$ ou $\frac{5\pi}{6}+2k\pi$.
- **Analyse :** pour étudier $\sin$ sur $\mathbb R$, il suffit de l'étudier sur $[0,2\pi]$ puis de translater.

---

## Méthode

**1. Vérifier la périodicité annoncée :**
Montrer $f(x+T)-f(x)=0$ en utilisant le cercle ou les formules d'addition : $\sin(x+2\pi)=\sin x\cos 2\pi+\cos x\sin 2\pi = \sin x$.

**2. Réduire un angle :**
Pour $\sin\left(\frac{17\pi}{3}\right)$, on écrit $\frac{17\pi}{3}=\frac{12\pi+5\pi}{3}=4\pi+\frac{5\pi}{3}=2\times 2\pi+\frac{5\pi}{3}$, donc $\sin\left(\frac{17\pi}{3}\right)=\sin\left(\frac{5\pi}{3}\right)=-\frac{\sqrt{3}}{2}$.

Algorithme : division euclidienne de l'angle par $2\pi$ (ou $\pi$ pour $\tan$).

**3. Résoudre :**
$\sin x = a$ avec $|a|\le1$ → $x_0 = \arcsin a$, solutions $x_0+2k\pi$ et $\pi-x_0+2k\pi$.

---

### Exemple 1 — Réduction

Calculer $\cos(\frac{9\pi}{4})$.

$\frac{9\pi}{4}=2\pi+\frac{\pi}{4}$ car $\frac{8\pi}{4}=2\pi$.

Donc $\cos(9\pi/4)=\cos(\pi/4)=\frac{\sqrt2}{2}$.

Vérification : le point $9\pi/4$ est à $\pi/4$ après deux tours complets, même abscisse sur le cercle.

---

### Exemple 2 — Équation avec périodicité

Résoudre dans $[0,4\pi]$ : $\sin x = \frac{\sqrt3}{2}$.

Solutions principales dans $[0,2\pi]$ : $x_1=\pi/3$, $x_2=2\pi/3$.

Par $2\pi$-périodicité, ajouter $2\pi$ :

- $x_1+2\pi = 7\pi/3 \in [0,4\pi]$
- $x_2+2\pi = 8\pi/3 \in [0,4\pi]$

Donc 4 solutions : $\{\pi/3, 2\pi/3, 7\pi/3, 8\pi/3\}$.

Sans la périodicité, on en oublierait deux.

---

### Erreurs fréquentes

- **Croire que $\pi$ est période de $\sin$** : $\sin(x+\pi)=-\sin x \neq \sin x$.
- **Appliquer $\tan(x+2\pi)=\tan x$ en oubliant que $\pi$ suffit** : surcharge de calcul.
- **Oublier le domaine de $\tan$** : $\tan$ non définie en $\pi/2 + k\pi$, la périodicité ne crée pas de valeur où il n'y en a pas.
- **Confondre période et amplitude** : $2\pi$ déplace horizontalement, pas verticalement.
- **Mauvaise réduction** : $\sin(3\pi/2 + 2\pi)=\sin(3\pi/2)=-1$, pas $1$.

---

### À retenir

- Définition : $f$ $T$-périodique ⇔ $f(x+T)=f(x)$.
- $\sin$, $\cos$ : $2\pi$-périodiques, période fondamentale $2\pi$.
- $\tan$ : $\pi$-périodique.
- Utilité : ramener tout réel dans $[0,2\pi[$ ou $[-\pi,\pi[$ pour calculer.
- Graphiquement : translation horizontale répétée.

---

## Référentiel officiel

* **UAA :** `5GUAA5`, `5SUAA5` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Trigonométrie
* **Type :** Propriété

> FWB : Programme 5GUAA5

Aucune affirmation CEB/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Périodicité des fonctions trigonométriques](https://fr.khanacademy.org)
* [Wikipédia — Périodicité des fonctions trigonométriques](https://fr.wikipedia.org/wiki/Périodicité_des_fonctions_trigonométriques)
* [CEB](https://www.enseignement.be/epreuves-ceb-versions-standards)
* [CE1D](https://www.enseignement.be/epreuves-ce1d-mathematiques-standard)
* [CESS](https://www.enseignement.be/cess)

---

## Liens avec d'autres notions

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)
- [Identités trigonométriques](trigonometric-identities.md)
- [Formules d'addition trigonométrique](trig-addition-formulas.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
