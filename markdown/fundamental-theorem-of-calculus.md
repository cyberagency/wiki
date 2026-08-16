# Théorème fondamental de l'analyse

## Objectif d'apprentissage

Énoncer et utiliser le théorème fondamental de l'analyse : la fonction d'accumulation $F(x)=\int_a^x f(t)\,dt$ est une primitive de $f$, et en déduire que dérivation et intégration sont des opérations réciproques pour calculer dérivées et intégrales.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Intégrale définie](definite-integral.md)
- [Nombre dérivé](derivative-number.md)
- [Continuité](continuity.md)

---

## En bref

Le théorème fondamental de l'analyse est le pont central du calcul intégral : dériver une fonction d'accumulation $\int_a^x f(t)\,dt$ redonne $f$. L'intégration « défait » la dérivation et inversement. C'est la raison profonde de la [Formule de Newton-Leibniz](newton-leibniz-formula.md).

---

## Définition

### Définition précise

Soit $f$ continue sur un intervalle $I$ et $a\in I$. Pour $x\in I$, on définit la fonction d'accumulation

$$ F(x) = \int_a^x f(t)\,dt $$

 **Théorème fondamental de l'analyse (première partie) :**

 $F$ est dérivable sur $I$ et $F'(x)=f(x)$ pour tout $x\in I$.

 **Deuxième partie (corollaire) :**

 Si $F$ est une primitive de $f$ sur $[a,b]$ ($F'=f$), alors

 $$ \int_a^b f(x)\,dx = F(b)-F(a) $$

**Hypothèses :** $f$ continue sur $I$ (la continuité garantit l'existence de l'intégrale et la dérivabilité de $F$).
**Conclusion :** $x\mapsto \int_a^x f(t)\,dt$ est une primitive explicite de $f$, même quand on ne sait pas la calculer autrement.
**Preuve (idée) :** pour $h\to 0$, $\dfrac{F(x+h)-F(x)}{h} = \dfrac{1}{h}\int_x^{x+h} f(t)\,dt$ ; par continuité, la moyenne de $f$ sur $[x,x+h]$ tend vers $f(x)$.

---

## Pourquoi cette notion est-elle utile ?

- Elle justifie que l'[Intégrale définie](definite-integral.md) et la dérivation sont deux faces d'une même médaille.
- Elle donne la dérivée de fonctions définies par une intégrale, par exemple $x\mapsto\int_0^x \sin(t^2)\,dt$, sans primitive explicite.
- Elle fonde la [Formule de Newton-Leibniz](newton-leibniz-formula.md), qui rend le calcul des intégrales praticable.
- En FWB, elle couronne la progression : limite (5e) → dérivation (5e) → intégration (6e).

---

## Méthode

1. **Reconnaître** une fonction d'accumulation $F(x)=\int_a^x f(t)\,dt$ et repérer sa borne supérieure variable.
2. **Appliquer** $F'(x)=f(x)$ si la borne supérieure est $x$ directement.
3. **Utiliser la règle de la chaîne** si la borne supérieure est $u(x)$ : $\dfrac{d}{dx}\int_a^{u(x)} f(t)\,dt = f(u(x))\,u'(x)$.
4. **Pour calculer** $\int_a^b f$, chercher une primitive (deuxième partie du théorème) et appliquer $F(b)-F(a)$.
5. **Vérifier** en dérivant le résultat de l'intégration.

---

## Exemple 1 — Application directe

**Énoncé :** Soit $F(x)=\int_1^{x^2} e^t\,dt$. Calculer $F'(x)$.

**Résolution :**

La borne supérieure est $u(x)=x^2$, donc $u'(x)=2x$. Par la règle de la chaîne :

$$ F'(x) = e^{u(x)}\,u'(x) = e^{x^2}\cdot 2x $$

**Vérification :** comme $F(x)=e^{x^2}-e^1$ (primitive de $e^t$), on dérive : $F'(x)=2x\,e^{x^2}$. Les deux résultats coïncident. ✓

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une batterie se charge avec un courant $i(t)=2t$ (A), $t$ en secondes. La charge accumulée est $Q(t)=\int_0^t i(s)\,ds$. Exprimer $Q(t)$ et vérifier que la dérivée de la charge redonne le courant.

**Résolution :**

- Modélisation : $Q(t)=\int_0^t 2s\,ds$ est une fonction d'accumulation.
- Calculs : une primitive de $2s$ est $s^2$, donc $Q(t)=\left[s^2\right]_0^t=t^2$ coulombs.
  Par le théorème : $Q'(t)=2t=i(t)$. Vérifions : $Q(3)=9$ C ; $Q'(3)=6$ A $=i(3)$. ✓
- Vérification : la charge augmente de plus en plus vite puisque le courant $2t$ croît ; le comportement de $Q(t)=t^2$ est cohérent.

---

## Erreurs fréquentes

- **Oublier la règle de la chaîne** quand la borne supérieure n'est pas $x$ : $\frac{d}{dx}\int_1^{x^2} e^t\,dt = 2x\,e^{x^2}$, pas $e^{x^2}$.
- **Confondre les deux parties** : la première donne une primitive par accumulation ; la deuxième calcule $\int_a^b f$ par une primitive.
- **Écrire $F'(x)=f(x)-f(a)$** : la borne inférieure fixe est une constante et disparaît.
- **Oublier la continuité** : sans elle, la fonction d'accumulation peut ne pas être dérivable.
- **Croire que $\int_a^x f(t)\,dt$ dépend de $t$** : $t$ est la variable muette, $x$ la variable.

---

## À retenir

- $\dfrac{d}{dx}\int_a^x f(t)\,dt = f(x)$ (première partie).
- Chaîne : $\dfrac{d}{dx}\int_a^{u(x)} f(t)\,dt = f(u(x))\,u'(x)$.
- $\int_a^b f(x)\,dx = F(b)-F(a)$ avec $F'=f$ (deuxième partie).
- Dérivation et intégration sont réciproques : c'est le cœur du calcul intégral.
- Application directe : [Formule de Newton-Leibniz](newton-leibniz-formula.md) et [Linéarité de l'intégrale](linearity-of-integral.md).

---

## Référentiel officiel

* **UAA :** `6GUAA19` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Analyse
* **Type :** Théorème

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Théorème fondamental de l'analyse](https://fr.wikipedia.org/wiki/Th%C3%A9or%C3%A8me_fondamental_de_l%27analyse)
- [Khan Academy — Calcul intégral](https://fr.khanacademy.org) (rechercher « théorème fondamental de l'analyse »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « intégrale »)

---

## Liens avec d'autres notions

- [Intégrale définie](definite-integral.md)
- [Formule de Newton-Leibniz](newton-leibniz-formula.md)
- [Linéarité de l'intégrale](linearity-of-integral.md)
- [Continuité](continuity.md)
- [Nombre dérivé](derivative-number.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
