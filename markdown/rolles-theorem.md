# Théorème de Rolle

## Objectif d'apprentissage

Énoncer et appliquer le théorème de Rolle : établir l'existence d'un point où la dérivée s'annule lorsque la fonction reprend la même valeur aux extrémités d'un intervalle, et l'utiliser pour prouver l'existence de solutions d'équations.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Continuité](continuity.md)
- [Nombre dérivé](derivative-number.md)
- [Règles de dérivation](differentiation-rules.md)
- [Dérivée et tangente](derivative-and-tangent.md)

---

## En bref

Si une fonction est continue sur $[a,b]$, dérivable sur $]a,b[$ et reprend la même valeur en $a$ et en $b$, alors sa dérivée s'annule au moins une fois entre $a$ et $b$. Autrement dit : un trajet qui revient à son point de départ a connu au moins un instant de pente nulle.

$$ f(a) = f(b) \quad\Longrightarrow\quad \exists\, c \in \,]a,b[ \;:\; f'(c) = 0 $$

---

## Définition

### Théorème de Rolle

> **Théorème :** Soit $f$ une fonction.
> **Hypothèses :**
> 1. $f$ est continue sur l'intervalle fermé $[a,b]$ ;
> 2. $f$ est dérivable sur l'intervalle ouvert $]a,b[$ ;
> 3. $f(a) = f(b)$.
>
> **Conclusion :** il existe au moins un réel $c \in \,]a,b[$ tel que $f'(c) = 0$.

**Preuve (idée) :** une fonction continue sur $[a,b]$ atteint son maximum $M$ et son minimum $m$ (théorème des valeurs extrêmes). Si $M = m$, $f$ est constante et $f' = 0$ partout. Sinon, un des extrémums est atteint en un point $c$ intérieur, et la dérivée y est nulle (tangente horizontale).

**Remarque :** le théorème ne dit pas que $c$ est unique, ni que $f(c)$ est un maximum : $f'(c) = 0$ peut correspondre à un maximum, un minimum ou un point d'inflexion à tangente horizontale.

---

## Pourquoi cette notion est-elle utile ?

- **Existence d'une tangente horizontale :** dès qu'une fonction dérivable reprend sa valeur, elle a au moins une tangente horizontale entre les deux points.
- **Racines d'équations :** en appliquant Rolle à une primitive d'une fonction, on prouve qu'une équation a au plus (ou au moins) une solution.
- **Préparation du théorème des accroissements finis :** [le théorème des accroissements finis](mean-value-theorem.md) est démontré en appliquant Rolle à $f$ à laquelle on retranche la corde.
- **Physique :** un mobile qui revient à sa position initiale a eu une vitesse instantanée nulle (demi-tour ou arrêt).

---

## Méthode

**1. Vérifier les trois hypothèses** dans l'ordre : continuité sur $[a,b]$, dérivabilité sur $]a,b[$, égalité $f(a) = f(b)$.
**2. Conclure l'existence** d'au moins un $c \in \,]a,b[$ avec $f'(c) = 0$, sans préjuger de sa valeur.
**3. Résoudre $f'(x) = 0$** pour localiser le ou les points $c$, puis vérifier qu'ils sont bien dans $]a,b[$.
**4. Interpréter** : pente nulle, tangente horizontale, extremum ou point d'inflexion selon le contexte.

---

## Exemple 1 — Application directe

**Énoncé :** Appliquer le théorème de Rolle à $f(x) = x^2 - 4x + 5$ sur $[0,4]$ et trouver le point $c$.

**Résolution :**
- Hypothèses : $f$ est polynomiale, donc continue sur $[0,4]$ et dérivable sur $]0,4[$.
- $f(0) = 5$ et $f(4) = 16 - 16 + 5 = 5$ : on a bien $f(0) = f(4)$.
- Conclusion : il existe $c \in ]0,4[$ tel que $f'(c) = 0$.
- Résolution : $f'(x) = 2x - 4 = 0$ donne $x = 2$, qui appartient bien à $]0,4[$.

**Vérification :** $f(2) = 4 - 8 + 5 = 1$, et $f$ atteint son minimum en $c = 2$ : la tangente en $(2, 1)$ est horizontale, comme le garantit le théorème.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une balle lancée verticalement depuis le sol a pour hauteur $h(t) = -5t^2 + 20t$ mètres ($t \ge 0$ en secondes). Démontrer, à l'aide du théorème de Rolle, qu'elle a eu une vitesse nulle, et préciser à quel instant.

**Résolution :**
- Modélisation : la vitesse est $h'(t)$ ; il faut montrer qu'il existe $c$ avec $h'(c) = 0$.
- Hypothèses : $h$ est polynomiale, donc continue sur $[0,4]$ et dérivable sur $]0,4[$. Or $h(0) = 0$ et $h(4) = -80 + 80 = 0$ : $h(0) = h(4)$.
- Conclusion : il existe $c \in ]0,4[$ tel que $h'(c) = 0$.
- Résolution : $h'(t) = -10t + 20 = 0$ donne $t = 2$ s.
- Vérification : $h(2) = -20 + 40 = 20$ m est bien la hauteur maximale atteinte ; à cet instant la balle s'arrête de monter et redescend.

---

## Erreurs fréquentes

- **Oublier l'hypothèse $f(a) = f(b)$** — sans elle, le théorème ne s'applique pas (la dérivée peut ne jamais s'annuler).
- **Oublier la continuité sur $[a,b]$** — une fonction discontinue aux extrémités peut faire échouer la conclusion.
- **Croire que $c$ est unique** — le théorème garantit au moins un point, il peut y en avoir plusieurs.
- **Affirmer que $f(c)$ est un maximum** — $f'(c)=0$ ne distingue pas maximum, minimum et point d'inflexion.
- **Confondre Rolle et accroissements finis** — Rolle exige $f(a) = f(b)$ ; le théorème des accroissements finis ne l'exige pas.

---

## À retenir

- **Énoncé :** $f$ continue sur $[a,b]$, dérivable sur $]a,b[$ et $f(a) = f(b)$ $\Rightarrow \exists\, c \in \,]a,b[$ avec $f'(c) = 0$.
- Conditions d'utilisation : les trois hypothèses sont toutes nécessaires.
- Piège majeur : $f'(c)=0$ ne signifie pas forcément un maximum.
- Notion suivante : le théorème de Rolle est un cas particulier des accroissements finis → [Théorème des accroissements finis](mean-value-theorem.md).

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

- [Wikipédia — Théorème de Rolle](https://fr.wikipedia.org/wiki/Théorème_de_Rolle)
- [Khan Academy fr — (rechercher « Théorème de Rolle »)](https://fr.khanacademy.org)
- [Maths-et-tiques — (rechercher « Théorème de Rolle »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème des accroissements finis](mean-value-theorem.md)
- [Nombre dérivé](derivative-number.md)
- [Continuité](continuity.md)
- [Règles de dérivation](differentiation-rules.md)
- [Dérivée et tangente](derivative-and-tangent.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
