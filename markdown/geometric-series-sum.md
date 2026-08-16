# Somme d'une suite géométrique

## Objectif d'apprentissage

Calculer la somme des $n$ premiers termes d'une suite géométrique à l'aide de la formule, et l'appliquer à des situations où une quantité s'additionne avec un facteur constant (empilement, versements, épargne).

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Suite géométrique](geometric-sequence.md)
- [Propriétés des puissances](power-properties.md)
- [Fonction du premier degré](linear-function.md)

---

## En bref

La somme des $n$ premiers termes d'une suite géométrique de premier terme $u_1$ et de raison $q \neq 1$ vaut

$$ S_n = u_1 + u_1 q + u_1 q^2 + \dots + u_1 q^{\,n-1} = u_1 \cdot \frac{1 - q^{\,n}}{1 - q}. $$

Sans cette formule, calculer une somme de 30 termes imposerait 29 additions ; avec elle, une seule. Quand $|q| < 1$ et $n$ grand, la somme tend vers la limite $\dfrac{u_1}{1-q}$.

---

## Définition

### Définition précise

Soit une suite géométrique $(u_n)$ de premier terme $u_1$ et de raison $q \neq 1$. On note

$$ S_n = u_1 + u_2 + \dots + u_n = u_1 + u_1 q + u_1 q^2 + \dots + u_1 q^{\,n-1}. $$

Alors :

$$ S_n = u_1 \cdot \frac{1 - q^{\,n}}{1 - q} = u_1 \cdot \frac{q^{\,n} - 1}{q - 1}. $$

Les deux écritures sont équivalentes (multiplication du numérateur et du dénominateur par $-1$).

**Hypothèses :** $q \neq 1$ (si $q = 1$, la suite est constante et $S_n = n \cdot u_1$) ; $n$ est le **nombre de termes** additionnés, de $u_1$ à $u_n$.
**Conclusion :** la somme $S_n$ s'exprime uniquement en fonction de $u_1$, $q$ et $n$.

**Preuve (idée) :** on calcule $S_n - q\,S_n$. La plupart des termes se détruisent :

$$ S_n - q S_n = u_1 - u_1 q^{\,n}, $$

donc $S_n (1 - q) = u_1 (1 - q^n)$, d'où la formule. Cette soustraction « en cascade » est la méthode classique des séries géométriques.

---

## Pourquoi cette notion est-elle utile ?

- Elle remplace une addition interminable : sommer 40 versements ou 64 cases d'échiquier devient instantané.
- Elle modélise les situations où **l'on accumule en multipliant** : total des grains sur un échiquier, valeur totale d'une épargne avec intérêts, nombre total de personnes atteintes par un message en chaîne.
- La limite $\dfrac{u_1}{1-q}$ (pour $|q| < 1$) intervient dès qu'on approche une valeur plafond : distance totale parcourue par une balle qui rebondit, éteinte d'un amortissement.
- Dans la progression FWB, elle est le complément naturel de la suite géométrique : on sait calculer un terme, on sait maintenant les additionner.

---

## Méthode

1. **Identifier** $u_1$, $q$ et surtout $n$, le nombre de termes : $S_n$ contient les termes de $u_1$ à $u_n$, donc $n$ termes.
2. **Vérifier** que $q \neq 1$ ; si $q = 1$, utiliser $S_n = n \cdot u_1$.
3. **Appliquer** $S_n = u_1 \cdot \dfrac{1 - q^{\,n}}{1 - q}$ (cette écriture garde le signe correct pour $q < 1$).
4. **Contrôler** : pour $n$ petit, additionner les termes un à un et comparer avec la formule.
5. **Interpréter** le résultat avec l'unité de la situation (grains, euros, personnes).

---

## Exemple 1 — Somme des premiers termes d'une suite de raison 2

**Énoncé :** Calculer la somme des cinq premiers termes de la suite géométrique $1, 2, 4, 8, 16, \dots$

**Résolution :**
- Identification : $u_1 = 1$, $q = 2$, $n = 5$.
- Application : $S_5 = 1 \cdot \dfrac{1 - 2^5}{1 - 2} = \dfrac{1 - 32}{-1} = \dfrac{-31}{-1} = 31$.
- Vérification par addition : $1 + 2 + 4 + 8 + 16 = 31$.

