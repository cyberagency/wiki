# Formules d'addition trigonométrique

> **Statut curriculaire :** cette page est conservée comme **complément/enrichissement**. Le programme 5GUAA5 précise que les formules d’addition et d’angles doubles ne sont pas au programme. Elle ne doit donc pas être présentée comme un attendu officiel de cette UAA.

## Objectif d'apprentissage

Calculer le sinus, le cosinus et la tangente d'une somme ou d'une différence d'angles à l'aide des formules d'addition, et calculer des valeurs exactes remarquables ou des rapports trigonométriques d'angles composés.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)
- [Définition de la tangente](tangent-definition.md)
- [Relation fondamentale de la trigonométrie](fundamental-trig-identity.md)
- [Identités trigonométriques](trigonometric-identities.md)

---

## En bref

Les formules d'addition expriment $\sin(a \pm b)$, $\cos(a \pm b)$ et $\tan(a \pm b)$ à partir des sinus, cosinus et tangentes de $a$ et $b$ pris séparément. Elles permettent de calculer des valeurs exactes comme $\cos 75°$ ou $\sin \dfrac{\pi}{12}$, inaccessibles avec les seuls angles remarquables.

---

## Définition

### Formules d'addition

> Pour tous réels $a$ et $b$ :
>
> $$ \sin(a+b) = \sin a \cos b + \cos a \sin b $$
> $$ \sin(a-b) = \sin a \cos b - \cos a \sin b $$
> $$ \cos(a+b) = \cos a \cos b - \sin a \sin b $$
> $$ \cos(a-b) = \cos a \cos b + \sin a \sin b $$

> Pour tous $a$, $b$ tels que $\cos a \neq 0$, $\cos b \neq 0$ et $1 - \tan a \tan b \neq 0$ :
>
> $$ \tan(a+b) = \frac{\tan a + \tan b}{1 - \tan a \tan b} $$

**Formules qui en découlent :** en prenant $b = a$, on obtient les formules du double angle : $\sin(2a) = 2\sin a \cos a$ et $\cos(2a) = \cos^2 a - \sin^2 a$.

---

## Pourquoi cette notion est-elle utile ?

- **Valeurs exactes :** $\cos 75°$, $\sin 15°$, $\sin \dfrac{\pi}{12}$ se calculent sans calculatrice à partir de $30°$, $45°$ et $60°$.
- **Vérification de valeurs :** on contrôle un résultat approché de calculatrice en le comparant à une forme exacte.
- **Trigonométrie du triangle :** dans un triangle où deux angles sont connus par leurs rapports, le troisième se calcule via $\sin(a+b)$.
- **Base de la suite :** les formules du double angle et les identités de la 6e (fonctions trigonométriques dérivées, équations) en dérivent.

---

## Méthode

**1. Décomposer l'angle** en somme ou différence d'angles remarquables ($30°$, $45°$, $60°$) ou d'angles dont les rapports sont connus.
**2. Choisir la formule** : $\sin(a\pm b)$ ou $\cos(a\pm b)$ selon la fonction demandée, en respectant le signe du membre de gauche.
**3. Remplacer** chaque sinus/cosinus par sa valeur exacte.
**4. Simplifier** l'expression (radicaux, fractions) et, si nécessaire, retrouver les cosinus inconnus grâce à la relation fondamentale.
**5. Vérifier** avec une valeur numérique (calculatrice ou encadrement connu).

---

## Exemple 1 — Application directe

**Énoncé :** Calculer la valeur exacte de $\cos 75°$.

