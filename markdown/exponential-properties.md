# Propriétés exponentielles

## Objectif d'apprentissage

Appliquer les règles de calcul sur les puissances à base fixée $a>0$ pour simplifier des expressions exponentielles, et utiliser ces règles pour modéliser et résoudre des problèmes de croissance ou de décroissance.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Propriétés des puissances](power-properties.md)
- [Limite d'une fonction](function-limit.md)
- [Suite géométrique](geometric-sequence.md)

---

## En bref

La fonction exponentielle de base $a$ ($a>0$, $a\neq 1$) transforme une addition en multiplication : $a^{x+y}=a^x\,a^y$. C'est cette « règle de calcul » qui rend l'exponentielle irremplaçable pour les phénomènes qui croissent proportionnellement à leur taille. Toutes les propriétés des puissances entières s'étendent aux exposants réels.

---

## Définition

### Définition précise

Soit $a>0$ et $a\neq 1$. La fonction exponentielle de base $a$ est $x\mapsto a^x$, définie sur $\mathbb R$. Les règles de calcul sont celles des puissances :

> $$ a^0=1, \qquad a^1=a, \qquad a^{-x}=\frac{1}{a^x} $$
> $$ a^{x+y}=a^x\,a^y, \qquad \frac{a^x}{a^y}=a^{x-y}, \qquad (a^x)^y=a^{x\,y} $$
> $$ a^{1/n}=\sqrt[n]{a} \quad (n\in\mathbb N^*) $$

**Hypothèses :** $a>0$ (les règles supposent des bases positives) ; exposants réels.
**Conclusion :** toute expression construite avec une même base $a$ et des exposants réels se simplifie en $a^E$ où $E$ se calcule par additions, soustractions et multiplications.
**Cas limite :** pour $a=1$, la fonction est constante ($1^x=1$) ; pour $0<a<1$, c'est une décroissance exponentielle.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet de simplifier des calculs très longs : $\frac{2^{20}\cdot 2^{-7}}{2^9}$ se réduit en une seule puissance.
- Elle modélise la croissance exponentielle (population, intérêts composés) et la décroissance radioactive (demi-vie), deux situations « proportionnelles à soi-même ».
- Elle prépare les [Propriétés logarithmiques](logarithm-properties.md) : le logarithme est l'outil inverse de ces règles.
- Elle permet d'estimer des ordres de grandeur : doubler chaque heure revient à multiplier par $2^{24}$ en un jour, soit plus de 16 millions.
- Elle justifie les intérêts composés en continu : $\left(1+\frac rn\right)^{nt}$ tend vers $e^{rt}$ quand le nombre de capitalisations $n$ tend vers l'infini.
- En FWB, elle relie les suites géométriques (5e) au calcul exponentiel et logarithmique (6e).

---

## Méthode

1. **Réécrire** toutes les puissances avec une même base (par exemple $4^x=(2^2)^x=2^{2x}$).
2. **Regrouper** les exposants : multiplication $\Rightarrow$ addition, division $\Rightarrow$ soustraction.
3. **Appliquer** $(a^x)^y=a^{xy}$ avant de combiner si des puissances sont élevées à une puissance.
4. **Contrôler** le signe de la base : les règles supposent $a>0$.
5. **Vérifier** le résultat par un calcul direct sur de petits nombres, si possible.

---

## Exemple 1 — Application directe

**Énoncé :** Simplifier $A=\dfrac{(2^3)^2\cdot 4^2}{8}$.

**Résolution :**

$(2^3)^2 = 2^{3\cdot 2}=2^6$ ; $4^2=(2^2)^2=2^4$ ; $8=2^3$.

$$ A=\frac{2^6\cdot 2^4}{2^3}=2^{6+4-3}=2^7=128 $$

**Vérification :** calcul direct : $8^2=64$, $64\cdot 16=1024$, $1024\div 8=128$. On retrouve bien $128$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une culture bactérienne double toutes les 3 heures, à partir de $N_0=1000$ bactéries. Le nombre de bactéries suit $N(t)=1000\cdot 2^{t/3}$ ($t$ en heures). Combien de bactéries après 6 heures ? Après combien d'heures y en aura-t-il 8000 ?

**Résolution :**

- Modélisation : $N(t)=1000\cdot 2^{t/3}$ ; il s'agit d'appliquer et d'inverser les règles.
- Calculs : après 6 h, $N(6)=1000\cdot 2^{6/3}=1000\cdot 2^2=1000\cdot 4=4000$.
  Pour $N(t)=8000$ : $1000\cdot 2^{t/3}=8000 \Rightarrow 2^{t/3}=8=2^3$, donc $\dfrac{t}{3}=3$ et $t=9$ heures.
- Vérification : $N(9)=1000\cdot 2^{9/3}=1000\cdot 2^3=1000\cdot 8=8000$. Cohérent : après 6 h (2 doublements) 4000, après 9 h (3 doublements) 8000.

---

## Erreurs fréquentes

- **Confondre $a^{x+y}$ et $a^x+a^y$** : la règle porte sur les exposants, jamais sur une somme $a^x+a^y$.
- **Confondre $(a^x)^y$ et $a^{x^y}$** : on multiplie les exposants, on ne les élève pas.
- **Oublier le signe de la base** : $(-2)^x$ n'est pas défini pour tous les réels $x$ ; les règles supposent $a>0$.
- **Appliquer une règle de puissance sur une somme** : $(a+b)^x\neq a^x+b^x$.
- **Négliger les exposants négatifs** : $2^{-3}=\frac18$, pas $-8$.
- **Écrire $a^0=0$** : par définition $a^0=1$ pour toute base non nulle.

---

## À retenir

- $a^{x+y}=a^x\,a^y$, $\dfrac{a^x}{a^y}=a^{x-y}$, $(a^x)^y=a^{xy}$, $a^{-x}=\dfrac1{a^x}$.
- Base strictement positive obligatoire.
- Même base $\Rightarrow$ on combine les exposants ; bases différentes $\Rightarrow$ on ne combine pas.
- L'outil inverse est le logarithme ([Propriétés logarithmiques](logarithm-properties.md)), et l'exponentielle et le logarithme sont réciproques ([Logarithme et exponentielle réciproques](log-exp-inverse.md)).
- Exposants fractionnaires : $a^{m/n}=\sqrt[n]{a^m}$.

---

## Référentiel officiel

* **UAA :** `6GUAA4`, `6SUAA4` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Analyse
* **Type :** Propriété

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

---

## Ressources complémentaires

- [Wikipédia — Fonction exponentielle](https://fr.wikipedia.org/wiki/Fonction_exponentielle)
- [Khan Academy — Fonctions exponentielles](https://fr.khanacademy.org) (rechercher « propriétés des exposants »)
- [maths-et-tiques — Terminale](https://www.maths-et-tiques.fr) (rechercher « fonction exponentielle »)

---

## Liens avec d'autres notions

- [Propriétés des puissances](power-properties.md)
- [Suite géométrique](geometric-sequence.md)
- [Propriétés logarithmiques](logarithm-properties.md)
- [Logarithme et exponentielle réciproques](log-exp-inverse.md)
- [Règles de dérivation](differentiation-rules.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
