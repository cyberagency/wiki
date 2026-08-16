# Propriétés des racines carrées

## Objectif d'apprentissage

Simplifier une racine carrée en extrayant les carrés parfaits, appliquer les propriétés du produit et du quotient des racines, et éviter le piège de l'« addition » des racines en distinguant ce qui est permis de ce qui ne l'est pas.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés des puissances](power-properties.md)
- [Distributivité](distributivity.md)
- [Nombres irrationnels](irrational-numbers.md)

---

## En bref

La racine carrée se distribue sur le produit et le quotient, mais **pas** sur la somme :
$$\sqrt{ab} = \sqrt{a}\,\sqrt{b}, \qquad \sqrt{\frac{a}{b}} = \frac{\sqrt{a}}{\sqrt{b}}, \qquad \text{mais } \sqrt{a+b} \neq \sqrt{a}+\sqrt{b}$$
Simplifier une racine, c'est en extraire les facteurs qui sont des carrés parfaits : $\sqrt{72} = 6\sqrt{2}$.

---

## Définition

### Définition précise

Soit $a \geq 0$. La racine carrée de $a$ est l'unique nombre positif dont le carré vaut $a$, noté $\sqrt{a}$.

**Propriétés de calcul** (pour $a$, $b$ positifs) :

$$ (\sqrt{a})^2 = a \quad \text{et} \quad \sqrt{a^2} = a \ \ (a \geq 0) $$
$$ \sqrt{a \cdot b} = \sqrt{a} \cdot \sqrt{b} \quad (a \geq 0, \ b \geq 0) $$
$$ \sqrt{\frac{a}{b}} = \frac{\sqrt{a}}{\sqrt{b}} \quad (a \geq 0, \ b > 0) $$

**Hypothèses :** tous les radicandes sont positifs ou nuls ; le dénominateur d'un quotient est strictement positif. Sans ces conditions, les propriétés n'ont pas de sens (la racine d'un nombre négatif n'existe pas en 3e).

**Preuve (idée) :** pour $\sqrt{ab} = \sqrt{a}\,\sqrt{b}$, on élève le membre de droite au carré : $(\sqrt{a}\,\sqrt{b})^2 = (\sqrt{a})^2(\sqrt{b})^2 = ab$. Le produit $\sqrt{a}\,\sqrt{b}$ est positif et son carré vaut $ab$ : c'est bien $\sqrt{ab}$. Le quotient se prouve de la même façon.

---

## Pourquoi cette notion est-elle utile ?

- **Simplifier les longueurs issues de Pythagore** : $d = \sqrt{52} = 2\sqrt{13}$ se manipule et se compare mieux que $\sqrt{52}$.
- **Faire des calculs exacts avant l'approximation** : on retarde l'arrondi pour ne perdre aucune précision.
- **Alimenter les chapitres suivants** : identités remarquables ($(\sqrt{2}+1)^2$), résolution d'équations, puis trigonométrie et analyse.
- **Éviter des résultats faussés** : connaître le piège de l'addition protège des erreurs du type $\sqrt{9+16}=3+4$, très fréquentes.

---

## Méthode

**1. Vérifier que les radicandes sont positifs** avant toute transformation.

**2. Simplifier une racine** : décomposer le radicande en un produit contenant le plus grand carré parfait possible. Ex. $72 = 36 \times 2$.

**3. Appliquer $\sqrt{ab} = \sqrt{a}\sqrt{b}$** : sortir le carré parfait de la racine. $\sqrt{72} = \sqrt{36}\sqrt{2} = 6\sqrt{2}$.

**4. Traiter un quotient** : soit appliquer $\sqrt{\frac{a}{b}} = \frac{\sqrt{a}}{\sqrt{b}}$, soit simplifier d'abord la fraction. Ex. $\sqrt{\frac{18}{2}} = \sqrt{9} = 3$.

**5. Additionner des racines semblables** : $5\sqrt{2} + 3\sqrt{2} = 8\sqrt{2}$ (comme des termes de même « partie irrationnelle »), mais jamais $\sqrt{a}+\sqrt{b}$ « en une seule racine ».

**6. Contrôler** : réélever le résultat au carré pour retomber sur le radicande de départ.

---

## Exemple 1 — Application directe

**Énoncé :** Simplifier l'expression $E = \sqrt{72} + \sqrt{18}$.

**Résolution :**
1. $\sqrt{72} = \sqrt{36 \times 2} = \sqrt{36}\,\sqrt{2} = 6\sqrt{2}$ car $36$ est un carré parfait.
2. $\sqrt{18} = \sqrt{9 \times 2} = \sqrt{9}\,\sqrt{2} = 3\sqrt{2}$ car $9$ est un carré parfait.
3. $E = 6\sqrt{2} + 3\sqrt{2} = 9\sqrt{2}$.

