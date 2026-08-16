# Suite arithmétique

## Objectif d'apprentissage

Reconnaître une suite arithmétique, déterminer sa raison à partir de termes connus, et calculer ses termes à partir de la définition par récurrence.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Fonction du premier degré](linear-function.md)
- [Propriétés des puissances](power-properties.md)
- [Modèle de croissance](growth-model-base.md)

---

## En bref

Une **suite arithmétique** est une suite de nombres où l'on passe d'un terme au suivant en **ajoutant toujours la même quantité**, appelée **raison**. Exemple : $5, 8, 11, 14, \dots$ (on ajoute $3$ à chaque fois). C'est la version « discrète » du modèle de croissance linéaire.

---

## Définition

### Définition précise

Soit une suite $(u_n)$ de premier terme $u_1$ (ou $u_0$). La suite est **arithmétique** s'il existe une constante réelle $r$, appelée **raison**, telle que

$$ u_{n+1} = u_n + r \quad \text{pour tout } n \geq 1. $$

**Hypothèses :** la raison $r$ est la même pour toutes les paires de termes consécutifs ; la suite peut être définie à partir de $u_1$ ou de $u_0$ (la numérotation doit être précisée).
**Conclusion :** la suite est entièrement déterminée par son premier terme et sa raison ; chaque terme s'obtient en ajoutant $r$ au précédent.

**Sens de variation selon le signe de $r$ :**
- $r > 0$ : la suite est **croissante** ($u_1 < u_2 < u_3 < \dots$) ;
- $r < 0$ : la suite est **décroissante** ;
- $r = 0$ : la suite est **constante**.

**Reconnaître une suite arithmétique :** on calcule $u_{k+1} - u_k$ ; si ce nombre est le même pour toutes les paires consécutives, la suite est arithmétique et ce nombre est $r$.

---

## Pourquoi cette notion est-elle utile ?

- Elle modélise toute évolution par **ajout constant** : épargne régulière, salaire augmenté d'un montant fixe, rangées de gradins, réserves qui baissent d'une quantité fixe par mois.
- Elle permet de connaître n'importe quel terme sans énumérer tous les précédents (grâce au terme général, page suivante).
- Elle est le pendant « en escalier » des fonctions du premier degré : le graphe d'une suite arithmétique est formé de points alignés.
- Dans la progression FWB, elle suit le modèle de croissance linéaire et précède la comparaison avec les suites géométriques.

---

## Méthode

1. **Vérifier le type de suite** : calculer les différences $u_{k+1}-u_k$ entre deux ou trois paires consécutives ; si elles sont égales, la suite est arithmétique de raison $r$ égale à cette différence.
2. **Écrire la récurrence** : $u_{n+1} = u_n + r$.
3. **Enchaîner les termes** : partant de $u_1$, ajouter $r$ autant de fois que nécessaire pour atteindre le terme demandé.
4. **Retrouver une raison éventuellement négative** : attention aux signes dans $u_{k+1} - u_k$ quand les termes diminuent.
5. **Contrôler** : repasser de $u_n$ vers $u_1$ en retranchant $r$ doit retomber sur la valeur de départ.

---

## Exemple 1 — Termes successifs et raison

**Énoncé :** Soit une suite arithmétique de premier terme $u_1 = 5$ et de raison $r = 3$. Calculer les cinq premiers termes.

**Résolution :**
- Récurrence : $u_{n+1} = u_n + 3$.
- $u_2 = 5 + 3 = 8$ ; $u_3 = 8 + 3 = 11$ ; $u_4 = 11 + 3 = 14$ ; $u_5 = 14 + 3 = 17$.
- Suite : $5, 8, 11, 14, 17$.

**Vérification :** chaque différence consécutive vaut bien $3$ : $8-5 = 3$, $11-8 = 3$, $14-11 = 3$, $17-14 = 3$. Cas décroissant : pour $u_1 = 12$ et $r = -4$, on obtient $12, 8, 4, 0, -4$, et $u_{n+1} - u_n = -4$ partout.

---

## Exemple 2 — Gradins d'une salle de spectacle

**Énoncé :** Dans une salle, la première rangée compte $12$ sièges et chaque rangée suivante en compte $2$ de plus que la précédente. Combien y a-t-il de sièges dans la huitième rangée ?

**Résolution :**
- Modélisation : le nombre de sièges forme une suite arithmétique de premier terme $u_1 = 12$ et de raison $r = 2$.
- Calculs : $u_8 = u_1 + 7 \times r = 12 + 7 \times 2 = 12 + 14 = 26$.
- Énumération de contrôle : $12, 14, 16, 18, 20, 22, 24, 26$.

**Vérification :** pour passer de la rangée 1 à la rangée 8, on ajoute la raison 7 fois (il y a 7 « sauts » entre 8 rangées, pas 8). Le résultat $26$ est cohérent : $12 + 14 = 26$ sièges, plausible pour une salle.

---

## Erreurs fréquentes

- **Confondre raison et terme** : écrire $u_{n+1} = u_n \times r$ (formule géométrique) au lieu de $u_{n+1} = u_n + r$.
- **Compter les sauts de travers** : entre $u_1$ et $u_8$, il y a 7 additions de $r$, pas 8.
- **Oublier le signe de $r$** : une suite qui descend a $r < 0$ ; écrire $u_2 = 12 + 4 = 16$ pour une suite $12, 8, 4$ est faux.
- **Déclarer une suite arithmétique sans vérifier** : une seule différence égale ne suffit pas, il faut plusieurs paires consécutives.
- **Croire que toute suite « qui change régulièrement » est arithmétique** : des termes qui doublent (2, 4, 8, 16) ne sont pas arithmétiques, les différences ne sont pas constantes.

---

## À retenir

- Définition : suite arithmétique ⟺ $u_{n+1} - u_n = r$ (constante).
- Récurrence : $u_{n+1} = u_n + r$ ; premier terme $u_1$ et raison $r$ déterminent toute la suite.
- $r > 0$ : croissante ; $r < 0$ : décroissante ; $r = 0$ : constante.
- Piège majeur : bien compter le nombre d'additions de $r$ entre deux termes éloignés.
- Suite logique : le terme général permet de calculer $u_n$ directement sans énumérer.

---

## Référentiel officiel

* **UAA :** `5GUAA2`, `5BUAA2`, `5SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Suites
* **Type :** Concept

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Base + Scientifique (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Suites arithmétiques (rechercher « suites arithmétiques »)](https://fr.khanacademy.org)
* [Wikipédia — Suite arithmétique](https://fr.wikipedia.org/wiki/Suite_arithmétique)
* [Maths-et-tiques — Suites arithmétiques (rechercher « suites arithmétiques »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Terme général suite arithmétique](arithmetic-sequence-general-term.md)
- [Suite géométrique](geometric-sequence.md)
- [Modèle de croissance](growth-model-base.md)
- [Fonction du premier degré](linear-function.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
