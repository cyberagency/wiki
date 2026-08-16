# Dérivée et tangente

## Objectif d'apprentissage

Calculer le nombre dérivé $f'(a)$ d'une fonction en un point, écrire l'équation de la tangente au graphe en ce point et interpréter cette tangente comme la meilleure approximation affine locale de $f$ autour de $a$.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Nombre dérivé](derivative-number.md)
- [Limite d'une fonction](function-limit.md)
- [Continuité](continuity.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## En bref

Si $f$ est dérivable en $a$, le nombre dérivé $f'(a)$ est la pente de la tangente au graphe au point $(a, f(a))$. L'équation de cette tangente est

$$ y = f(a) + f'(a)\,(x - a) $$

La tangente est la droite qui « épouse » la courbe au voisinage de $a$ : les fonctions $f$ et sa tangente y ont la même valeur et la même pente.

---

## Définition

### Définition précise

Soit $f$ définie sur un intervalle ouvert contenant $a$.

> **Nombre dérivé :** $f$ est dérivable en $a$ si le taux de variation a une limite finie en $h \to 0$ :
>
> $$ f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h} $$

**Hypothèses :** $a$ intérieur au domaine de $f$ ; la limite ci-dessus existe et est finie.
**Conclusion :** il existe une unique droite non verticale passant par $(a, f(a))$ et de pente $f'(a)$ : la tangente, d'équation

$$ y = f(a) + f'(a)\,(x - a) $$

**Interprétation géométrique :** $f'(a)$ est la pente limite des sécantes reliant $(a, f(a))$ à $(a+h, f(a+h))$ lorsque $h$ tend vers 0.

---

## Pourquoi cette notion est-elle utile ?

- **Vitesse instantanée :** si $h(t)$ est une position, $h'(t)$ est la vitesse à l'instant $t$, utilisée en physique dès la 5e.
- **Approximation affine :** pour $x$ proche de $a$, on a $f(x) \approx f(a) + f'(a)(x-a)$ ; la tangente donne une valeur approchée rapide sans calculatrice.
- **Outillage :** elle est le point de départ des [règles de dérivation](differentiation-rules.md) et de l'étude des variations (signe de la dérivée).
- **Concret :** pente d'une route, inclinaison d'un toit, taux de croissance d'une grandeur à un instant donné.

---

## Méthode

**1. Vérifier la dérivabilité en $a$** : calculer la limite du taux de variation $\dfrac{f(a+h)-f(a)}{h}$ et vérifier qu'elle est finie (une fonction doit être continue en $a$, sinon elle n'est pas dérivable).
**2. Calculer $f'(a)$** (par la définition, puis par les règles de dérivation une fois celles-ci connues).
**3. Calculer $f(a)$**, l'ordonnée du point de contact.
**4. Écrire la tangente** : $y = f(a) + f'(a)(x - a)$, puis éventuellement simplifier sous la forme $y = mx + p$.
**5. Vérifier** que le point $(a, f(a))$ vérifie bien cette équation (en remplaçant $x$ par $a$).

---

## Exemple 1 — Application directe

**Énoncé :** Déterminer l'équation de la tangente au graphe de $f(x) = x^2$ au point d'abscisse $a = 3$.

**Résolution :**
- $f(3) = 3^2 = 9$.
- Taux de variation : $\dfrac{f(3+h) - f(3)}{h} = \dfrac{(3+h)^2 - 9}{h} = \dfrac{9 + 6h + h^2 - 9}{h} = 6 + h$, qui tend vers $6$ quand $h \to 0$. Donc $f'(3) = 6$.
- Tangente : $y = 9 + 6(x - 3) = 9 + 6x - 18 = 6x - 9$.

La tangente en $(3, 9)$ a pour équation $y = 6x - 9$.

**Vérification :** le point de contact $(3, 9)$ vérifie $y = 6 \cdot 3 - 9 = 9$. Un point proche $x = 3{,}1$ : la tangente donne $y = 6 \cdot 3{,}1 - 9 = 9{,}6$, alors que $f(3{,}1) = 9{,}61$ : écart de $0{,}01$, la tangente colle à la courbe.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une balle lancée verticalement a pour hauteur $h(t) = -5t^2 + 20t$ (en mètres, $t \ge 0$ en secondes). Calculer la vitesse à l'instant $t = 1$ s et écrire l'équation de la tangente à la trajectoire à cet instant.

**Résolution :**
- Modélisation : la vitesse instantanée est $h'(1)$, la pente de la tangente au graphe de $h$ en $t=1$.
- Calculs : $h'(t) = -10t + 20$, donc $h'(1) = -10 + 20 = 10$ m/s. $h(1) = -5 + 20 = 15$ m.
- Tangente : $y = 15 + 10(t - 1) = 10t + 5$.
- Vérification : en $t = 1$, $y = 10 \cdot 1 + 5 = 15 = h(1)$. En $t = 1{,}1$ s, la tangente prédit $y = 16$ m, et $h(1{,}1) = -5 \cdot 1{,}21 + 22 = 15{,}95$ m : approximation satisfaisante.

La balle monte donc à $10$ m/s à la fin de la première seconde.

---

## Erreurs fréquentes

- **Oublier $f(a)$ dans l'équation de la tangente** — $y = f'(a)(x-a)$ passe par l'origine, pas par $(a, f(a))$.
- **Confondre $f'(a)$ et $f(a)$** — le nombre dérivé est une pente, pas une ordonnée.
- **Diviser par $h$ sans simplifier le taux de variation** — il faut développer puis factoriser $h$ avant de passer à la limite.
- **Croire que tangente horizontale signifie $f(a) = 0$** — elle signifie $f'(a) = 0$.
- **Interpréter la tangente comme valeur exacte partout** — elle n'est une bonne approximation qu'au voisinage de $a$.

---

## À retenir

- **Équation de la tangente :** $y = f(a) + f'(a)(x - a)$.
- **Définition :** $f'(a) = \lim_{h \to 0} \dfrac{f(a+h) - f(a)}{h}$, à condition que la limite existe et soit finie.
- Piège majeur : ne pas oublier le terme $f(a)$ ; ne pas confondre pente et ordonnée.
- Notion suivante : pour dériver sans repasser par la limite → [Règles de dérivation](differentiation-rules.md).

---

## Référentiel officiel

* **UAA :** `5GUAA4`, `5SUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Analyse
* **Type :** Concept

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique

À vérifier contre le programme d'orientation.

---

## Ressources complémentaires

- [Wikipédia — Dérivée](https://fr.wikipedia.org/wiki/Dérivée)
- [Wikipédia — Tangente (géométrie)](https://fr.wikipedia.org/wiki/Tangente_(géométrie))
- [Khan Academy fr — (rechercher « Dérivée et tangente »)](https://fr.khanacademy.org)
- [Maths-et-tiques — (rechercher « Tangente »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Nombre dérivé](derivative-number.md)
- [Continuité](continuity.md)
- [Règles de dérivation](differentiation-rules.md)
- [Fonction du premier degré](linear-function.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