**Vérification :** $(9\sqrt{2})^2 = 81 \times 2 = 162$. D'autre part $(\sqrt{72}+\sqrt{18})^2 = 72 + 18 + 2\sqrt{72 \times 18} = 90 + 2\sqrt{1296} = 90 + 2 \times 36 = 162$ ✓. Numériquement : $\sqrt{72} \approx 8{,}49$ et $\sqrt{18} \approx 4{,}24$, somme $\approx 12{,}73$, égale à $9\sqrt{2} \approx 12{,}73$ ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un panneau rectangulaire mesure $6$ dm de long et $4$ dm de large. Calculer la longueur exacte de sa diagonale, sous forme simplifiée, puis donner une valeur approchée au dixième de décimètre.

**Résolution :**
- Modélisation : la diagonale $d$ est l'hypoténuse du triangle rectangle de cathètes $6$ dm et $4$ dm. Par Pythagore : $d^2 = 6^2 + 4^2$.
- Calculs :
  $$d^2 = 36 + 16 = 52$$
  $$d = \sqrt{52} = \sqrt{4 \times 13} = \sqrt{4}\,\sqrt{13} = 2\sqrt{13}\ \text{dm}$$
  $$d \approx 2 \times 3{,}6055\ldots \approx 7{,}2\ \text{dm}$$
- Vérification : $(2\sqrt{13})^2 = 4 \times 13 = 52 = 6^2 + 4^2$ ✓. La diagonale ($\approx 7{,}2$ dm) est bien plus grande que chaque côté ($6$ dm et $4$ dm) et plus petite que leur somme ($10$ dm) : ordre de grandeur plausible.

**Conclusion :** la diagonale mesure exactement $2\sqrt{13}$ dm, soit environ $7{,}2$ dm. La forme simplifiée $2\sqrt{13}$ permet de calculer sans arrondir en cours de route.

---

## Erreurs fréquentes

- **Écrire $\sqrt{a+b} = \sqrt{a}+\sqrt{b}$** : contre-exemple immédiat, $\sqrt{9+16} = \sqrt{25} = 5$, alors que $3+4=7$ : l'égalité est fausse. Les racines ne se distribuent pas sur l'addition.
- **Oublier que $\sqrt{a^2} = a$ n'est vrai que pour $a \geq 0$** : $\sqrt{(-3)^2} = \sqrt{9} = 3$, pas $-3$.
- **Laisser un carré parfait dans la racine** : $\sqrt{72} = \sqrt{36 \times 2}$ doit devenir $6\sqrt{2}$, pas rester $\sqrt{72}$.
- **Utiliser $\sqrt{\frac{a}{b}} = \frac{\sqrt{a}}{\sqrt{b}}$ avec $b=0$** : la division par zéro est interdite ; il faut $b > 0$.
- **Simplifier trop tôt** : remplacer $\sqrt{2}$ par $1{,}41$ en début de calcul accumule les erreurs d'arrondi ; garder la valeur exacte jusqu'à la fin.

---

## À retenir

- $\sqrt{a}$ existe si $a \geq 0$, et $\sqrt{a} \geq 0$ ; $(\sqrt{a})^2 = a$ ; $\sqrt{a^2} = a$ pour $a \geq 0$.
- $\sqrt{ab} = \sqrt{a}\,\sqrt{b}$ et $\sqrt{\dfrac{a}{b}} = \dfrac{\sqrt{a}}{\sqrt{b}}$.
- $\sqrt{a+b} \neq \sqrt{a} + \sqrt{b}$ : c'est le piège à éviter absolument.
- Simplifier : extraire les carrés parfaits ($\sqrt{72} = 6\sqrt{2}$).
- On n'additionne que des racines de même partie : $6\sqrt{2} + 3\sqrt{2} = 9\sqrt{2}$.
- La racine d'un entier non carré parfait est un nombre irrationnel.

---

## Référentiel officiel

* **Année du référentiel :** `S3`
* **Année :** 3e
* **Domaine :** Arithmétique (Champ 3)
* **Type :** Propriété

> FWB : Référentiel du tronc commun — Mathématiques (3e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Racine carrée](https://fr.wikipedia.org/wiki/Racine_carr%C3%A9e)
* [Khan Academy — Algèbre](https://fr.khanacademy.org/math/algebra) (rechercher « simplification de racines carrées »)
* [Maths et tiques — Racine carrée](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Nombres irrationnels](irrational-numbers.md)
- [Théorème de Pythagore](pythagorean-theorem.md)
- [Propriétés des puissances](power-properties.md)
- [Identités remarquables](remarkable-identities.md)

---

## Retour

[Vue d'ensemble 3e](year-3-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
