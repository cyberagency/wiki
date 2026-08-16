# Formule quadratique

## Objectif d'apprentissage

Résoudre une équation du second degré $ax^2 + bx + c = 0$ à l'aide de la formule quadratique : identifier correctement les coefficients, calculer le discriminant, appliquer la formule et interpréter le nombre de solutions selon le signe du discriminant.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Discriminant](discriminant.md)
- [Propriétés des racines carrées](square-root-properties.md)

---

## En bref

Pour résoudre $ax^2 + bx + c = 0$ avec $a \neq 0$, on calcule $\Delta = b^2 - 4ac$ puis on applique la formule unique :
$$x = \frac{-b \pm \sqrt{\Delta}}{2a}$$
Le signe de $\Delta$ dit tout : deux solutions réelles si $\Delta > 0$, une seule si $\Delta = 0$, aucune si $\Delta < 0$.

---

## Définition

### Définition précise

Soit l'équation $ax^2 + bx + c = 0$ avec $a$, $b$, $c$ réels et $a \neq 0$.

**Hypothèses :** $a \neq 0$ (sinon l'équation n'est pas du second degré), coefficients réels.

**Conclusion :**
- si $\Delta = b^2 - 4ac > 0$ : deux solutions réelles $x_1 = \dfrac{-b + \sqrt{\Delta}}{2a}$ et $x_2 = \dfrac{-b - \sqrt{\Delta}}{2a}$ ;
- si $\Delta = 0$ : une solution double $x_0 = -\dfrac{b}{2a}$ ;
- si $\Delta < 0$ : aucune solution réelle.

**Preuve (idée) :** on factorise à l'aide de la mise sous forme canonique (identité remarquable du carré), ce qui conduit à $(2ax + b)^2 = \Delta$, puis on résout en distinguant le signe de $\Delta$.

---

## Pourquoi cette notion est-elle utile ?

- **Résoudre toute équation du second degré** : le discriminant et la formule quadratique donnent les solutions de façon systématique, sans essais ni tâtonnements.
- **Étudier les fonctions et les paraboles** : les solutions de $ax^2+bx+c=0$ sont les abscisses des points où la parabole coupe l'axe des abscisses ; le signe de $\Delta$ prédit le nombre de points d'intersection.
- **Modéliser le réel** : trajectoires de projectiles, zones d'aire donnée, bénéfices, distances de freinage — autant de situations décrites par une fonction du second degré.
- **Outil pour la suite** : résolution d'inéquations du second degré, étude de signe, dérivation de fonctions polynômes.

---

## Méthode

**1. Mettre l'équation sous la forme standard** $ax^2 + bx + c = 0$ (développer, transposer, réduire).

**2. Identifier les coefficients $a$, $b$, $c$** en respectant scrupuleusement les signes.

**3. Calculer le discriminant** $\Delta = b^2 - 4ac$.

**4. Appliquer la formule** $x = \dfrac{-b \pm \sqrt{\Delta}}{2a}$ (attention à bien diviser par $2a$, pas seulement par $2$).

**5. Vérifier** chaque solution en la remplaçant dans l'équation d'origine.

---

## Exemple 1 — Application directe

**Énoncé :** Résoudre $2x^2 - 7x + 3 = 0$.

**Résolution :**
1. Forme standard : $2x^2 - 7x + 3 = 0$, donc $a = 2$, $b = -7$, $c = 3$.
2. Discriminant : $\Delta = (-7)^2 - 4 \times 2 \times 3 = 49 - 24 = 25$.
3. $\Delta > 0$ : deux solutions.
   $$x = \frac{7 \pm \sqrt{25}}{2 \times 2} = \frac{7 \pm 5}{4}$$
   $$x_1 = \frac{7+5}{4} = 3, \qquad x_2 = \frac{7-5}{4} = \frac{1}{2}$$

