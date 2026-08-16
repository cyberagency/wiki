# Relation fondamentale trigonométrie

## Objectif d'apprentissage

Énoncer et démontrer la relation fondamentale de la trigonométrie $\sin^2\alpha + \cos^2\alpha = 1$, l'utiliser pour calculer le cosinus (ou le sinus) connaissant l'autre, et pour transformer des expressions trigonométriques.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)
- [Théorème de Pythagore](pythagorean-theorem.md)

---

## En bref

Pour tout angle $\alpha$ :
$$ \sin^2 \alpha + \cos^2 \alpha = 1 $$
C'est le théorème de Pythagore réécrit sur le cercle trigonométrique : le point d'angle $\alpha$ a pour coordonnées $(\cos\alpha; \sin\alpha)$ et se trouve sur le cercle unité, donc la somme des carrés de ses coordonnées vaut $1$. C'est l'identité la plus utilisée de toute la trigonométrie.

---

## Définition

### Définition précise

Soit $\alpha$ un angle quelconque.

> **Relation fondamentale :**
>
> $$ \sin^2 \alpha + \cos^2 \alpha = 1 $$

**Hypothèses :** $\alpha$ réel quelconque (la relation vaut en degrés comme en radians).

**Conclusion :** connaissant $\sin\alpha$, on obtient $\cos^2\alpha = 1 - \sin^2\alpha$, donc $\cos\alpha = \pm\sqrt{1-\sin^2\alpha}$, le signe étant donné par le quadrant du point sur le cercle. Idem pour $\sin\alpha$ connaissant $\cos\alpha$.

**Preuve (idée) :** sur le cercle trigonométrique, le point $M$ d'angle $\alpha$ a pour coordonnées $(\cos\alpha;\sin\alpha)$. Le triangle formé par $M$, l'origine et la projection de $M$ sur l'axe des abscisses est rectangle, et $OM = 1$ ; le théorème de Pythagore donne $(\cos\alpha)^2 + (\sin\alpha)^2 = 1^2$.

---

## Pourquoi cette notion est-elle utile ?

- **Compléter une valeur manquante** : on ne connaît souvent qu'un seul rapport trigonométrique ; la relation fondamentale donne l'autre.
- **Le signe, décidé par le quadrant** : sur le cercle trigonométrique, le signe de $\cos$ et $\sin$ dépend de la position de l'angle ; la relation donne la valeur absolue, le quadrant donne le signe.
- **Base des transformations trigonométriques** : pour simplifier ou démontrer des identités, on remplace $\sin^2\alpha$ par $1 - \cos^2\alpha$ ou l'inverse.
- **Découler les autres formules** : en divisant par $\cos^2\alpha$, on obtient $1 + \tan^2\alpha = \dfrac{1}{\cos^2\alpha}$, qui servira dans l'étude de la [tangente](tangent-definition.md).

---

## Méthode

**1. Écrire la relation** $\sin^2\alpha + \cos^2\alpha = 1$.

**2. Remplacer la valeur connue** (par exemple $\sin\alpha = \dfrac35$).

**3. Isoler l'inconnue** : $\cos^2\alpha = 1 - \sin^2\alpha$.

**4. Extraire la racine carrée** et choisir le signe : positif si le point est à droite de l'axe des ordonnées ($\alpha$ dans le premier ou le quatrième quadrant), négatif sinon.

**5. Vérifier** : la somme des carrés doit redonner exactement $1$ ; si l'angle est aigu, les deux rapports sont positifs.

---

## Exemple 1 — Application directe

**Énoncé :** Dans un triangle rectangle, $\sin\alpha = \dfrac35$ avec $\alpha$ aigu. Calculer $\cos\alpha$ et $\tan\alpha$.

**Résolution :**
1. Relation fondamentale : $\cos^2\alpha = 1 - \sin^2\alpha$.
2. $\cos^2\alpha = 1 - \left(\dfrac35\right)^2 = 1 - \dfrac{9}{25} = \dfrac{16}{25}$.
3. $\cos\alpha = \sqrt{\dfrac{16}{25}} = \dfrac45$ (signe $+$ car $\alpha$ est aigu).
4. $\tan\alpha = \dfrac{\sin\alpha}{\cos\alpha} = \dfrac{3/5}{4/5} = \dfrac34$.

