# Condition de parallélisme

## Objectif d'apprentissage

Énoncer et utiliser la condition de parallélisme de deux droites en géométrie analytique : deux droites non verticales sont parallèles si et seulement si elles ont la même pente, et déterminer ainsi des droites parallèles à partir de points ou d'équations.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Formule de la pente](slope-formula.md)
- [Fonction affine](linear-function.md)

---

## En bref

Dans le plan muni d'un repère orthonormé, deux droites non verticales sont parallèles si et seulement si leurs pentes sont égales :
$$ d_1 \parallel d_2 \iff m_1 = m_2 $$
Deux droites verticales sont toujours parallèles entre elles. La condition de parallélisme est la traduction analytique de la définition géométrique « même direction ».

---

## Définition

### Définition précise

Soient $d_1$ et $d_2$ deux droites du plan, d'équations réduites $y = m_1 x + p_1$ et $y = m_2 x + p_2$.

> **Condition de parallélisme :**
>
> $$ d_1 \parallel d_2 \iff m_1 = m_2 $$

**Hypothèses :** les droites ne sont pas verticales (cas particulier : deux droites verticales $x = c_1$ et $x = c_2$ sont toujours parallèles).

**Conclusion :** si $m_1 = m_2$, les droites sont parallèles. Si de plus $p_1 = p_2$, elles sont confondues (parallèles et sécantes en tous leurs points) ; si $p_1 \neq p_2$, elles sont strictement parallèles (aucun point commun).

**Preuve (idée) :** une translation de vecteur $(0, p_2 - p_1)$ applique $d_1$ sur $d_2$ ; une translation préserve les directions, donc si les équations ont le même $m$, les droites sont parallèles. Réciproquement, deux droites parallèles de même direction se déduisent l'une de l'autre par translation, donc ont le même $m$.

---

## Pourquoi cette notion est-elle utile ?

- **Prouver le parallélisme sans construire** : deux segments ont la même pente ? Ils sont parallèles, point final.
- **Écrire la parallèle à une droite** : la parallèle à $y = 2x+1$ passant par un point donné est $y = 2x + p$, on ne change que $p$.
- **Figures géométriques** : démontrer qu'un quadrilatère est un parallélogramme ou un trapèze revient souvent à vérifier l'égalité de pentes de côtés opposés.
- **Applications réelles** : rails de chemin de fer, bords de route, lignes de construction parallèles sur un plan.

---

## Méthode

**1. Mettre chaque droite sous forme réduite** $y = mx + p$ (isoler $y$) — sauf si l'on dispose déjà des équations réduites.

**2. Lire les pentes** $m_1$ et $m_2$.

**3. Comparer** : $m_1 = m_2$ ? Si oui, les droites sont parallèles.

**4. Si les droites sont données par deux points chacune**, calculer les pentes avec la formule $\dfrac{\Delta y}{\Delta x}$ et comparer.

**5. Distinguer parallèles strictes et confondues** : comparer $p_1$ et $p_2$ pour savoir si les droites ont un point commun ou pas.

---

## Exemple 1 — Application directe

**Énoncé :** Les droites $d_1$ passant par $A(1;2)$ et $B(4;8)$, et $d_2$ passant par $C(-1;0)$ et $D(2;6)$, sont-elles parallèles ?

**Résolution :**
1. Pente de $d_1$ : $m_1 = \dfrac{8-2}{4-1} = \dfrac{6}{3} = 2$.
2. Pente de $d_2$ : $m_2 = \dfrac{6-0}{2-(-1)} = \dfrac{6}{3} = 2$.
3. $m_1 = m_2 = 2$ : les droites sont parallèles.

**Vérification :** les deux droites ont pour équations $y = 2x$ et $y = 2x + 2$. Le point $C(-1;0)$ sur $d_2$ n'est pas sur $d_1$ (car $2\times(-1) = -2 \neq 0$), donc les droites sont strictement parallèles, pas confondues ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** La droite $d$ d'équation $y = 2x - 1$ représente la trajectoire d'un objet. Un second objet doit suivre une trajectoire parallèle en passant par $A(1;-2)$. Déterminer pour quelle valeur de $k$ la droite passant par $A(1;-2)$ et $B(k;4)$ est parallèle à $d$.

**Résolution :**
- Modélisation : la droite $AB$ est parallèle à $d$ si sa pente vaut $m = 2$ (pente de $y = 2x - 1$).
- Calculs : la pente de $AB$ est $\dfrac{4 - (-2)}{k - 1} = \dfrac{6}{k-1}$. On impose
  $$ \frac{6}{k-1} = 2 \iff 6 = 2(k-1) \iff 2k = 8 \iff k = 4 $$
- Vérification : pour $k = 4$, la pente de $AB$ est $\dfrac{6}{4-1} = 2$, égale à celle de $d$ ✓. Les deux droites sont parallèles et distinctes puisque $A$ n'est pas sur $d$ : $2\times 1 - 1 = 1 \neq -2$ ✓.

**Conclusion :** il faut $k = 4$.

---

## Erreurs fréquentes

- **Comparer les $p$ au lieu des $m$** : ce sont les pentes qui décident du parallélisme ; l'ordonnée à l'origine ne fixe que la position verticale.
- **Conclure « parallèle » avec des pentes différentes** : deux droites de pentes 2 et 3 se coupent forcément en un point ; elles ne sont jamais parallèles.
- **Oublier le cas des droites verticales** : $x = 2$ et $x = 7$ n'ont pas de pente mais sont parallèles ; exclure le cas, ne pas dire « fausses ».
- **Ne pas vérifier les droites confondues** : mêmes $m$ et mêmes $p$, ce ne sont pas deux droites distinctes mais une seule.
- **Erreur de signe dans la pente** : $\dfrac{y_B - y_A}{x_B - x_A}$ avec des coordonnées négatives (comme $-1$ dans l'exemple 1) exige des parenthèses correctes.

---

## À retenir

- $d_1 \parallel d_2 \iff m_1 = m_2$ (droites non verticales) ; deux droites verticales sont parallèles.
- Mêmes pentes et mêmes ordonnées à l'origine : droites confondues.
- La parallèle à $y = mx + p$ a pour équation $y = mx + p'$ : on garde $m$, on change $p$.
- Avec deux points, passer par la [Formule de la pente](slope-formula.md) avant de comparer.

---

## Référentiel officiel

* **UAA :** `4UAA6`
* **Année :** 4e
* **Domaine :** Géométrie analytique
* **Type :** Condition

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Fonction affine](https://fr.wikipedia.org/wiki/Fonction_affine)
* [Khan Academy — Droites et équations affines](https://fr.khanacademy.org/math/algebre) (rechercher « droites parallèles »)
* [Maths et tiques — Droites parallèles](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Formule de la pente](slope-formula.md)
- [Condition de perpendicularité](perpendicularity-condition.md)
- [Fonction affine](linear-function.md)
- [Angles et droites parallèles](angles-and-parallels.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