**Résolution :**
- Décomposition : $75° = 45° + 30°$.
- Formule du cosinus d'une somme : $\cos(45°+30°) = \cos 45° \cos 30° - \sin 45° \sin 30°$.
- Valeurs : $\cos 45° = \dfrac{\sqrt2}{2}$, $\cos 30° = \dfrac{\sqrt3}{2}$, $\sin 45° = \dfrac{\sqrt2}{2}$, $\sin 30° = \dfrac12$.
- Calcul : $\cos 75° = \dfrac{\sqrt2}{2} \cdot \dfrac{\sqrt3}{2} - \dfrac{\sqrt2}{2} \cdot \dfrac12 = \dfrac{\sqrt6 - \sqrt2}{4}$.
- Vérification : $\dfrac{\sqrt6 - \sqrt2}{4} \approx \dfrac{2{,}449 - 1{,}414}{4} \approx 0{,}259$, et la calculatrice donne $\cos 75° \approx 0{,}259$ : cohérent.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Dans un triangle, deux angles aigus $\alpha$ et $\beta$ vérifient $\sin \alpha = \dfrac{3}{5}$ et $\sin \beta = \dfrac{5}{13}$. Calculer $\sin(\alpha + \beta)$.

**Résolution :**
- Modélisation : on cherche le sinus de la somme ; il faut d'abord les cosinus.
- Calculs des cosinus (angles aigus, donc positifs) : $\cos \alpha = \sqrt{1 - \frac{9}{25}} = \dfrac{4}{5}$ et $\cos \beta = \sqrt{1 - \frac{25}{169}} = \dfrac{12}{13}$.
- Formule : $\sin(\alpha+\beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta = \dfrac{3}{5}\cdot\dfrac{12}{13} + \dfrac{4}{5}\cdot\dfrac{5}{13} = \dfrac{36}{65} + \dfrac{20}{65} = \dfrac{56}{65}$.
- Vérification : $\alpha \approx 36{,}9°$, $\beta \approx 22{,}6°$, donc $\sin(\alpha+\beta) \approx \sin 59{,}5° \approx 0{,}862$, et $\dfrac{56}{65} \approx 0{,}862$ : les valeurs coïncident.

---

## Erreurs fréquentes

- **Erreur de signe sur $\cos(a+b)$** — c'est $\cos a \cos b - \sin a \sin b$ (le signe moins est le plus souvent oublié).
- **Écrire $\sin(a+b) = \sin a + \sin b$** — les formules mélangent sinus et cosinus ; aucune distributivité n'existe.
- **Confondre les deux formules du cosinus** — $\cos(a+b)$ et $\cos(a-b)$ ne diffèrent que par le signe du terme en sinus.
- **Oublier les conditions de $\tan(a+b)$** — il faut $\cos a \neq 0$, $\cos b \neq 0$ et $1 - \tan a \tan b \neq 0$.
- **Mélanger degrés et radians** — $\sin(45° + 30°)$ et $\sin(\frac{\pi}{4} + \frac{\pi}{6})$ sont identiques ; ne pas écrire $\sin(45 + 30)$ avec des degrés et des radians.

---

## À retenir

- **Sinus :** $\sin(a\pm b) = \sin a \cos b \pm \cos a \sin b$.
- **Cosinus :** $\cos(a\pm b) = \cos a \cos b \mp \sin a \sin b$.
- **Tangente :** $\tan(a+b) = \dfrac{\tan a + \tan b}{1 - \tan a \tan b}$, avec ses conditions de validité.
- Piège majeur : le signe dans $\cos(a+b)$ et le double produit croisé (jamais $\sin a + \sin b$).
- Prolongement : $b = a$ donne $\sin 2a = 2\sin a \cos a$ → [Identités trigonométriques](trigonometric-identities.md).

---

## Référentiel officiel

* **UAA :** `5GUAA5`, `5SUAA5` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Trigonométrie
* **Type :** Formule

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique

À vérifier contre le programme d'orientation.

---

## Ressources complémentaires

- [Wikipédia — Identité trigonométrique](https://fr.wikipedia.org/wiki/Identité_trigonométrique)
- [Khan Academy fr — (rechercher « Formules d'addition trigonométrique »)](https://fr.khanacademy.org)
- [Maths-et-tiques — (rechercher « Trigonométrie »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Identités trigonométriques](trigonometric-identities.md)
- [Périodicité des fonctions trigonométriques](trig-periodicity.md)
- [Relation fondamentale de la trigonométrie](fundamental-trig-identity.md)
- [Théorème des sinus](law-of-sines.md)
- [Théorème de Pythagore](pythagorean-theorem.md)

---

## Retour

[Vue d'ensemble](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