**Vérification :** $\left(\dfrac35\right)^2 + \left(\dfrac45\right)^2 = \dfrac{9+16}{25} = \dfrac{25}{25} = 1$ ✓. Les valeurs $3$-$4$-$5$ correspondent à un triangle rectangle de cathètes 3 et 4 et d'hypoténuse 5, cohérent avec le triplet de Pythagore.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une échelle de 6 m appuyée contre un mur a son pied à 2,4 m du mur. On cherche l'angle $\theta$ que fait l'échelle avec le sol. Déterminer $\cos\theta$ par la relation fondamentale, puis $\theta$.

**Résolution :**
- Modélisation : triangle rectangle d'hypoténuse 6 et de côté adjacent (au sol) 2,4. On a d'abord $\sin\theta$ = opposé sur hypoténuse, mais on ne connaît pas le côté opposé ; on passe par la relation fondamentale et par $\cos\theta = \dfrac{2{,}4}{6} = 0{,}4$.
- Calculs :
  $$ \sin^2\theta = 1 - \cos^2\theta = 1 - (0{,}4)^2 = 1 - 0{,}16 = 0{,}84 $$
  $$ \sin\theta = \sqrt{0{,}84} \approx 0{,}917 \quad (\theta \text{ aigu, signe } +) $$
  Puis $\theta = \arccos(0{,}4) \approx 66{,}4°$.
- Vérification : $\sin^2\theta + \cos^2\theta = 0{,}84 + 0{,}16 = 1$ ✓ ; et avec $\cos\theta = 0{,}4$ et $\sin\theta \approx 0{,}917$, la hauteur atteinte est $6 \times 0{,}917 \approx 5{,}5$ m, qu'on peut aussi obtenir par Pythagore : $\sqrt{6^2 - 2{,}4^2} = \sqrt{36 - 5{,}76} = \sqrt{30{,}24} \approx 5{,}5$ m ✓.

**Conclusion :** l'échelle fait un angle d'environ $66°$ avec le sol.

---

## Erreurs fréquentes

- **Écrire $\sin\alpha + \cos\alpha = 1$** : la relation porte sur les carrés, jamais sur les valeurs elles-mêmes : $\sin 30° + \cos 30° \neq 1$.
- **Oublier le signe $\pm$ devant la racine** : $\cos\alpha = \sqrt{1-\sin^2\alpha}$ n'est vrai que si le cosinus est positif ; sinon on perd la bonne valeur.
- **Confondre $\sin^2\alpha$ et $\sin(\alpha^2)$** : $\sin^2\alpha = (\sin\alpha)^2$, ce n'est pas le sinus de $\alpha^2$.
- **Négliger les parenthèses** : pour $\alpha = 30°$, écrire $(\sin 30°)^2 = \dfrac14$, pas $\sin 30°^2$.
- **Appliquer la relation à un nombre au lieu d'un angle** : $\sin^2 x + \cos^2 x = 1$ vaut pour l'angle $x$, pas pour une valeur quelconque.

---

## À retenir

- $\sin^2\alpha + \cos^2\alpha = 1$, pour tout angle $\alpha$.
- Connaître $\sin\alpha$, on obtient $\cos\alpha$ au signe près : $\cos\alpha = \pm\sqrt{1-\sin^2\alpha}$ ; le quadrant fixe le signe.
- En divisant par $\cos^2\alpha$ : $1 + \tan^2\alpha = \dfrac{1}{\cos^2\alpha}$.
- C'est Pythagore appliqué au cercle trigonométrique.
- Prochaine étape : [Loi des sinus](law-of-sines.md) et [Loi des cosinus](law-of-cosines.md) pour les triangles quelconques.

---

## Référentiel officiel

* **UAA :** `4UAA3`
* **Année :** 4e
* **Domaine :** Trigonométrie
* **Type :** Identité

> FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Identité trigonométrique](https://fr.wikipedia.org/wiki/Identit%C3%A9_trigonom%C3%A9trique)
* [Khan Academy — Trigonométrie](https://fr.khanacademy.org/math/geometrie) (rechercher « relation fondamentale de la trigonométrie »)
* [Maths et tiques — Trigonométrie dans le triangle rectangle](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Définition du sinus](sine-definition.md)
- [Définition du cosinus](cosine-definition.md)
- [Définition de la tangente](tangent-definition.md)
- [Théorème de Pythagore](pythagorean-theorem.md)
- [Identités trigonométriques](trigonometric-identities.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
