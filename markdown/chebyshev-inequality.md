# Inégalité de Tchebychev

## Objectif d'apprentissage

Énoncer et utiliser l'inégalité de Tchebychev : pour une distribution de moyenne $\mu$ et d'écart-type $\sigma$, au moins $1 - \dfrac{1}{k^2}$ des observations se trouvent à moins de $k$ écarts-types de la moyenne, pour tout $k > 1$ — sans aucune hypothèse sur la forme de la distribution.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Variance et écart-type](variance-and-standard-deviation.md)
- [Espérance mathématique](expected-value.md)

---

## En bref

Pour une distribution quelconque de moyenne $\mu$ et d'écart-type $\sigma$, la proportion des données dans l'intervalle $[\mu - k\sigma, \mu + k\sigma]$ est au moins
$$ 1 - \frac{1}{k^2} $$
pour tout $k > 1$. Exemple : avec $k = 2$, au moins $75\%$ des données sont à moins de $2\sigma$ de la moyenne — et cela, quelle que soit la distribution, même très asymétrique. C'est une garantie « tous risques », moins précise que la règle 68-95-99,7 du cas normal, mais valable toujours.

---

## Définition

### Définition précise

Soit une distribution statistique de moyenne $\mu$ et d'écart-type $\sigma > 0$.

**Inégalité de Tchebychev :** pour tout $k > 1$, la proportion des observations $x$ telles que

$$ \lvert x - \mu \rvert \ge k\sigma $$
est au plus $\dfrac{1}{k^2}$ ; donc la proportion de celles telles que

 $$ \mu - k\sigma \le x \le \mu + k\sigma $$

 est au moins $1 - \dfrac{1}{k^2}$.

