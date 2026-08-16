# Loi normale

## Objectif d'apprentissage

Reconnaître une situation modélisable par la loi normale $N(\mu, \sigma)$, utiliser la règle empirique 68-95-99,7 et le centrage-réduction pour estimer des probabilités d'intervalles dans des situations concrètes.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Espérance mathématique](expected-value.md) (moyenne $\mu$) ;
- [Variance et écart-type](variance-and-standard-deviation.md) (dispersion $\sigma$) ;
- [Loi binomiale](binomial-distribution.md) (passage discret $\to$ continu par approximation).

---

## En bref

La loi normale est la « courbe en cloche » : symétrique, centrée sur la moyenne $\mu$, d'étalement contrôlé par l'écart-type $\sigma$. Elle décrit de nombreuses grandeurs naturelles (tailles, poids, erreurs de mesure) et sert de loi limite pour les moyennes de grands échantillons.

$$N(\mu, \sigma) : \quad 68\% \text{ dans } \mu \pm \sigma, \quad 95\% \text{ dans } \mu \pm 2\sigma, \quad 99,7\% \text{ dans } \mu \pm 3\sigma$$

---

## Définition

### Définition précise

Une variable aléatoire continue $X$ suit une **loi normale** $N(\mu, \sigma)$ si sa densité est la cloche
$$f(x) = \frac{1}{\sigma\sqrt{2\pi}}\, e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}$$

**Variable centrée réduite :**
$$Z = \frac{X - \mu}{\sigma} \sim N(0, 1)$$

**Règle empirique :** $P(\mu-\sigma \le X \le \mu+\sigma) \approx 0{,}68$, $P(\mu-2\sigma \le X \le \mu+2\sigma) \approx 0{,}95$, $P(\mu-3\sigma \le X \le \mu+3\sigma) \approx 0{,}997$.

**Hypothèses :** $\mu \in \mathbb{R}$, $\sigma > 0$ ; $X$ continue (valeurs en toute une plage).
**Conclusion :** par symétrie, $P(X \le \mu) = P(X \ge \mu) = 0{,}5$.
**Preuve (idée) :** on passe par la variable centrée réduite $Z$ ; les aires sous la cloche sont tabulées (table de la loi normale) pour $Z$, d'où l'on revient à $X$ par $x = \mu + z\sigma$.

---

## Pourquoi cette notion est-elle utile ?

- **Modéliser les grandeurs naturelles** : tailles, poids, tensions, erreurs de mesure se distribuent souvent en cloche autour d'une valeur moyenne.
- **Appliquer la règle 68-95-99,7** : une évaluation rapide de probabilités d'intervalles sans table ni calculatrice.
- **Standardiser les comparaisons** : le score $z = \frac{x-\mu}{\sigma}$ permet de comparer une valeur à deux distributions différentes.
- **Approcher d'autres lois** : la loi binomiale avec $n$ grand s'approxime par une loi normale (théorème de Moivre-Laplace) ; les moyennes d'échantillons aussi (théorème central limite).

---

## Méthode

**1. Identifier les paramètres** : $\mu$ (centre) et $\sigma$ (écart-type).

**2. Formuler la question** en probabilité : $P(X \le a)$, $P(a \le X \le b)$, $P(X \ge b)$.

**3. Centrer-réduire** : convertir la borne en score $z = \frac{x - \mu}{\sigma}$.

**4. Utiliser la table ou la règle empirique** : aire sous la cloche pour le(s) $z$ obtenu(s).

**5. Revenir à la question initiale** : $P(a \le X \le b) = P(z_a \le Z \le z_b)$ ; par symétrie, $P(X \le \mu - \sigma) = 0{,}16$.

**6. Vérifier** : probabilité dans $[0; 1]$ ; les bornes symétriques donnent les valeurs 68 %, 95 %, 99,7 %.

---

## Exemple 1 — Application directe

**Énoncé :** Les tailles d'un groupe de jeunes adultes suivent une loi normale de moyenne 170 cm et d'écart-type 6 cm. (a) Quel pourcentage se trouve entre 164 et 176 cm ? (b) entre 158 et 182 cm ?

