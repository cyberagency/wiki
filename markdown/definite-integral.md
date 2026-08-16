# Intégrale définie

## Objectif d'apprentissage

Interpréter l'intégrale définie $\int_a^b f(x)\,dx$ comme une aire algébrique sous la courbe et comme limite de sommes de Riemann, et calculer des intégrales simples par la méthode des rectangles ou des aires élémentaires.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Limite d'une fonction](function-limit.md)
- [Nombre dérivé](derivative-number.md)
- [Continuité](continuity.md)

---

## En bref

L'intégrale définie $\int_a^b f(x)\,dx$ mesure l'aire comprise entre le graphe de $f$, l'axe des abscisses et les verticales $x=a$, $x=b$, en comptant négativement ce qui est sous l'axe. C'est le résultat d'un découpage en rectangles de plus en plus fins dont on additionne les aires.

---

## Définition

### Définition précise

Soit $f$ une fonction continue sur l'intervalle $[a,b]$. On partage $[a,b]$ en $n$ sous-intervalles de largeur $\Delta x=\dfrac{b-a}{n}$ et on choisit un point $x_k^*$ dans chacun. La somme de Riemann associée est

$$ S_n = \sum_{k=1}^{n} f(x_k^*)\,\Delta x $$

> **Intégrale définie :**
>
> $$ \int_a^b f(x)\,dx = \lim_{n\to+\infty} S_n $$

**Hypothèses :** $f$ continue sur $[a,b]$ (au moins bornée et intégrable) ; $a$ et $b$ réels.
**Conclusion :** la limite ne dépend ni du choix des points $x_k^*$ ni de la manière de subdiviser ; elle définit un nombre réel.
**Interprétation :** aire algébrique — comptée positivement au-dessus de l'axe des abscisses, négativement en dessous.

---

## Pourquoi cette notion est-elle utile ?

- Elle donne l'aire d'une région limitée par une courbe « quelconque », inaccessible par les formules usuelles de géométrie.
- Elle généralise la notion de somme : additionner des contributions qui varient en continu (distance parcourue à partir d'une vitesse, charge à partir d'un courant).
- Elle est l'aboutissement du programme d'analyse : la [Formule de Newton-Leibniz](newton-leibniz-formula.md) la rend calculable sans limite.
- En FWB, elle relie les notions de limite, de continuité et de dérivation vues en 5e.

---

## Méthode

1. **Vérifier** que $f$ est continue sur $[a,b]$ et repérer où le graphe coupe l'axe des abscisses (pour les signes).
2. **Choisir** la technique : aires élémentaires (rectangle, trapèze) si $f$ est simple, sinon somme de Riemann pour une estimation.
3. **Découper** l'intervalle et calculer $\Delta x=\dfrac{b-a}{n}$.
4. **Additionner** les aires des rectangles avec le signe adapté (sous l'axe $\Rightarrow$ négatif).
5. **Interpréter** le résultat : aire si le graphe est d'un seul côté de l'axe, différence d'aires sinon.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer $\int_0^2 3\,dx$ et $\int_1^3 x\,dx$ par une méthode d'aires élémentaires.

**Résolution :**

$\int_0^2 3\,dx$ : $f(x)=3$ est constante ; la région est un rectangle de base $2$ et de hauteur $3$, d'aire $2\cdot 3=6$.

$\int_1^3 x\,dx$ : la région est un trapèze entre $x=1$ et $x=3$, de hauteurs $f(1)=1$ et $f(3)=3$, de base $2$. Aire $=\dfrac{1+3}{2}\cdot 2=4$.

**Vérification :** pour le trapèze, l'aire est la moyenne des hauteurs fois la largeur : $\frac{1+3}{2}\cdot 2 = 2\cdot 2 = 4$. Le résultat est positif puisque le graphe est au-dessus de l'axe.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une fusée miniature a une vitesse $v(t)=20-5t$ (m/s), avec $t$ en secondes. Quelle distance parcourt-elle entre $t=1$ et $t=3$ secondes ?

**Résolution :**

- Modélisation : la distance est $\int_1^3 v(t)\,dt$, aire sous le graphe de $v$ entre $1$ et $3$.
- Calculs : $v(1)=20-5=15$ m/s ; $v(3)=20-15=5$ m/s. Le graphe est un segment descendant : la région est un trapèze de hauteurs $15$ et $5$, de base $2$.
  Aire $=\dfrac{15+5}{2}\cdot 2=20$ m.
- Vérification : la vitesse moyenne sur l'intervalle est $\frac{15+5}{2}=10$ m/s, pendant $2$ s, donc $10\cdot 2=20$ m. Cohérent.

---

## Erreurs fréquentes

- **Confondre aire et aire algébrique** : $\int_0^{2\pi}\sin x\,dx=0$ alors que l'aire totale vaut $4$ ; l'intégrale compte le signe.
- **Oublier de vérifier la continuité** : une fonction avec saut n'est pas intégrable au sens simple étudié ici.
- **Croire que $\int_a^b f$ est une fonction de $x$** : le résultat est un nombre (la variable $x$ est muette).
- **Confondre borne supérieure et inférieure** : $\int_a^b f = -\int_b^a f$ ; l'ordre compte.
- **Utiliser la hauteur d'un seul rectangle** : la somme de Riemann exige d'additionner tous les rectangles, avec $\Delta x$ bien défini.

---

## À retenir

- $\int_a^b f(x)\,dx$ : limite de sommes de Riemann, aire algébrique sous la courbe.
- Positif au-dessus de l'axe, négatif en dessous.
- Le résultat ne dépend pas de $x$ (variable muette).
- Prochain outil : [Formule de Newton-Leibniz](newton-leibniz-formula.md), qui évite la limite en utilisant une primitive ; voir aussi [Linéarité de l'intégrale](linearity-of-integral.md) et [Théorème fondamental de l'analyse](fundamental-theorem-of-calculus.md).
- Additivité sur les intervalles : $\int_a^b f + \int_b^c f = \int_a^c f$.

---

## Référentiel officiel

* **UAA :** `6GUAA3`, `6SUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Analyse
* **Type :** Concept

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Intégrale](https://fr.wikipedia.org/wiki/Int%C3%A9grale)
- [Wikipédia — Somme de Riemann](https://fr.wikipedia.org/wiki/Somme_de_Riemann)
- [Khan Academy — Calcul intégral](https://fr.khanacademy.org) (rechercher « intégrale définie »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « intégrale »)

---

## Liens avec d'autres notions

- [Limite d'une fonction](function-limit.md)
- [Continuité](continuity.md)
- [Linéarité de l'intégrale](linearity-of-integral.md)
- [Formule de Newton-Leibniz](newton-leibniz-formula.md)
- [Théorème fondamental de l'analyse](fundamental-theorem-of-calculus.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