**Hypothèses :** $\sigma > 0$ (si $\sigma = 0$, toutes les données sont égales à $\mu$ et l'inégalité est triviale) ; aucune hypothèse sur la forme de la distribution.

**Conclusion :** pour tout $k > 1$, au moins $1 - \dfrac{1}{k^2}$ des observations se trouvent dans $[\mu - k\sigma, \mu + k\sigma]$.

**Preuve (idée) :** on raisonne par l'absurde sur la variance. Si plus de $\dfrac{1}{k^2}$ des données étaient hors de l'intervalle, leur contribution au calcul de la variance dépasserait $k^2\sigma^2 \times \dfrac{1}{k^2} = \sigma^2$, ce qui est impossible puisque la variance vaut exactement $\sigma^2$.

---

## Pourquoi cette notion est-elle utile ?

- **Garantie universelle** : on peut toujours borner la proportion de données autour de la moyenne, même sans connaître la distribution.
- **Intervalle de confiance sans modèle** : avec juste $\mu$ et $\sigma$, on obtient une fourchette valable pour toute distribution.
- **Détection de valeurs aberrantes** : une observation à plus de $3\sigma$ de la moyenne est très rare (au plus $\frac19 \approx 11\%$ des données, et souvent bien moins) — signal d'une anomalie à vérifier.
- **Trame pour la règle empirique** : la règle 68-95-99,7 du [cas normal](normal-distribution.md) est plus précise mais moins générale ; Tchebychev sert de borne valable partout.

---

## Méthode

**1. Identifier** $\mu$, $\sigma$ et le seuil $k$ de l'énoncé (ou le calculer à partir des bornes : $k = \dfrac{\text{borne} - \mu}{\sigma}$).

**2. Vérifier** que $k > 1$ (sinon l'inégalité ne dit rien d'intéressant : la borne dépasse $100\%$).

**3. Appliquer** $\dfrac{1}{k^2}$ pour la proportion « au plus » hors de l'intervalle, et $1 - \dfrac{1}{k^2}$ pour la proportion « au moins » dans l'intervalle.

**4. Construire l'intervalle** $[\mu - k\sigma, \mu + k\sigma]$.

**5. Interpréter en données ou en pourcentage** et vérifier la cohérence : plus $k$ est grand, plus l'intervalle est large et plus la proportion garantie est élevée.

---

## Exemple 1 — Application directe

**Énoncé :** Une distribution a une moyenne de 50 et un écart-type de 5. Que garantit l'inégalité de Tchebychev pour $k = 2$ ?

**Résolution :**
1. Intervalle : $[\mu - 2\sigma, \mu + 2\sigma] = [50 - 10, 50 + 10] = [40; 60]$.
2. Proportion garantie : $1 - \dfrac{1}{2^2} = 1 - \dfrac14 = \dfrac34 = 75\%$.

**Vérification :** plus de $75\%$ des données sont entre 40 et 60 — même si la distribution était très étalée ou asymétrique ✓. Contrôle de cohérence : $2\sigma = 10$ et l'intervalle $[40;60]$ est centré sur $\mu = 50$ ; l'inégalité ne garantit rien en dehors de $k = 1$ (où $1 - 1 = 0$, borne inutilisable).

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Les notes d'un examen ont une moyenne de 62 et un écart-type de 8. À partir de quel intervalle peut-on affirmer qu'au moins $84\%$ des élèves se situent ?

**Résolution :**
- Modélisation : on cherche $k$ tel que $1 - \dfrac{1}{k^2} = 0{,}84$, puis l'intervalle $[62 - 8k, 62 + 8k]$.
- Calculs :
  $$ 1 - \frac{1}{k^2} = 0{,}84 \iff \frac{1}{k^2} = 0{,}16 \iff k^2 = \frac{1}{0{,}16} = 6{,}25 \iff k = 2{,}5 $$
  $$ [62 - 8 \times 2{,}5, \ 62 + 8 \times 2{,}5] = [62 - 20, 62 + 20] = [42; 82] $$
- Vérification : $k = 2{,}5$ donne bien $1 - \dfrac{1}{6{,}25} = 1 - 0{,}16 = 0{,}84$ ✓. L'intervalle $[42;82]$ contient au moins $84\%$ des notes ; les $16\%$ restants peuvent se répartir dans les queues de chaque côté, en proportions inconnues. C'est une garantie, pas une estimation précise : la vraie proportion est probablement plus élevée si la distribution est concentrée, mais l'inégalité ne l'affirme pas.

**Conclusion :** au moins $84\%$ des élèves ont une note entre 42 et 82.

---

## Erreurs fréquentes

- **Utiliser la règle 68-95-99,7 à la place** : ces pourcentages ne valent que pour une distribution en cloche ; Tchebychev s'applique à toute distribution mais donne des bornes plus larges (au moins 75 %, pas 95 %, pour $k=2$).
- **Oublier que c'est une borne « au moins »** : Tchebychev garantit un minimum dans l'intervalle, pas une proportion exacte ; la proportion réelle peut être plus grande.
- **Calculer $k$ sans le vérifier** : se souvenir que $k = \dfrac{\text{borne}-\mu}{\sigma}$ ; prendre l'écart absolu sans diviser par $\sigma$ fausse tout.
- **Prendre $k \le 1$** : pour $k = 1$, la borne devient $0$ ($1 - 1 = 0$), l'inégalité n'apporte rien ; le domaine utile est $k > 1$.
- **Confondre $\sigma$ et variance $\sigma^2$** : utiliser la variance à la place de l'écart-type dans $k\sigma$ multiplie l'intervalle par $\sigma$ — incohérent.

---

## À retenir

- Pour toute distribution : au moins $1 - \dfrac{1}{k^2}$ des données dans $[\mu - k\sigma, \mu + k\sigma]$, $k > 1$.
- $k = 2$ : au moins $75\%$ ; $k = 3$ : au moins $\frac89 \approx 88{,}9\%$.
- Valable sans hypothèse de forme — c'est sa force et sa limite (borne large).
- Garantie « au moins », jamais une proportion exacte.
- Précisée par la règle empirique dans le cas [normal](normal-distribution.md).

---

## Référentiel officiel

* **UAA :** `4UAA1`
* **Année :** 4e
* **Domaine :** Statistique
* **Type :** Inégalité

FWB : Programme de mathématiques (4e), orientations Commun 2e degré.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Inégalité de Bienaymé-Tchebychev](https://fr.wikipedia.org/wiki/In%C3%A9galit%C3%A9_de_Bienaym%C3%A9-Tchebychev)
* [Khan Academy — Statistiques](https://fr.khanacademy.org/math/probabilites-et-statistiques) (rechercher « inégalité de Tchebychev »)
* [Maths et tiques — Statistiques](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Variance et écart-type](variance-and-standard-deviation.md)
- [Espérance mathématique](expected-value.md)
- [Loi normale](normal-distribution.md)
- [Statistique à deux variables](bivariate-statistics-base.md)

---

## Retour

[Vue d'ensemble 4e](year-4-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
