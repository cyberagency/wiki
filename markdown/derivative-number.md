# Nombre dérivé

## Objectif d'apprentissage

Définir le nombre dérivé d'une fonction en un point comme limite du taux d'accroissement, le calculer sur des exemples simples (polynômes, fonctions de référence) et interpréter sa signification géométrique (pente de la tangente) et physique (vitesse instantanée).

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Limite d'une fonction](function-limit.md)
- [Fonction du premier degré](linear-function.md)

---

## En bref

Le nombre dérivé $f'(a)$ mesure la **vitesse de variation instantanée** de la fonction $f$ au point $a$ : c'est la pente de la tangente à la courbe en ce point. On le calcule comme limite du taux d'accroissement quand l'intervalle tend vers 0.

---

## Définition

### Définition précise

Soit $f$ une fonction définie au voisinage de $a$.

**Hypothèses :** la limite suivante existe et est finie.

**Définition :**
$$f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}$$

Le quotient $\dfrac{f(a+h) - f(a)}{h}$ est le **taux d'accroissement** de $f$ entre $a$ et $a+h$ : il mesure la pente de la droite $(M_0M)$ où $M_0(a; f(a))$ et $M(a+h; f(a+h))$.

**Conclusion :** $f'(a)$ est la pente de la tangente à la courbe de $f$ au point d'abscisse $a$. La tangente a pour équation
$$y = f(a) + f'(a)(x - a)$$

**Preuve (idée) :** lorsque $h \to 0$, le point $M$ se rapproche de $M_0$ et la droite sécante $(M_0M)$ « tend » vers la tangente en $M_0$ ; sa pente tend donc vers celle de la tangente.

---

## Pourquoi cette notion est-elle utile ?

- **Mesurer une variation instantanée** : vitesse d'un mobile, vitesse de réaction chimique, taux de croissance d'une population — tout ce qui « bouge » se décrit par un nombre dérivé.
- **Fonder l'analyse locale** : la tangente approche la courbe au voisinage d'un point (linéarisation), ce qui permet de prévoir le comportement d'une fonction très près d'un point.
- **Ouvrir la porte à la dérivation** : le nombre dérivé est le point de départ de la fonction dérivée, puis des règles de dérivation et de l'étude de fonctions.
- **Articuler le programme de 5e** : il relie la notion de limite (5e) aux applications de l'analyse (tangentes, extrema, problèmes d'optimisation).

---

## Méthode

**1. Écrire le taux d'accroissement** $\dfrac{f(a+h) - f(a)}{h}$.

**2. Développer et simplifier** : après développement, le numérateur contient un facteur $h$ ; on simplifie par $h$ (valable pour $h \neq 0$).

**3. Prendre la limite $h \to 0$** : on substitue $h = 0$ dans l'expression simplifiée.

**4. Interpréter** le résultat : pente de la tangente, ou vitesse instantanée, selon le contexte.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer le nombre dérivé de $f(x) = x^2$ au point $a = 3$.

**Résolution :**
1. Taux d'accroissement :
   $$\frac{f(3+h) - f(3)}{h} = \frac{(3+h)^2 - 3^2}{h} = \frac{9 + 6h + h^2 - 9}{h} = \frac{6h + h^2}{h}$$
2. On simplifie par $h$ (pour $h \neq 0$) :
   $$\frac{6h + h^2}{h} = 6 + h$$
3. Limite quand $h \to 0$ :
   $$f'(3) = \lim_{h \to 0} (6 + h) = 6$$

**Vérification :** la tangente à la parabole $y = x^2$ en $x = 3$ doit avoir pour équation $y = f(3) + 6(x-3) = 9 + 6x - 18 = 6x - 9$. Elle touche bien la parabole en $(3;9)$ avec une pente 6, cohérente avec une parabole de plus en plus raide quand $x$ augmente.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une balle tombe en chute libre ; sa distance parcourue au temps $t$ (en secondes) vaut $d(t) = 5t^2$ mètres. Calculer sa vitesse instantanée à l'instant $t = 2$ s.

**Résolution :**
- Modélisation : la vitesse instantanée est le nombre dérivé $d'(2)$.
- Taux d'accroissement entre $2$ et $2+h$ :
  $$d(2+h) - d(2) = 5(2+h)^2 - 5 \times 4 = 5(4 + 4h + h^2) - 20 = 20 + 20h + 5h^2 - 20 = 20h + 5h^2$$
  $$\frac{d(2+h) - d(2)}{h} = \frac{20h + 5h^2}{h} = 20 + 5h$$
- Limite quand $h \to 0$ : $d'(2) = 20$ m/s.
- Vérification : pour une chute libre, la vitesse est $v(t) = g\,t$ avec $g = 10$ m/s² ; $v(2) = 20$ m/s. Le résultat coïncide avec le modèle physique.

**Conclusion :** la balle tombe à 20 m/s à l'instant $t = 2$ s.

---

## Erreurs fréquentes

- **Oublier le quotient** : confondre « la fonction augmente » avec le nombre dérivé. $f'(a)$ n'est pas $f(a+h)-f(a)$ mais la limite de ce **rapport** à $h$.
- **Substituer $h=0$ trop tôt** : écrire $\dfrac{f(a+0)-f(a)}{0}$ n'a pas de sens (division par zéro). Il faut d'abord simplifier, puis prendre la limite.
- **Simplifier une seule fois sur deux** : dans $\dfrac{6h + h^2}{h}$, oublier que $h^2/h = h$ donne un calcul faux.
- **Confondre nombre dérivé et fonction dérivée** : $f'(a)$ est un **nombre** (la pente en un point précis) ; la fonction qui associe à $x$ le nombre dérivé en $x$ est la **dérivée** $f'$, étudiée dans la leçon suivante.
- **Oublier les hypothèses** : si la limite n'existe pas ou est infinie (angle, tangente verticale, point anguleux), la fonction n'est pas dérivable en ce point.

---

## À retenir

- $f'(a) = \lim_{h\to 0} \dfrac{f(a+h) - f(a)}{h}$ (si la limite existe et est finie).
- Interprétation géométrique : pente de la tangente en $(a; f(a))$.
- Interprétation physique : vitesse de variation instantanée.
- Tangente : $y = f(a) + f'(a)(x-a)$.
- Méthode : taux d'accroissement → simplification → limite.

---

## Référentiel officiel

* **UAA :** `5GUAA4`, `5SUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Analyse
* **Type :** Concept

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Nombre dérivé](https://fr.wikipedia.org/wiki/D%C3%A9riv%C3%A9e)
* [Khan Academy — Dérivées](https://fr.khanacademy.org/math/analyse) (rechercher « nombre dérivé »)
* [Maths et tiques — Nombre dérivé](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Dérivée et tangente](derivative-and-tangent.md)
- [Règles de dérivation](differentiation-rules.md)
- [Limite d'une fonction](function-limit.md)
- [Fonction du premier degré](linear-function.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
