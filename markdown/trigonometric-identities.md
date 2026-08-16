# Identités trigonométriques

## Objectif d'apprentissage

Utiliser les identités trigonométriques fondamentales (relation fondamentale, définition de la tangente et identités qui en découlent) pour calculer une valeur trigonométrique connaissant une autre et pour transformer ou démontrer des égalités trigonométriques.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)
- [Définition de la tangente](tangent-definition.md)
- [Relation fondamentale de la trigonométrie](fundamental-trig-identity.md)
- [Théorème de Pythagore](pythagorean-theorem.md)

---

## En bref

Une identité trigonométrique est une égalité vraie pour toute valeur de la variable (là où les expressions sont définies). La plus importante est la relation fondamentale :

$$ \sin^2 x + \cos^2 x = 1 $$

Elle permet, par exemple, de déduire $\cos x$ à partir de $\sin x$, comme le ferait le théorème de Pythagore sur le cercle trigonométrique.

---

## Définition

### Identités fondamentales

> **Relation fondamentale :** pour tout réel $x$,
>
> $$ \sin^2 x + \cos^2 x = 1 $$

> **Définition de la tangente :** pour tout $x$ tel que $\cos x \neq 0$,
>
> $$ \tan x = \frac{\sin x}{\cos x} $$

**Identités qui en découlent :**
- $1 + \tan^2 x = \dfrac{1}{\cos^2 x}$ (en divisant la relation fondamentale par $\cos^2 x$, pour $\cos x \neq 0$) ;
- $\sin^2 x = 1 - \cos^2 x$ et $\cos^2 x = 1 - \sin^2 x$ ;
- parité : $\sin(-x) = -\sin x$, $\cos(-x) = \cos x$, $\tan(-x) = -\tan x$.

