# Formule de Newton-Leibniz

## Objectif d'apprentissage

Calculer une intégrale définie à l'aide d'une primitive via la formule de Newton-Leibniz $\int_a^b f(x)\,dx = F(b)-F(a)$, et l'appliquer à des problèmes de grandeurs cumulées.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Intégrale définie](definite-integral.md)
- [Règles de dérivation](differentiation-rules.md)
- [Nombre dérivé](derivative-number.md)

---

## En bref

Calculer une intégrale définie par sa définition (limite de sommes) est souvent très long. La formule de Newton-Leibniz ramène ce calcul à une simple différence de valeurs d'une primitive : $F(b)-F(a)$, où $F'=f$. C'est le passage de la « limite » au « calcul ».

---

## Définition

### Définition précise

Soit $f$ continue sur $[a,b]$ et $F$ une primitive de $f$ sur $[a,b]$ (c'est-à-dire $F'=f$).

> **Formule de Newton-Leibniz :**
>
> $$ \int_a^b f(x)\,dx = F(b) - F(a) $$

**Hypothèses :** $f$ continue sur $[a,b]$ ; $F$ dérivable sur $[a,b]$ avec $F'=f$.
**Conclusion :** l'intégrale définie ne dépend que de la primitive aux bornes, et le choix de la primitive n'a pas d'importance (deux primitives diffèrent d'une constante qui s'annule dans $F(b)-F(a)$).
**Preuve (idée) :** on compare deux primitives de $f$ sur chaque sous-intervalle de la somme de Riemann ; par le théorème des accroissements finis, $F(x_k)-F(x_{k-1})=f(c_k)\Delta x$, et en sommant tout se télescope.

---

## Pourquoi cette notion est-elle utile ?

- Elle transforme un calcul de limite en une différence de valeurs, accessible avec une table de primitives.
- Elle rend utilisable l'[Intégrale définie](definite-integral.md) dans tous les chapitres suivants (aires, distances, valeurs moyennes).
- Elle justifie que dérivation et intégration sont des opérations inverses, au cœur du [Théorème fondamental de l'analyse](fundamental-theorem-of-calculus.md).
- Elle donne la valeur moyenne d'une fonction sur $[a,b]$ : $\dfrac{1}{b-a}\int_a^b f(x)\,dx$.
- En FWB, elle est l'outil final de calcul du programme d'analyse de 6e.

---

## Méthode

1. **Trouver** une primitive $F$ de $f$ sur $[a,b]$ en inversant les [Règles de dérivation](differentiation-rules.md).
2. **Vérifier** que $F'=f$ en dérivant mentalement.
3. **Évaluer** $F(b)$ et $F(a)$, en notant $F(b)-F(a)$ avec la notation $\left[F(x)\right]_a^b$.
4. **Simplifier** le résultat (fractions, racines).
5. **Vérifier** l'ordre de grandeur et le signe : intégrale d'une fonction positive sur $[a,b]$ avec $a<b$ doit être positive.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer $\int_1^3 x^2\,dx$.

**Résolution :**

Une primitive de $x^2$ est $F(x)=\dfrac{x^3}{3}$.

$$ \int_1^3 x^2\,dx = \left[\frac{x^3}{3}\right]_1^3 = \frac{27}{3} - \frac{1}{3} = \frac{26}{3} $$

**Vérification :** $F'(x)=\frac{1}{3}\cdot 3x^2=x^2$ ✓. Ordre de grandeur : $f(x)=x^2$ vaut de $1$ à $9$ sur $[1,3]$, une aire d'environ $\frac{26}{3}\approx 8{,}67$ est plausible.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une balle a une vitesse $v(t)=t^2+1$ (m/s). Quelle distance parcourt-elle entre $t=0$ et $t=2$ secondes ?

**Résolution :**

- Modélisation : distance $=\int_0^2 (t^2+1)\,dt$.
- Calculs : une primitive de $t^2+1$ est $F(t)=\dfrac{t^3}{3}+t$.
  $\int_0^2 (t^2+1)\,dt = \left[\frac{t^3}{3}+t\right]_0^2 = \frac{8}{3}+2 = \frac{14}{3}\approx 4{,}67$ m.
- Vérification : $F'(t)=t^2+1=v(t)$ ✓. Vitesse de $1$ à $5$ m/s sur 2 secondes : une distance de 4,67 m est cohérente.

---

## Erreurs fréquentes

- **Écrire $F(a)-F(b)$** : l'ordre est $F(\text{borne supérieure})-F(\text{borne inférieure})$.
- **Oublier de soustraire $F(a)$** : $\int_a^b f = F(b)-F(a)$, pas $F(b)$.
- **Confondre primitive et intégrale** : la primitive est une fonction, l'intégrale définie un nombre.
- **Négliger la constante** dans une primitive intermédiaire : elle disparaît dans $F(b)-F(a)$, mais pas dans un calcul isolé de primitive.
- **Utiliser la formule hors de l'hypothèse de continuité** : $f$ doit être continue sur $[a,b]$.
- **Croire que $F(b)-F(a)$ est toujours l'aire** : si $f$ est négative sur une partie de $[a,b]$, l'intégrale tient compte des signes ; l'aire totale demande des valeurs absolues.

---

## À retenir

- $\int_a^b f(x)\,dx = F(b)-F(a)$, avec $F'=f$.
- Toute primitive convient ; la constante s'annule dans la différence.
- $F(b)-F(a)$ s'écrit $\left[F(x)\right]_a^b$.
- La formule est le pont entre intégrale (aire) et dérivation ; elle découle du [Théorème fondamental de l'analyse](fundamental-theorem-of-calculus.md) et se combine avec [Linéarité de l'intégrale](linearity-of-integral.md).
- Connaître les primitives usuelles : puissances, $\sin$, $\cos$, $e^x$, $\dfrac1x$.

---

## Référentiel officiel

* **UAA :** `6GUAA3`, `6SUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Analyse
* **Type :** Théorème

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Théorème fondamental de l'analyse](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_fondamental_de_l%27analyse)
- [Wikipédia — Primitive](https://fr.wikipedia.org/wiki/Primitive)
- [Khan Academy — Calcul intégral](https://fr.khanacademy.org) (rechercher « théorème fondamental de l'analyse »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « intégrale et primitive »)

---

## Liens avec d'autres notions

- [Intégrale définie](definite-integral.md)
- [Théorème fondamental de l'analyse](fundamental-theorem-of-calculus.md)
- [Linéarité de l'intégrale](linearity-of-integral.md)
- [Règles de dérivation](differentiation-rules.md)
- [Nombre dérivé](derivative-number.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
