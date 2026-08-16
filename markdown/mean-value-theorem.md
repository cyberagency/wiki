# Théorème des accroissements finis

## Objectif d'apprentissage

Énoncer et appliquer le théorème des accroissements finis : démontrer qu'il existe un point où la tangente est parallèle à la corde reliant les extrémités du graphe, et l'utiliser pour relier variation moyenne et variation instantanée.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Théorème de Rolle](rolles-theorem.md)
- [Continuité](continuity.md)
- [Règles de dérivation](differentiation-rules.md)
- [Dérivée et tangente](derivative-and-tangent.md)

---

## En bref

Si $f$ est continue sur $[a,b]$ et dérivable sur $]a,b[$, alors il existe au moins un point $c$ où la dérivée vaut la pente moyenne de la fonction sur l'intervalle :

$$ \exists\, c \in \,]a,b[ \;:\; f'(c) = \frac{f(b) - f(a)}{b - a} $$

Autrement dit : un trajet dont la vitesse moyenne est 60 km/h a été parcouru à la vitesse exacte de 60 km/h à au moins un instant.

---

## Définition

### Théorème des accroissements finis (TAF)

> **Théorème :** Soit $f$ une fonction.
> **Hypothèses :**
> 1. $f$ est continue sur l'intervalle fermé $[a,b]$ ;
> 2. $f$ est dérivable sur l'intervalle ouvert $]a,b[$.
>
> **Conclusion :** il existe au moins un réel $c \in \,]a,b[$ tel que
>
> $$ f'(c) = \frac{f(b) - f(a)}{b - a} $$

Le nombre $\dfrac{f(b) - f(a)}{b - a}$ est la **pente de la corde** reliant les points $(a, f(a))$ et $(b, f(b))$.

**Preuve (idée) :** on applique le théorème de Rolle à la fonction qui soustrait de $f$ la corde :

$$ g(x) = f(x) - \left[ f(a) + \frac{f(b) - f(a)}{b - a}\,(x - a) \right] $$

On a $g(a) = g(b) = 0$, donc $g'(c) = 0$ pour un certain $c$, ce qui donne exactement $f'(c) = \dfrac{f(b) - f(a)}{b - a}$.

**Cas particulier :** si $f(a) = f(b)$, le TAF se réduit au théorème de Rolle.

---

## Pourquoi cette notion est-elle utile ?

- **Vitesse moyenne = vitesse instantanée :** si une grandeur varie « en douceur », sa variation moyenne est atteinte à un moment précis (radar moyen, trajet).
- **Parallélisme tangente/corde :** garantit l'existence d'une tangente parallèle à la corde, utile en géométrie et en optimisation.
- **Encadrements :** si $m \le f'(x) \le M$ sur l'intervalle, alors $m(b-a) \le f(b) - f(a) \le M(b-a)$ : on borne la variation d'une fonction par celle de sa dérivée.
- **Théorie :** il est le point de départ des inégalités de croissance et de la formule de Taylor en 6e.

---

## Méthode

**1. Vérifier les hypothèses** : continuité sur $[a,b]$, dérivabilité sur $]a,b[$.
**2. Calculer la pente de la corde** $\dfrac{f(b) - f(a)}{b - a}$.
**3. Résoudre $f'(x) = \dfrac{f(b) - f(a)}{b - a}$** pour trouver les points $c$.
**4. Vérifier que $c \in \,]a,b[$** et interpréter (vitesse, pente de tangente parallèle à la corde).

---

## Exemple 1 — Application directe

**Énoncé :** Appliquer le théorème des accroissements finis à $f(x) = x^2$ sur $[1,3]$ et déterminer $c$.

**Résolution :**
- Hypothèses : $f$ est polynomiale, donc continue sur $[1,3]$ et dérivable sur $]1,3[$.
- Pente de la corde : $\dfrac{f(3) - f(1)}{3 - 1} = \dfrac{9 - 1}{2} = 4$.
- Résolution : $f'(x) = 2x = 4$ donne $c = 2$.
- Vérification : $2 \in ]1,3[$ ; la tangente en $(2, 4)$ a pour pente $4$, comme la corde reliant $(1,1)$ à $(3,9)$ : les deux droites sont parallèles.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** La distance parcourue par un cycliste est $s(t) = t^3 - 6t^2 + 12t$ km, avec $t$ en heures sur $[0,4]$. Démontrer qu'à au moins un instant sa vitesse était égale à sa vitesse moyenne, et déterminer ces instants.

**Résolution :**
- Modélisation : la vitesse est $s'(t)$ ; le TAF garantit $s'(c) = \dfrac{s(4) - s(0)}{4 - 0}$.
- Calculs : $s(0) = 0$ et $s(4) = 64 - 96 + 48 = 16$ km, donc $s'(c) = \dfrac{16}{4} = 4$ km/h.
- Résolution : $s'(t) = 3t^2 - 12t + 12 = 4$, soit $3t^2 - 12t + 8 = 0$.
- $\Delta = 144 - 96 = 48$, donc $c = \dfrac{12 \pm 4\sqrt{3}}{6} = 2 \pm \dfrac{2\sqrt{3}}{3}$.
- Vérification : $2 - \dfrac{2\sqrt{3}}{3} \approx 0{,}85$ et $2 + \dfrac{2\sqrt{3}}{3} \approx 3{,}15$ appartiennent tous deux à $]0,4[$ : la vitesse a été égale à la moyenne (4 km/h) à deux instants distincts.

---

## Erreurs fréquentes

- **Oublier une des deux hypothèses** — sur $f(x) = |x|$ avec $[-1,1]$, $f$ est continue mais pas dérivable en 0 : la pente moyenne vaut 0, mais $f'(x) = \pm 1$ ne s'annule jamais, le théorème ne s'applique pas.
- **Confondre $c$ avec $a$ ou $b$** — le point cherché est strictement entre les extrémités.
- **Calculer la pente moyenne avec des valeurs de $f'$** — c'est $\dfrac{f(b) - f(a)}{b - a}$ qu'on égale à $f'(c)$, pas une moyenne de dérivées.
- **Affirmer l'unicité de $c$** — il peut y avoir plusieurs points (comme dans l'exemple 2).
- **Utiliser le TAF sans vérifier la dérivabilité sur l'ouvert** — une seule pointe (valeur absolue, racine carrée) peut invalider la conclusion.

---

## À retenir

- **Énoncé :** $\exists\, c \in \,]a,b[$ tel que $f'(c) = \dfrac{f(b) - f(a)}{b - a}$.
- Conditions d'utilisation : continuité sur $[a,b]$, dérivabilité sur $]a,b[$.
- Piège majeur : les hypothèses sont nécessaires, comme le montre $|x|$ sur $[-1,1]$.
- Notion précédente : le TAF généralise [le théorème de Rolle](rolles-theorem.md) ; ensuite on l'utilise pour encadrer des variations.

---

## Référentiel officiel

* **UAA :** `5GUAA4`, `5SUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Analyse
* **Type :** Théorème

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique

À vérifier contre le programme d'orientation.

---

## Ressources complémentaires

- [Wikipédia — Théorème des accroissements finis](https://fr.wikipedia.org/wiki/Théorème_des_accroissements_finis)
- [Khan Academy fr — (rechercher « Théorème des accroissements finis »)](https://fr.khanacademy.org)
- [Maths-et-tiques — (rechercher « Accroissements finis »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème de Rolle](rolles-theorem.md)
- [Nombre dérivé](derivative-number.md)
- [Continuité](continuity.md)
- [Règles de dérivation](differentiation-rules.md)
- [Limite d'une fonction](function-limit.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
