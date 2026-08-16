# Discriminant

## Objectif d'apprentissage

Calculer le discriminant $\Delta = b^2 - 4ac$ d'un trinôme $ax^2+bx+c$, en déduire le nombre de racines réelles de l'équation $ax^2+bx+c=0$, et déterminer les racines lorsqu'elles existent en utilisant la formule quadratique.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Identités remarquables](remarkable-identities.md)
- [Propriétés des racines carrées](square-root-properties.md)
- [Règles d'équivalence des équations](equation-equivalence-rules.md)

---

## En bref

Pour un trinôme $ax^2+bx+c$ ($a\neq 0$), le discriminant $\Delta = b^2 - 4ac$ résume, par son signe seulement, le nombre de racines réelles de l'équation $ax^2+bx+c=0$ : deux si $\Delta>0$, une seule si $\Delta=0$, aucune si $\Delta<0$. C'est l'« aiguille du compte-tours » de l'équation du second degré : on sait immédiatement à quoi s'attendre avant même de résoudre.

---

## Définition

### Définition précise

Soit le trinôme $ax^2+bx+c$ avec $a$, $b$, $c$ réels et $a\neq 0$.

> **Définition :** le discriminant du trinôme est le nombre
>
> $$ \Delta = b^2 - 4ac $$

**Hypothèses :** $a\neq 0$ (sinon l'expression n'est pas du second degré et le discriminant n'a pas de sens) ; coefficients réels.

**Conclusion :** le signe de $\Delta$ détermine le nombre de racines réelles de $ax^2+bx+c=0$ :

- $\Delta > 0$ : deux racines réelles distinctes ;
- $\Delta = 0$ : une racine réelle double ;
- $\Delta < 0$ : aucune racine réelle.

**Preuve (idée) :** la mise sous forme canonique donne $(2ax+b)^2 = \Delta$. Comme un carré réel ne peut pas être négatif, $\Delta<0$ interdit toute racine ; $\Delta=0$ force $2ax+b=0$ ; $\Delta>0$ donne $2ax+b = \pm\sqrt{\Delta}$, soit deux valeurs.

---

## Pourquoi cette notion est-elle utile ?

- **Évite les essais** : au lieu de tester des valeurs pour deviner si une équation a des solutions, un seul calcul de $\Delta$ répond.
- **Commande la formule quadratique** : $x = \dfrac{-b\pm\sqrt{\Delta}}{2a}$ ne s'applique que selon le signe de $\Delta$, et le discriminant en est la pièce centrale.
- **Outil d'étude de signe** : le signe du trinôme et la position de la parabole par rapport à l'axe des abscisses dépendent entièrement du signe de $\Delta$ (et de $a$).
- **Questions de paramètre** : des problèmes demandent « pour quelle valeur de $m$ l'équation a-t-elle une seule solution ? » — la réponse est toujours une condition sur $\Delta$.

---

## Méthode

**1. Mettre l'équation sous la forme standard** $ax^2+bx+c=0$ (développer, transposer, réduire).

**2. Identifier $a$, $b$, $c$** avec leurs signes : pour $2x^2-7x+3=0$, on a $b=-7$, pas $7$.

**3. Calculer** $\Delta = b^2 - 4ac$ en respectant l'ordre : le carré de $b$, moins le produit $4\cdot a\cdot c$.

**4. Lire le signe de $\Delta$** : c'est lui qui décide du nombre de solutions, pas l'apparence de l'équation.

**5. Si $\Delta \geq 0$, appliquer** $x = \dfrac{-b\pm\sqrt{\Delta}}{2a}$ ; si $\Delta<0$, conclure qu'il n'y a pas de racine réelle sans écrire $\sqrt{\Delta}$.

---

## Exemple 1 — Application directe

**Énoncé :** Résoudre $x^2 - 5x + 6 = 0$ en commençant par le discriminant.

**Résolution :**
1. Forme standard : $a=1$, $b=-5$, $c=6$.
2. Discriminant : $\Delta = (-5)^2 - 4\times 1\times 6 = 25 - 24 = 1$.
3. $\Delta > 0$ : deux racines distinctes.
4. Racines : $x = \dfrac{5\pm\sqrt{1}}{2\times 1} = \dfrac{5\pm 1}{2}$, donc $x_1 = 3$ et $x_2 = 2$.

**Vérification :** pour $x=3$ : $9-15+6=0$ ✓ ; pour $x=2$ : $4-10+6=0$ ✓. Et $x^2-5x+6=(x-3)(x-2)$ confirme les deux racines.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Pour quelle(s) valeur(s) du paramètre $m$ l'équation $x^2 + mx + 9 = 0$ admet-elle une unique solution réelle ?

**Résolution :**
- Modélisation : une unique solution réelle s'obtient exactement quand $\Delta = 0$. Ici $a=1$, $b=m$, $c=9$.
- Calculs : $\Delta = m^2 - 4\times 1\times 9 = m^2 - 36$.
- On impose $\Delta = 0$ : $m^2 - 36 = 0$, donc $m^2 = 36$, d'où $m = 6$ ou $m = -6$.
- Vérification : pour $m=6$, $x^2+6x+9 = (x+3)^2$ a pour racine double $-3$ ✓ ; pour $m=-6$, $x^2-6x+9 = (x-3)^2$ a pour racine double $3$ ✓. Sans le discriminant, il faudrait essayer toutes les valeurs de $m$ une à une.

**Conclusion :** l'équation admet une unique solution pour $m=6$ et pour $m=-6$.

---

## Erreurs fréquentes

- **Écrire $\Delta = b^2 - 4a + c$** : $4ac$ est un produit complet ; il faut $4\times a \times c$, pas $4a + c$.
- **Oublier le signe de $b$** : pour $x^2-5x+6=0$, écrire $b=5$ donne $25-24$ par chance, mais remplacer $b$ par $5$ dans $x=\dfrac{-b\pm\sqrt{\Delta}}{2a}$ changerait les racines.
- **Confondre $\Delta>0$ et $\Delta<0$** : plus le discriminant est petit, moins il y a de racines — c'est le contraire de l'intuition « beaucoup de solutions ».
- **Écrire $\sqrt{\Delta}$ quand $\Delta<0$** : $\sqrt{-8}$ n'est pas un nombre réel ; on conclut simplement « pas de racine réelle ».
- **Appliquer la formule avec $a=0$** : si $a=0$, l'équation est du premier degré et le discriminant ne s'applique pas.

---

## À retenir

- $\Delta = b^2 - 4ac$ ; $\Delta > 0$ : deux racines, $\Delta = 0$ : une racine double, $\Delta < 0$ : aucune.
- Le signe de $\Delta$ décide tout ; la valeur numérique ne sert qu'à calculer les racines quand $\Delta \geq 0$.
- Toujours réduire à la forme $ax^2+bx+c=0$ avant d'identifier $a$, $b$, $c$.
- Le discriminant est la porte d'entrée de la [Formule quadratique](quadratic-formula.md) : une fois $\Delta$ calculé, on applique la formule.

---

## Référentiel officiel

* **UAA :** `4UAA5`
* **Année :** 4e
* **Domaine :** Algèbre
* **Type :** Outil

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Discriminant](https://fr.wikipedia.org/wiki/Discriminant)
* [Wikipédia — Équation du second degré](https://fr.wikipedia.org/wiki/%C3%89quation_du_second_degr%C3%A9)
* [Khan Academy — Équations du second degré](https://fr.khanacademy.org/math/algebre) (rechercher « discriminant »)
* [Maths et tiques — Équations et inéquations du second degré](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Formule quadratique](quadratic-formula.md)
- [Identités remarquables](remarkable-identities.md)
- [Règle du produit nul](zero-product-rule.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
