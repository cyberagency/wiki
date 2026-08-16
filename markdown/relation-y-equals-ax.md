# Relation y = a x

## Objectif d'apprentissage

Reconnaître une relation de proportionnalité directe de la forme $y = ax$, déterminer le coefficient $a$ à partir d'un couple de valeurs, compléter des tableaux et des graphiques, et résoudre des problèmes de proportionnalité en exploitant le coefficient.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Proportionnalité directe](direct-proportionality.md)
- [Règles d'équivalence des équations](equation-equivalence-rules.md)

---

## En bref

Deux grandeurs sont en proportionnalité directe quand l'une s'obtient en multipliant l'autre par un nombre constant $a$ : $y = ax$. Le nombre $a$ est le coefficient de proportionnalité : $a = \dfrac{y}{x}$. Le graphique est une droite passant par l'origine ; si $x$ double, $y$ double.

---

## Définition

### Définition précise

**Relation de proportionnalité directe :** une grandeur $y$ est proportionnelle à une grandeur $x$ s'il existe un nombre $a$ tel que, pour tous les couples de valeurs $(x, y)$ :
$$y = a\,x$$

**Le coefficient $a$ :** pour tout couple de valeurs avec $x \neq 0$,
$$a = \dfrac{y}{x}$$
Il s'exprime dans l'unité de $y$ divisée par l'unité de $x$ (par exemple €/kg, km/h).

**Tableau :** un tableau de valeurs de $y = ax$ est un tableau de proportionnalité : les produits en croix sont égaux ($x_1 \times y_2 = x_2 \times y_1$).

**Graphique :** les points de coordonnées $(x; y)$ sont alignés sur une droite passant par l'origine $(0; 0)$, car $x = 0$ donne $y = 0$. Si $a > 0$, $y$ augmente quand $x$ augmente ; si $a < 0$, $y$ diminue.

**Propriété clé :** si $x$ est multiplié par un facteur $t$, alors $y$ est multiplié par le même facteur $t$ : $y = a\,x \Rightarrow y' = a\,(t\,x) = t\,(a\,x) = t\,y$.

---

## Pourquoi cette notion est-elle utile ?

- **Modéliser des situations réelles** : prix à l'unité ($y = 2{,}5x$ € pour $x$ kg de pommes), distance à vitesse constante ($d = v\,t$), conversion de monnaies ou d'unités ($y = 2{,}54x$ cm pour $x$ pouces), masse volumique ($m = \rho\,V$).
- **Prédire et interpoler** : connaître $a$ permet de calculer $y$ pour n'importe quelle valeur de $x$, y compris celles absentes du tableau.
- **Lire un graphique** : une droite passant par l'origine annonce immédiatement une proportionnalité, sans calcul.
- **Préparer la suite** : $y = ax$ est la fonction linéaire, cas particulier de la fonction du premier degré $y = ax + b$ (avec $b = 0$) ; le coefficient $a$ deviendra la pente de la droite.

---

## Méthode

1. **Vérifier la proportionnalité** : calculer les quotients $\dfrac{y}{x}$ pour plusieurs couples ; s'ils sont tous égaux, la relation est $y = ax$.
2. **Déterminer le coefficient** : $a = \dfrac{y}{x}$ à partir d'un couple de valeurs ($x \neq 0$).
3. **Écrire la relation** $y = ax$.
4. **Compléter le tableau** : multiplier $x$ par $a$ pour obtenir $y$ ; diviser $y$ par $a$ pour obtenir $x$ (règle d'équivalence : $x = \dfrac{y}{a}$).
5. **Vérifier** : produits en croix égaux, et points du graphique alignés avec l'origine.

---

## Exemple 1 — Application directe

**Énoncé :** La relation est $y = 3x$. Compléter le tableau pour $x = 2$, $x = 5$, $x = 0$, $x = 10$, puis déterminer $x$ tel que $y = 27$.

**Résolution :**
1. $x = 2$ : $y = 3 \times 2 = 6$.
2. $x = 5$ : $y = 3 \times 5 = 15$.
3. $x = 0$ : $y = 3 \times 0 = 0$ (l'origine).
4. $x = 10$ : $y = 3 \times 10 = 30$.
5. Pour $y = 27$ : $27 = 3x$, donc $x = \dfrac{27}{3} = 9$.

**Vérification :** les quotients $\dfrac{6}{2} = 3$, $\dfrac{15}{5} = 3$, $\dfrac{30}{10} = 3$ sont tous égaux au coefficient ; $3 \times 9 = 27$, donc le couple $(9; 27)$ convient.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une voiture roule à vitesse constante de $90$ km/h. Quelle distance parcourt-elle en $2{,}5$ h ? Combien de temps lui faut-il pour parcourir $540$ km ?

**Résolution :**
- Modélisation : à vitesse constante, la distance est proportionnelle au temps : $d = 90 \times t$, avec $d$ en km et $t$ en heures.
- Calculs :
  - en $2{,}5$ h : $d = 90 \times 2{,}5 = 225$ km ;
  - pour $540$ km : $540 = 90 \times t$, donc $t = \dfrac{540}{90} = 6$ h.
- Vérification : la vitesse moyenne se retrouve dans chaque cas : $\dfrac{225}{2{,}5} = 90$ et $\dfrac{540}{6} = 90$ ; le coefficient est bien constant.

**Conclusion :** la voiture parcourt $225$ km en $2{,}5$ h et met $6$ h pour $540$ km.

---

## Erreurs fréquentes

- **Confondre $y = ax$ et $y = ax + b$** : la droite de $y = ax$ passe par l'origine ; dès qu'elle ne la traverse pas, la relation n'est pas une proportionnalité directe.
- **Prendre $a = \dfrac{x}{y}$** : le coefficient est $\dfrac{y}{x}$ ; par exemple pour $y = 3x$, on a $a = 3$, pas $\dfrac13$.
- **Multiplier au lieu de diviser pour retrouver $x$** : de $y = ax$ on tire $x = \dfrac{y}{a}$, pas $x = a\,y$.
- **Croire que la proportionnalité signifie une somme constante** : $y = ax$ dit que $y$ et $x$ changent dans le même rapport, pas que $x + y$ reste fixe.
- **Tracer une droite qui ne passe pas par l'origine** : la relation $y = ax$ exige le point $(0; 0)$ ; un alignement qui l'évite signale une erreur de calcul ou une fonction affine.
- **Appliquer la proportionnalité à une situation non linéaire** : l'aire d'un carré $A = x^2$ n'est pas proportionnelle au côté.

---

## À retenir

- $y = ax$ : $y$ est proportionnel à $x$, avec $a = \dfrac{y}{x}$ constant.
- Graphique : droite passant par l'origine ; si $x$ double, $y$ double.
- Tableau : produits en croix égaux.
- Pour retrouver $x$ : $x = \dfrac{y}{a}$ (règle d'équivalence).
- La fonction linéaire $y = ax$ est le cas $b = 0$ de la fonction du premier degré.

---

## Référentiel officiel

* **Année du référentiel :** `S2`
* **Année :** 2e
* **Domaine :** Grandeurs et relations (Champ 2)
* **Type :** Relation

> FWB : Référentiel du tronc commun — Mathématiques (2e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Proportionnalité](https://fr.wikipedia.org/wiki/Proportionnalit%C3%A9)
* [Wikipédia — Fonction linéaire](https://fr.wikipedia.org/wiki/Fonction_lin%C3%A9aire)
* [Khan Academy — Les proportions](https://fr.khanacademy.org) (rechercher « proportionnalité »)
* [Maths et tiques — Proportionnalité](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Fonction du premier degré](linear-function.md)
- [Formule de la pente](slope-formula.md)
- [Proportionnalité directe](direct-proportionality.md)
- [Propriétés des agrandissements et réductions](scaling-properties.md)

---

## Retour

[Vue d'ensemble 2e](year-2-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
