# Logarithme et exponentielle réciproques

## Objectif d'apprentissage

Exploiter la réciprocité entre fonction exponentielle et fonction logarithme pour simplifier des expressions ($e^{\ln x}$, $\ln(e^x)$), résoudre des équations exponentielles et logarithmiques, et interpréter la symétrie des graphes.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés exponentielles](exponential-properties.md)
- [Propriétés logarithmiques](logarithm-properties.md)
- [Propriétés des fonctions de référence](reference-functions.md)

---

## En bref

La fonction $x\mapsto e^x$ (exponentielle) et la fonction $x\mapsto \ln x$ (logarithme népérien) sont réciproques l'une de l'autre : appliquer l'une après l'autre annule l'effet de la première. Plus généralement, $a^x$ et $\log_a x$ sont réciproques pour toute base $a>0$, $a\neq 1$.

---

## Définition

### Définition précise

Soit $a>0$, $a\neq 1$. Les fonctions $f(x)=a^x$ (définie sur $\mathbb R$) et $g(x)=\log_a x$ (définie sur $\mathbb R_0^+$) sont réciproques :

> $$ \log_a(a^x) = x \quad \text{pour tout } x\in\mathbb R, \qquad a^{\log_a x} = x \quad \text{pour tout } x>0 $$

Pour la base $e$ (logarithme népérien) :

> $$ \ln(e^x)=x, \qquad e^{\ln x}=x $$

**Hypothèses :** $x>0$ dans $e^{\ln x}$ ; $x\in\mathbb R$ dans $\ln(e^x)$.
**Conclusion :** la composition des deux fonctions dans un sens ou dans l'autre redonne la variable de départ.
**Conséquence graphique :** les graphes de $y=a^x$ et $y=\log_a x$ sont symétriques par rapport à la droite $y=x$ ; le domaine de l'une est l'image de l'autre.

---

## Pourquoi cette notion est-elle utile ?

- Elle fournit la technique de résolution des équations exponentielles : $e^{2x}=7$ devient $2x=\ln 7$.
- Elle permet de « défaire » un logarithme : $\ln(3x+1)=2$ devient $3x+1=e^2$.
- En sciences, elle relit deux notations d'un même phénomène : croissance continue $e^{kt}$ et calcul via $\ln$.
- En FWB, elle consolide [Propriétés exponentielles](exponential-properties.md) et [Propriétés logarithmiques](logarithm-properties.md) avant le calcul intégral (la dérivée de $\ln$ y intervient).
- Elle explique le lien entre les dérivées : la pente de $y=e^x$ en un point se déduit de celle de $y=\ln x$ par la symétrie $y=x$.

---

## Méthode

1. **Reconnaître** la forme : $e^{f(x)}$ et $\ln(g(x))$ sont deux « habillages » que l'on peut défaire.
2. **Pour résoudre $e^{u}=c$** (avec $c>0$) : appliquer $\ln$ des deux membres, $u=\ln c$.
3. **Pour résoudre $\ln v = c$** : appliquer $e^{(\cdot)}$ des deux membres, $v=e^c$.
4. **Simplifier** les expressions $e^{\ln(\cdot)}$ et $\ln(e^{\cdot})$ directement par réciprocité, après avoir vérifié les domaines.
5. **Vérifier** le résultat en le réinjectant dans l'équation de départ.

---

## Exemple 1 — Application directe

**Énoncé :** Simplifier $e^{\ln 5}$, $\ln(e^3)$ et $e^{2\ln 3}$.

**Résolution :**

$e^{\ln 5}=5$ (réciprocité) ; $\ln(e^3)=3$ (réciprocité).

Pour $e^{2\ln 3}$ : on utilise d'abord $2\ln 3=\ln(3^2)=\ln 9$, donc $e^{2\ln 3}=e^{\ln 9}=9$.

**Vérification :** autre chemin : $e^{2\ln 3}=\left(e^{\ln 3}\right)^2=3^2=9$. Les deux méthodes donnent 9. ✓

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un capital placé à intérêts composés en continu vaut $A(t)=1000\,e^{0{,}05t}$ (€). Après combien d'années la valeur atteint-elle 2000 € ?

**Résolution :**

- Modélisation : résoudre $1000\,e^{0{,}05t}=2000$.
- Calculs : $e^{0{,}05t}=2$. On applique $\ln$ : $0{,}05t=\ln 2$, donc $t=\dfrac{\ln 2}{0{,}05}\approx \dfrac{0{,}6931}{0{,}05}=13{,}86$ années.
- Vérification : $A(13{,}86)=1000\,e^{0{,}05\cdot 13{,}86}=1000\,e^{0{,}693}\approx 1000\cdot 2=2000$ €. Cohérent.

---

## Erreurs fréquentes

- **Écrire $e^{\ln x}=x$ pour $x\le 0$** : $e^{\ln x}$ n'a de sens que si $x>0$.
- **Confondre $e^{\ln x}$ et $\ln(e^x)$ sur le domaine** : la première exige $x>0$, la seconde est valable pour tout réel $x$.
- **Oublier que $\ln$ « casse » une exponentielle et vice versa** : $e^{2x}=7$ donne $2x=\ln 7$, pas $x=\ln 7$.
- **Appliquer $\ln$ à un membre négatif** : $\ln c$ n'existe pas si $c\le 0$ ; vérifier avant de résoudre.
- **Confondre réciproque et inverse multiplicatif** : $e^x$ et $\ln x$ ne sont pas $x$ et $\frac1x$ ; ce sont des réciproques pour la composition.

---

## À retenir

- $\ln(e^x)=x$ (tout $x$) et $e^{\ln x}=x$ ($x>0$) : la composition annule.
- Généralisation : $\log_a(a^x)=x$ et $a^{\log_a x}=x$.
- Résoudre $e^u=c \iff u=\ln c$ ; résoudre $\ln v = c \iff v=e^c$.
- Graphes symétriques par rapport à $y=x$.
- Cette réciprocité fonde les dérivées de $e^x$ et $\ln x$ abordées avec [Règles de dérivation](differentiation-rules.md).
- Vérifier $x>0$ avant d'appliquer $e^{\ln x}=x$.

---

## Référentiel officiel

* **UAA :** `6GUAA4`, `6SUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Analyse
* **Type :** Propriété

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Logarithme népérien](https://fr.wikipedia.org/wiki/Logarithme_n%C3%A9p%C3%A9rien)
- [Wikipédia — Fonction réciproque](https://fr.wikipedia.org/wiki/Fonction_r%C3%A9ciproque)
- [Khan Academy — Logarithmes](https://fr.khanacademy.org) (rechercher « relation logarithme exponentielle »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « logarithme et exponentielle »)

---

## Liens avec d'autres notions

- [Propriétés exponentielles](exponential-properties.md)
- [Propriétés logarithmiques](logarithm-properties.md)
- [Règles de dérivation](differentiation-rules.md)
- [Limite d'une fonction](function-limit.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