**Résolution :**
- (a) $164 = 170 - 6 = \mu - \sigma$ et $176 = 170 + 6 = \mu + \sigma$. D'après la règle empirique :
  $$P(164 \le X \le 176) = P(\mu - \sigma \le X \le \mu + \sigma) \approx 68\%$$
- (b) $158 = \mu - 2\sigma$ et $182 = \mu + 2\sigma$ :
  $$P(158 \le X \le 182) \approx 95\%$$

**Vérification :** par symétrie, il reste environ $100 - 95 = 5\%$ hors de l'intervalle, soit $2{,}5\%$ sous 158 cm et $2{,}5\%$ au-dessus de 182 cm : cohérent ✓.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une machine remplit des sachets dont la masse suit une loi normale $N(500; 10)$ (en g). (a) Quelle proportion de sachets dépasse 520 g ? (b) Entre quelles masses se trouvent 99,7 % des sachets ?

**Résolution :**
- (a) Centrage-réduction : $z = \frac{520 - 500}{10} = 2$. D'après la règle empirique, $95\%$ se trouvent entre $\mu - 2\sigma = 480$ et $\mu + 2\sigma = 520$ g ; il reste $5\%$ hors de cet intervalle, dont la moitié au-dessus : $P(X > 520) \approx 2{,}5\%$.
- (b) L'intervalle à 99,7 % correspond à $\mu \pm 3\sigma$ :
  $$[500 - 3\times 10;\, 500 + 3\times 10] = [470;\, 530]\ \text{g}$$
- Vérification : $P(X > 520) \approx 0{,}025$ est une petite probabilité, cohérente avec le fait que 520 g est à 2 écarts-types de la moyenne ✓.

**Conclusion :** environ 2,5 % des sachets dépassent 520 g ; 99,7 % des sachets pèsent entre 470 g et 530 g.

---

## Erreurs fréquentes

- **Confondre l'intervalle** : $\mu \pm \sigma$ (68 %), $\mu \pm 2\sigma$ (95 %), $\mu \pm 3\sigma$ (99,7 %) — les seuils sont régulièrement inversés.
- **Oublier la symétrie** : la cloche est symétrique autour de $\mu$, donc $P(X \le \mu) = 0{,}5$ ; les queues se partagent les restes.
- **Utiliser la règle 68-95-99,7 pour d'autres écarts** : pour un écart de $1{,}5\sigma$, la règle ne suffit plus, il faut la table de la loi normale.
- **Confondre $\mu$ et $\sigma$** : centrer-réduire avec $\mu$ au dénominateur inverse le rôle des paramètres.
- **Traiter la loi normale comme discrète** : $P(X = a) = 0$ pour une variable continue ; on travaille toujours sur des intervalles.

---

## À retenir

- $N(\mu, \sigma)$ : cloche symétrique, centre $\mu$, étalement $\sigma$.
- Variable centrée réduite : $Z = \frac{X - \mu}{\sigma}$.
- 68 % dans $\mu \pm \sigma$, 95 % dans $\mu \pm 2\sigma$, 99,7 % dans $\mu \pm 3\sigma$.
- $P(X \le \mu) = P(X \ge \mu) = 0{,}5$ par symétrie.
- Outil de comparaison : le score $z$ exprime une valeur en nombre d'écarts-types par rapport à la moyenne.

---

## Référentiel officiel

* **UAA :** `6GUAA2`, `6BUAA2`, `6SUAA2` (à vérifier contre le programme d'orientation)
* **Année :** 6e
* **Domaine :** Statistique
* **Type :** Loi de probabilité

> FWB : Programme de mathématiques (6e), orientations Math générales G/TT + Base + Scientifique.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Loi normale](https://fr.wikipedia.org/wiki/Loi_normale)
* [Khan Academy — Statistiques et probabilités](https://fr.khanacademy.org/math) (rechercher « loi normale »)
* [Maths et tiques — Loi normale](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Loi binomiale](binomial-distribution.md)
- [Espérance mathématique](expected-value.md)
- [Variance et écart-type](variance-and-standard-deviation.md)
- [Inégalité de Tchebychev](chebyshev-inequality.md)

---

## Retour

[Vue d'ensemble 6e](year-6-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
