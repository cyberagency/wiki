# Continuité

## Objectif d'apprentissage

Déterminer si une fonction est continue en un point ou sur un intervalle à l'aide de la définition par les limites, et calculer la valeur du paramètre qui rend continue une fonction définie par morceaux.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Limite d'une fonction](function-limit.md)
- [Fonction du premier degré](linear-function.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## En bref

Une fonction $f$ est continue en $a$ lorsque sa limite en $a$ vaut $f(a)$. Intuitivement, son graphe ne « saute » pas en $a$ : on peut le tracer d'un trait, sans lever le crayon, et une petite variation de $x$ entraîne une petite variation de $f(x)$.

---

## Définition

### Définition précise

Soit $f$ une fonction et $a$ un point de son domaine $D$.

**Définition :** $f$ est continue en $a$ si $a \in D$, si $\lim_{x \to a} f(x)$ existe, et si

$$ \lim_{x \to a} f(x) = f(a) $$

La fonction $f$ est continue sur un intervalle $I$ si elle est continue en chaque point de $I$.

**Formulations équivalentes :**
- $f$ continue en $a$ $\iff \lim_{h \to 0} f(a+h) = f(a)$ ;
- $f$ continue en $a$ $\iff$ la limite à gauche $\lim_{x \to a^-} f(x)$ et la limite à droite $\lim_{x \to a^+} f(x)$ existent et valent toutes deux $f(a)$.

**Fonctions de référence :** toute fonction polynomiale est continue sur $\mathbb R$ ; une fonction rationnelle est continue partout où son dénominateur ne s'annule pas ; $\sin$ et $\cos$ sont continues sur $\mathbb R$.

---

## Pourquoi cette notion est-elle utile ?

- **Théorème des valeurs intermédiaires :** si $f$ est continue sur $[a,b]$, elle prend toutes les valeurs comprises entre $f(a)$ et $f(b)$, ce qui permet de localiser les solutions d'une équation comme $f(x) = 0$.
- **Préalable à la dérivation :** toute fonction dérivable est continue ; la continuité est donc la première étape de l'analyse locale avant d'étudier la pente d'une courbe.
- **Modélisation :** températures, altitudes, débits varient continûment ; un saut du modèle signale un phénomène brutal (choc, rupture) qui doit être justifié.
- **Graphes :** elle légitime qu'on trace les courbes d'un trait continu et qu'on matérialise les valeurs interdites (trous, asymptotes).

---

## Méthode

**1. Vérifier que $a$ appartient au domaine** de $f$, puis calculer $f(a)$.
**2. Calculer les limites latérales** $\lim_{x \to a^-} f(x)$ et $\lim_{x \to a^+} f(x)$ (pour une fonction par morceaux, une branche de chaque côté du raccord).
**3. Comparer les trois valeurs** : si $\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = f(a)$, la fonction est continue en $a$.
**4. Fonction avec paramètre** : poser l'égalité limite = $f(a)$ et résoudre l'équation pour trouver la valeur du paramètre qui rend la fonction continue.

---

## Exemple 1 — Application directe

**Énoncé :** Montrer que $f(x) = x^2 + 1$ est continue en $a = 2$.

**Résolution :**
- $f(2) = 2^2 + 1 = 5$, la fonction est bien définie en 2.
- $\displaystyle\lim_{x \to 2} (x^2 + 1) = 2^2 + 1 = 5$ (limite d'une fonction polynomiale).
- La limite existe et vaut $f(2)$.

Donc $f$ est continue en 2.

**Vérification :** pour $x = 2{,}001$, on a $f(x) \approx 5{,}004$, très proche de $f(2) = 5$ : la courbe ne fait pas de saut au voisinage de 2.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un profil de route est modélisé par $h(x) = x^2 + 1$ sur $[0,2]$ puis $h(x) = 5$ sur $]2,4]$ ($h$ en mètres, $x$ en dizaines de mètres). Le raccordement en $x = 2$ présente-t-il une marche ?

**Résolution :**
- Modélisation : il y a marche si $h$ n'est pas continue en $x=2$.
- Calculs : $h(2) = 5$ ; $\displaystyle\lim_{x \to 2^-} (x^2+1) = 2^2+1 = 5$ ; $\displaystyle\lim_{x \to 2^+} 5 = 5$.
- Vérification : les trois valeurs coïncident, $h$ est continue en 2 : pas de marche, le raccord se fait à la même hauteur.

La pente, elle, change brutalement (elle vaut $4$ juste avant 2, puis $0$ juste après) : la fonction est continue mais pas dérivable en 2. La continuité ne garantit pas la « douceur » du tracé.

---

## Erreurs fréquentes

- **Confondre « la limite existe » et « $f$ est continue »** — il faut en plus que $f(a)$ soit définie et égale à la limite.
- **Négliger une limite latérale** — pour une fonction par morceaux, on doit traiter les deux branches au raccord.
- **Simplifier $(x^2-4)/(x-2)$ sans précaution** — la simplification donne $x+2$ pour $x \neq 2$ seulement ; en 2 la fonction reste non définie, seule la limite existe.
- **Croire qu'un changement de formule crée une discontinuité** — une fonction par morceaux peut être continue si les valeurs se raccordent.
- **Conclure « continue sur $\mathbb R$ » après un seul test** — il faut vérifier chaque point, ou utiliser les résultats sur les fonctions de référence.

---

## À retenir

- **Définition :** $f$ continue en $a$ $\iff \lim_{x \to a} f(x) = f(a)$, avec $f(a)$ définie.
- Conditions d'utilisation : limites latérales existantes et égales à $f(a)$.
- Piège majeur : « la limite existe » ne suffit pas, l'égalité avec la valeur de la fonction est indispensable.
- Notion suivante : toute fonction dérivable est continue → [Nombre dérivé](derivative-number.md).

---

## Référentiel officiel

* **UAA :** `5GUAA3`, `5SUAA3` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Analyse
* **Type :** Concept

FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique

À vérifier contre le programme d'orientation.

---

## Ressources complémentaires

- [Wikipédia — Continuité (mathématiques)](https://fr.wikipedia.org/wiki/Continuité_(mathématiques))
- [Khan Academy fr — (rechercher « Limites et continuité »)](https://fr.khanacademy.org)
- [Maths-et-tiques — (rechercher « Continuité »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Limite d'une fonction](function-limit.md)
- [Asymptote](asymptote.md)
- [Nombre dérivé](derivative-number.md)
- [Dérivée et tangente](derivative-and-tangent.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
