# Fonction du premier degré

## Objectif d'apprentissage

Reconnaître et représenter une fonction du premier degré $f(x) = mx + p$, lire et interpréter les paramètres $m$ (coefficient directeur) et $p$ (ordonnée à l'origine), déterminer l'expression de la fonction à partir de deux points ou d'une situation réelle, et utiliser le graphe pour calculer images, antécédents et zéro.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Proportionnalité directe](direct-proportionality.md)
- [Relation y = ax](relation-y-equals-ax.md)
- [Formule de la pente](slope-formula.md)

---

## En bref

Une fonction du premier degré s'écrit $f(x) = mx + p$ : $m$ est le coefficient directeur (la pente) et $p$ l'ordonnée à l'origine. Son graphe est une droite, croissante si $m > 0$, décroissante si $m < 0$, constante si $m = 0$. Quand $p = 0$, on retrouve la proportionnalité directe $f(x) = mx$.

---

## Définition

### Définition précise

Une fonction $f$ est une **fonction du premier degré** (ou affine) s'il existe deux nombres réels $m$ et $p$ tels que, pour tout réel $x$ :
$$ f(x) = mx + p $$

**Cas particuliers :**
- si $p = 0$ : $f(x) = mx$, fonction linéaire (proportionnalité) — le graphe passe par l'origine ;
- si $m = 0$ : $f(x) = p$, fonction constante — le graphe est une droite horizontale.

**Interprétation des paramètres :**
- $m$ : coefficient directeur. Quand $x$ augmente de $1$, $y$ augmente de $m$. La droite « monte » si $m > 0$, « descend » si $m < 0$.
- $p$ : ordonnée à l'origine. $p = f(0)$ : c'est le point où la droite coupe l'axe des ordonnées.
- Zéro de la fonction : $f(x) = 0 \iff x = -\dfrac{p}{m}$ (si $m \neq 0$) : abscisse du point d'intersection avec l'axe des abscisses.

---

## Pourquoi cette notion est-elle utile ?

- **Modéliser un coût fixe + un coût variable** : taxi (forfait + prix au kilomètre), forfait téléphonique, location : tout se modélise par $mx + p$.
- **Lire des taux de variation réels** : un débit ($\text{L/min}$), une vitesse ($\text{km/h}$), un prix unitaire ($\text{€/kg}$) sont des coefficients directeurs.
- **Résoudre graphiquement** : l'intersection de deux droites résout un système ; le zéro de la droite résout l'équation $mx + p = 0$.
- **Servir de base aux fonctions suivantes** : la fonction du second degré et l'étude des fonctions de référence (4e) généralisent cette première étude.

---

## Méthode

**1. Identifier $m$ et $p$** dans l'expression : $m$ est le coefficient de $x$, $p$ le terme constant.

**2. Tracer la droite** : placer le point $(0\,;\,p)$, puis, en partant de ce point, avancer de $1$ en abscisse et de $m$ en ordonnée (monter si $m > 0$, descendre si $m < 0$). Deux points suffisent pour tracer une droite.

**3. Déterminer $f$ à partir de deux points** $A(x_A;y_A)$ et $B(x_B;y_B)$ :
$$ m = \frac{y_B - y_A}{x_B - x_A}, \qquad p = y_A - m \cdot x_A $$

**4. Exploiter la fonction** : calculer une image ($x$ → $f(x)$), un antécédent (résoudre $f(x) = k$), le zéro ($f(x) = 0$).

**5. Vérifier** : les deux points de départ doivent appartenir au graphe ; l'ordre de grandeur (croissante/décroissante) doit correspondre au signe de $m$.

---

## Exemple 1 — Application directe

**Énoncé :** Soit $f(x) = 2x + 3$. Calculer $f(0)$, $f(1)$, $f(-1)$ et le zéro de $f$, puis retrouver l'expression de $f$ sachant que sa droite passe par $A(1\,;\,3)$ et $B(3\,;\,7)$.

**Résolution :**
1. $m = 2$, $p = 3$.
2. $f(0) = 2 \cdot 0 + 3 = 3$ (ordonnée à l'origine) ; $f(1) = 2 + 3 = 5$ ; $f(-1) = -2 + 3 = 1$.
3. Zéro : $2x + 3 = 0 \iff x = -\dfrac{3}{2} = -1{,}5$.
4. Retrouver $f$ : $m = \dfrac{7-3}{3-1} = \dfrac{4}{2} = 2$ ; puis $p = y_A - m x_A = 3 - 2 \cdot 1 = 1$. On obtient bien $f(x) = 2x + 1$.

**Vérification :** $f(0) = 3$ et $f(1) = 5$ : entre $x = 0$ et $x = 1$, $y$ augmente de $2$, cohérent avec $m = 2$. Pour la droite retrouvée : $f(1) = 2 \cdot 1 + 1 = 3 = y_A$ ✓ et $f(3) = 2 \cdot 3 + 1 = 7 = y_B$ ✓. Le zéro $-1{,}5$ est bien négatif, comme il se doit pour une droite croissante qui passe par $(0\,;\,3)$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un taxi applique un forfait de prise en charge de $2{,}50$ € puis $1{,}80$ € par kilomètre parcouru. Modéliser le prix $P(x)$ d'une course de $x$ km. Combien coûte une course de $12$ km ? Quelle distance peut-on parcourir avec $40$ € ?

**Résolution :**
- Modélisation : prix = forfait + prix variable. $P(x) = 1{,}8\,x + 2{,}5$, avec $m = 1{,}8$ (€/km, coefficient directeur) et $p = 2{,}5$ (€, ordonnée à l'origine).
- Calculs :
  $$P(12) = 1{,}8 \times 12 + 2{,}5 = 21{,}6 + 2{,}5 = 24{,}1\ \text{€}$$
  $$1{,}8\,x + 2{,}5 = 40 \iff 1{,}8\,x = 37{,}5 \iff x = \frac{37{,}5}{1{,}8} \approx 20{,}8\ \text{km}$$
- Vérification : $1{,}8 \times 12 = 21{,}6$, auquel on ajoute le forfait $2{,}5$ : total $24{,}1$ € ✓. Pour $40$ € : $1{,}8 \times 20{,}83 + 2{,}5 \approx 37{,}5 + 2{,}5 = 40$ ✓. Le résultat ($\approx 20{,}8$ km) est inférieur à $\dfrac{40}{1{,}8} \approx 22{,}2$ km, car il faut d'abord couvrir le forfait : cohérent.

**Conclusion :** une course de $12$ km coûte $24{,}10$ €, et avec $40$ € on peut parcourir environ $20{,}8$ km. La fonction $P$ est du premier degré car chaque kilomètre supplémentaire ajoute toujours le même montant $1{,}8$ €.

---

## Erreurs fréquentes

- **Confondre $m$ et $p$** : dans $f(x) = 2x+3$, la droite coupe l'axe des ordonnées en $3$ (pas en $2$), et elle monte de $2$ pour un pas de $1$ en $x$ (pas de $3$).
- **Inverser la formule de la pente** : $m = \dfrac{\Delta y}{\Delta x}$, jamais $\dfrac{\Delta x}{\Delta y}$. Diviser « de travers » change le signe et la valeur de la pente.
- **Oublier le signe de $m$** : $f(x) = -2x + 3$ est décroissante ; tracer une droite montante est une erreur classique.
- **Confondre image et antécédent** : résoudre $f(x) = 12$ (antécédent) n'est pas calculer $f(12)$ (image).
- **Croire que toute fonction du premier degré est une proportionnalité** : seul $p = 0$ donne $f(x) = mx$, proportionnelle ; avec $p \neq 0$, les rapports $f(x)/x$ ne sont pas constants.
- **Tracer avec un seul point** : une droite exige deux points (ou un point et la pente) ; un seul point laisse une infinité de droites possibles.

---

## À retenir

- $f(x) = mx + p$ : $m$ coefficient directeur (pente), $p$ ordonnée à l'origine.
- Graphe : une droite ; croissante si $m > 0$, décroissante si $m < 0$, constante si $m = 0$.
- $m = \dfrac{y_B - y_A}{x_B - x_A}$ et $p = f(0)$ ; zéro : $x = -\dfrac{p}{m}$.
- Cas particulier : $p = 0$ → fonction linéaire (proportionnalité).
- Situation type : forfait + coût unitaire, où $m$ est le coût par unité et $p$ le forfait.
- La suite logique : fonction du second degré, systèmes, régression linéaire.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Fonctions (Champ 2)
* **Type :** Fonction

> FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Fonction affine](https://fr.wikipedia.org/wiki/Fonction_affine)
* [Khan Academy — Algèbre : fonctions affines](https://fr.khanacademy.org/math/algebra) (rechercher « fonction affine »)
* [Maths et tiques — Fonctions linéaires et affines](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Proportionnalité directe](direct-proportionality.md)
- [Formule de la pente](slope-formula.md)
- [Propriétés des fonctions de référence](reference-functions.md)
- [Régression linéaire](linear-regression.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