**Hypothèses :** la relation fondamentale vaut pour tout $x$ ; les formules contenant $\tan$ ou $\dfrac{1}{\cos^2 x}$ ne valent que si $\cos x \neq 0$, c'est-à-dire $x \neq \dfrac{\pi}{2} + k\pi$.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer une valeur à partir d'une autre** : connaissant $\sin x$, on obtient $\cos x$ et $\tan x$ sans calculatrice.
- **Simplifier des expressions** : $\sin^2 x + \cos^2 x = 1$ se substitue à bien des développements.
- **Démontrer des égalités** : on prouve qu'une expression trigonométrique est constante, nulle, ou égale à une autre.
- **Outil pour la suite** : les [formules d'addition](trig-addition-formulas.md) et la dérivation de $\tan$ reposent sur ces identités.

---

## Méthode

**1. Repérer quelle identité relier la donnée à l'inconnue** (relation fondamentale si on cherche sinus/cosinus, définition de la tangente pour le rapport).
**2. Remplacer** dans $\sin^2 x + \cos^2 x = 1$ la valeur connue.
**3. Résoudre et choisir le signe** en fonction du quadrant où se trouve l'angle (positif ou négatif).
**4. Pour une preuve d'identité** : transformer un membre jusqu'à obtenir l'autre, en remplaçant chaque $\tan$ par $\dfrac{\sin}{\cos}$ et en utilisant la relation fondamentale ; ne jamais diviser par une expression susceptible de s'annuler sans en discuter.

---

## Exemple 1 — Application directe

**Énoncé :** Sachant que $\sin x = \dfrac{3}{5}$ avec $x \in \left[0, \dfrac{\pi}{2}\right]$, calculer $\cos x$ et $\tan x$.

**Résolution :**
- Relation fondamentale : $\cos^2 x = 1 - \sin^2 x = 1 - \dfrac{9}{25} = \dfrac{16}{25}$.
- $x$ est aigu, donc $\cos x > 0$ : $\cos x = \sqrt{\dfrac{16}{25}} = \dfrac{4}{5}$.
- Tangente : $\tan x = \dfrac{\sin x}{\cos x} = \dfrac{3/5}{4/5} = \dfrac{3}{4}$.
- Vérification : $1 + \tan^2 x = 1 + \dfrac{9}{16} = \dfrac{25}{16} = \dfrac{1}{\cos^2 x}$, et la relation $\sin^2 x + \cos^2 x = \dfrac{9}{25} + \dfrac{16}{25} = 1$ est bien satisfaite.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Démontrer que l'expression $(\sin x + \cos x)^2 + (\sin x - \cos x)^2$ est constante pour tout réel $x$, et calculer sa valeur.

**Résolution :**
- Modélisation : on développe les deux carrés et on regroupe les termes en sinus et cosinus.
- Calculs : $(\sin x + \cos x)^2 = \sin^2 x + 2\sin x \cos x + \cos^2 x$ et $(\sin x - \cos x)^2 = \sin^2 x - 2\sin x \cos x + \cos^2 x$.
- Somme : $2\sin^2 x + 2\cos^2 x = 2(\sin^2 x + \cos^2 x) = 2$ par la relation fondamentale.
- Vérification : pour $x = \dfrac{\pi}{6}$, $(\frac12 + \frac{\sqrt3}{2})^2 + (\frac12 - \frac{\sqrt3}{2})^2 = \frac{1+2\sqrt3+3}{4} + \frac{1-2\sqrt3+3}{4} = \frac{8}{4} = 2$. L'expression vaut 2 pour tout $x$.

---

## Erreurs fréquentes

- **Confondre $\sin^2 x$ et $\sin(x^2)$** — $\sin^2 x$ désigne $(\sin x)^2$ ; il n'y a pas de règle directe pour $\sin(x^2)$.
- **Oublier le signe en extrayant une racine carrée** — $\cos x = \pm\sqrt{1-\sin^2 x}$ ; le signe dépend du quadrant.
- **Écrire $(\sin x + \cos x)^2 = \sin^2 x + \cos^2 x = 1$** — il manque le terme double $2\sin x \cos x$ (identité remarquable !).
- **Diviser par $\cos x$ sans vérifier $\cos x \neq 0$** — la formule de la tangente exige $x \neq \dfrac{\pi}{2} + k\pi$.
- **Appliquer $1 + \tan^2 x = \dfrac{1}{\cos^2 x}$ hors de son domaine** — elle n'a pas de sens quand $\cos x = 0$.

---

## À retenir

- **Relation fondamentale :** $\sin^2 x + \cos^2 x = 1$ pour tout $x$.
- **Tangente :** $\tan x = \dfrac{\sin x}{\cos x}$ et $1 + \tan^2 x = \dfrac{1}{\cos^2 x}$, si $\cos x \neq 0$.
- Piège majeur : le signe de $\sqrt{\ldots}$ dépend du quadrant, et la division par $\cos x$ est à justifier.
- Notion suivante : les formules d'addition s'appuient sur ces identités → [Formules d'addition trigonométrique](trig-addition-formulas.md).

---

## Référentiel officiel

* **UAA :** `5GUAA5`, `5SUAA5` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Trigonométrie
* **Type :** Identité

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique

À vérifier contre le programme d'orientation.

---

## Ressources complémentaires

- [Wikipédia — Identité trigonométrique](https://fr.wikipedia.org/wiki/Identité_trigonométrique)
- [Khan Academy fr — (rechercher « Identités trigonométriques »)](https://fr.khanacademy.org)
- [Maths-et-tiques — (rechercher « Trigonométrie »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Relation fondamentale de la trigonométrie](fundamental-trig-identity.md)
- [Formules d'addition trigonométrique](trig-addition-formulas.md)
- [Périodicité des fonctions trigonométriques](trig-periodicity.md)
- [Formule de l'aire d'un triangle avec le sinus](triangle-area-sine-formula.md)
- [Théorème de Pythagore](pythagorean-theorem.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