**Vérification :** les deux méthodes donnent bien $31$. Remarque : pour $q = 2$ et $u_1 = 1$, la formule se simplifie en $S_n = 2^{\,n} - 1$ : $2^5 - 1 = 32 - 1 = 31$. La somme ne comporte **pas** le terme $2^5 = 32$, piège classique de comptage.

---

## Exemple 2 — Le problème de l'échiquier

**Énoncé :** On place 1 grain de riz sur la première case d'un échiquier, 2 sur la deuxième, 4 sur la troisième, et on double à chaque case. Combien de grains couvrent les 10 premières cases ?

**Résolution :**
- Modélisation : suite géométrique de premier terme $u_1 = 1$ et de raison $q = 2$ ; on somme les termes de $u_1$ à $u_{10}$, donc $n = 10$.
- Calcul : $S_{10} = \dfrac{1 - 2^{10}}{1 - 2} = \dfrac{1 - 1024}{-1} = 1023$.
- $2^{10} = 1024$, donc $S_{10} = 1024 - 1 = 1023$ grains.

**Vérification :** addition partielle : $1+2=3$, $+4=7$, $+8=15$, $+16=31$, $+32=63$, $+64=127$, $+128=255$, $+256=511$, $+512=1023$. Chaque somme vaut $2^{\,k} - 1$. L'ordre de grandeur est cohérent : la somme est à peine inférieure au dernier terme multiplié par 2. Pour les 64 cases de l'échiquier entier, $2^{64} - 1 \approx 1{,}8 \times 10^{19}$ grains : la croissance géométrique est foudroyante.

---

## Erreurs fréquentes

- **Compter un terme de trop ou de moins** : $S_n$ va de $u_1$ à $u_n$, pas à $u_{n+1}$ ; pour l'échiquier, la case 10 porte $2^9 = 512$ grains et la somme vaut $1023 = 2^{10} - 1$.
- **Confondre $q^{\,n}$ et $q^{\,n-1}$** : la formule contient $q^{\,n}$ ; l'oubli de ce décalage se voit surtout pour de grands $n$.
- **Appliquer la formule pour $q = 1$** : diviser par $1 - q = 0$ est impossible ; pour une suite constante, $S_n = n u_1$.
- **Mélanger les deux écritures de la formule** : utiliser $\dfrac{q^{\,n}-1}{q-1}$ avec un $q < 1$ donne bien le même résultat que $\dfrac{1-q^{\,n}}{1-q}$, mais il faut garder la paire cohérente.
- **Croire que la limite $\dfrac{u_1}{1-q}$ s'applique toujours** : elle n'existe que pour $|q| < 1$ ; pour $q \geq 1$ la somme diverge (explose).

---

## À retenir

- Formule : $S_n = u_1 \cdot \dfrac{1 - q^{\,n}}{1 - q}$, valable pour $q \neq 1$.
- $S_n$ compte exactement $n$ termes, de $u_1$ à $u_n$ ; le dernier terme est $u_1 q^{\,n-1}$, pas $u_1 q^{\,n}$.
- Cas $q = 1$ : $S_n = n \cdot u_1$.
- Cas $|q| < 1$ et $n$ très grand : $S_n \to \dfrac{u_1}{1-q}$ (somme infinie), étudiée en 6e.
- Contrôle systématique : pour $n$ petit, additionner à la main et comparer.

---

## Référentiel officiel

* **UAA :** `5GUAA2`, `5BUAA2`, `5SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 5e
* **Domaine :** Suites
* **Type :** Formule

> FWB : Programme de mathématiques (5e), orientations Math générales G/TT + Scientifique (à vérifier contre le programme d'orientation)

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Somme d'une suite géométrique (rechercher « somme suite géométrique »)](https://fr.khanacademy.org)
* [Wikipédia — Série géométrique](https://fr.wikipedia.org/wiki/Série_géométrique)
* [Wikipédia — Suite géométrique](https://fr.wikipedia.org/wiki/Suite_géométrique)
* [Maths-et-tiques — Suites géométriques et sommes (rechercher « somme suite géométrique »)](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Suite géométrique](geometric-sequence.md)
- [Suite arithmétique](arithmetic-sequence.md)
- [Modèle de croissance](growth-model-base.md)
- [Propriétés des puissances](power-properties.md)

---

## Retour

[Vue d'ensemble 5e](year-5-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