**Vérification :** pour $x = 3$ : $2 \times 9 - 21 + 3 = 0$ ✓ ; pour $x = \tfrac12$ : $2 \times \tfrac14 - \tfrac72 + 3 = \tfrac12 - 3{,}5 + 3 = 0$ ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une balle est lancée verticalement depuis une hauteur de 25 m. Sa hauteur au-dessus du sol au temps $t$ (en secondes) vaut $h(t) = -5t^2 + 20t + 25$ (en mètres). Après combien de temps la balle touche-t-elle le sol ?

**Résolution :**
- Modélisation : le sol correspond à $h(t) = 0$. On résout $-5t^2 + 20t + 25 = 0$.
- Forme standard : $a = -5$, $b = 20$, $c = 25$.
- Discriminant : $\Delta = 20^2 - 4 \times (-5) \times 25 = 400 + 500 = 900$.
- Solutions :
  $$t = \frac{-20 \pm \sqrt{900}}{2 \times (-5)} = \frac{-20 \pm 30}{-10}$$
  $$t_1 = \frac{-20+30}{-10} = -1 \quad \text{(solution négative, à rejeter)}$$
  $$t_2 = \frac{-20-30}{-10} = 5 \ \text{s}$$
- Vérification : $h(5) = -5 \times 25 + 100 + 25 = -125 + 125 = 0$ ✓. La solution $t=-1$ s'explique par la modélisation (la parabole prolonge la trajectoire avant le lancement) mais n'a pas de sens physique ici.

**Conclusion :** la balle touche le sol après 5 secondes.

---

## Erreurs fréquentes

- **Diviser par $2$ au lieu de $2a$** : dans $x = \dfrac{-b\pm\sqrt{\Delta}}{2a}$, le dénominateur contient tout $2a$. Diviser seulement par $2$ double les solutions trouvées.
- **Oublier les signes des coefficients** : pour $2x^2-7x+3=0$, $b=-7$ ; écrire $b=7$ donne $\Delta = 49-24$ au lieu de $49-24$ (ici par chance identique, mais $x = \dfrac{-7\pm5}{4}$ donnerait les mauvaises solutions).
- **Écrire $\Delta = b^2 - 4a + c$** : le produit $4ac$ est un tout ; il faut $4 \times a \times c$.
- **Oublier le cas $\Delta = 0$** : une solution double n'est pas « deux solutions différentes ».
- **Appliquer la formule avec $a=0$** : si $a=0$, l'équation est du premier degré et se résout autrement.
- **Racine carrée de nombre négatif** : si $\Delta < 0$, l'équation n'a pas de solution réelle ; on n'écrit pas $\sqrt{\Delta}$.

---

## À retenir

- $\Delta = b^2 - 4ac$ ; formule : $x = \dfrac{-b \pm \sqrt{\Delta}}{2a}$.
- $\Delta > 0$ : 2 solutions ; $\Delta = 0$ : 1 solution double $-\dfrac{b}{2a}$ ; $\Delta < 0$ : aucune solution réelle.
- Réduire à la forme $ax^2+bx+c=0$ avant d'identifier $a$, $b$, $c$.
- Vérifier chaque solution par substitution.
- Les solutions sont les abscisses des intersections de la parabole avec l'axe des $x$.

---

## Référentiel officiel

* **UAA :** `4UAA5`
* **Année :** 4e
* **Domaine :** Algèbre
* **Type :** Formule

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Équation du second degré](https://fr.wikipedia.org/wiki/%C3%89quation_du_second_degr%C3%A9)
* [Khan Academy — Équations du second degré](https://fr.khanacademy.org/math/algebre) (rechercher « formule quadratique »)
* [Maths et tiques — Équations et inéquations du second degré](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Discriminant](discriminant.md)
- [Propriétés des racines carrées](square-root-properties.md)
- [Identités remarquables](remarkable-identities.md)
- [Règle du produit nul](zero-product-rule.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
