# Formule de la pente

## Objectif d'apprentissage

Calculer la pente (coefficient directeur) d'une droite passant par deux points $A(x_A;y_A)$ et $B(x_B;y_B)$ à l'aide de la formule $m = \dfrac{y_B-y_A}{x_B-x_A}$, et interpréter ce nombre comme la « montée par unité horizontale » de la droite.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Fonction affine](linear-function.md)
- [Relation y = ax](relation-y-equals-ax.md)
- [Distance entre deux points](distance-two-points.md)

---

## En bref

La pente d'une droite est le rapport entre la variation verticale et la variation horizontale :
$$ m = \frac{y_B - y_A}{x_B - x_A} = \frac{\Delta y}{\Delta x} $$
Elle se lit aussi dans l'équation réduite $y = mx + p$ : plus $|m|$ est grand, plus la droite est raide. Une pente de 0,06 signifie qu'on monte de 6 cm par mètre parcouru horizontalement.

---

## Définition

### Définition précise

Soient $A(x_A;y_A)$ et $B(x_B;y_B)$ deux points distincts d'une droite non verticale.

> **Définition :** la pente (ou coefficient directeur) de la droite est
>
> $$ m = \frac{y_B - y_A}{x_B - x_A} = \frac{\Delta y}{\Delta x} $$

**Hypothèses :** $x_A \neq x_B$ (droite non parallèle à l'axe des ordonnées). Si $x_A = x_B$, la droite est verticale et sa pente n'est pas définie.

**Conclusion :** $m$ est indépendant du choix des deux points de la droite ; une droite horizontale a pour pente $0$ ; une droite croissante a $m > 0$, décroissante $m < 0$.

**Preuve (idée) :** dans l'équation réduite $y = mx + p$, on substitue les deux points : $y_B - y_A = (mx_B+p) - (mx_A+p) = m(x_B - x_A)$, d'où la formule.

---

## Pourquoi cette notion est-elle utile ?

- **Caractérise une droite** : la pente dit tout sur l'inclinaison ; deux droites parallèles ont la même pente, deux droites perpendiculaires ont des pentes opposées et inverses.
- **Lit une fonction affine** : dans $y = mx + p$, $m$ donne directement la vitesse de croissance.
- **Situation réelle** : pente d'une route (en %), dénivelé d'un sentier, rampe d'accès — toutes se résument à une variation verticale sur une variation horizontale.
- **Point de départ des conditions de parallélisme et de perpendicularité** : sans pente, impossible de les énoncer.

---

## Méthode

**1. Choisir deux points $A$ et $B$ de la droite** avec leurs coordonnées.

**2. Calculer les variations** $\Delta y = y_B - y_A$ (montée) et $\Delta x = x_B - x_A$ (avance horizontale).

**3. Diviser** : $m = \dfrac{\Delta y}{\Delta x}$. Garder le signe : une montée vers la droite donne $m>0$, une descente donne $m<0$.

**4. Vérifier que la droite n'est pas verticale** : si $x_A = x_B$, la pente n'existe pas.

**5. Vérifier avec l'équation réduite** : si l'on connaît $y = mx + p$, relire $m$ directement et comparer.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer la pente de la droite passant par $A(2;1)$ et $B(5;7)$.

**Résolution :**
1. $\Delta y = 7 - 1 = 6$ ; $\Delta x = 5 - 2 = 3$.
2. $m = \dfrac{6}{3} = 2$.

**Vérification :** quand $x$ augmente de 1, $y$ augmente de 2 : depuis $A(2;1)$, en allant vers $x=3$ on attend $y=3$, or $3 = 2\times 3 - 3$ et le point $(3;3)$ est bien aligné avec $A$ et $B$ (la droite a pour équation $y = 2x - 3$) ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une route monte de 120 m sur une distance horizontale de 2 km. Quelle est sa pente, exprimée en pourcentage ?

**Résolution :**
- Modélisation : la montée est $\Delta y = 120$ m, l'avancée horizontale $\Delta x = 2$ km $= 2000$ m. La pente est le rapport $\Delta y / \Delta x$.
- Calculs : $m = \dfrac{120}{2000} = 0{,}06$.
- En pourcentage : $0{,}06 = 6\%$.
- Vérification : sur 100 m horizontaux, la route monterait de 6 m, ce qui est une pente de montagne accessible (les routes à plus de 10 % sont exceptionnelles) ✓. La même pente s'écrit $m=0{,}06$ dans l'équation $y = mx+p$.

**Conclusion :** la route a une pente de 6 %.

---

## Erreurs fréquentes

- **Inverser le rapport** : écrire $\dfrac{\Delta x}{\Delta y}$ donnerait $0{,}5$ au lieu de $2$ dans l'exemple 1. La pente est la variation verticale divisée par la variation horizontale.
- **Mélanger l'ordre des points** : calculer $\dfrac{y_B-y_A}{x_A-x_B}$ donne l'opposé de la pente ; il faut le même ordre au numérateur et au dénominateur.
- **Diviser par zéro** : pour une droite verticale ($x_A = x_B$), la pente n'existe pas ; dire « pente infinie » est un abus de langage.
- **Confondre pente et angle** : $m=1$ ne veut pas dire « $90°$ » mais « $45°$ » ; $m$ est un rapport de longueurs, pas un angle.
- **Oublier les unités** : dans un problème contextualisé, $\Delta y$ et $\Delta x$ doivent être dans la même unité avant de diviser.

---

## À retenir

- $m = \dfrac{y_B - y_A}{x_B - x_A} = \dfrac{\Delta y}{\Delta x}$, avec $x_A \neq x_B$.
- Droite verticale : pas de pente ; droite horizontale : $m = 0$.
- $m$ est indépendant du choix des points : il caractérise la droite.
- La pente est l'outil de base des conditions de [parallélisme](parallelism-condition.md) et de [perpendicularité](perpendicularity-condition.md).

---

## Référentiel officiel

* **UAA :** `4UAA6`
* **Année :** 4e
* **Domaine :** Géométrie analytique
* **Type :** Formule

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Fonction affine](https://fr.wikipedia.org/wiki/Fonction_affine)
* [Khan Academy — Droites et fonctions linéaires](https://fr.khanacademy.org/math/algebre) (rechercher « coefficient directeur »)
* [Maths et tiques — Coefficient directeur d'une droite](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Fonction affine](linear-function.md)
- [Distance entre deux points](distance-two-points.md)
- [Condition de parallélisme](parallelism-condition.md)
- [Condition de perpendicularité](perpendicularity-condition.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
