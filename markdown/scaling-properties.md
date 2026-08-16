# Propriétés des agrandissements et réductions

## Objectif d'apprentissage

Appliquer un agrandissement ou une réduction de rapport $k$ à une figure, calculer les longueurs, périmètres et aires de la figure image, vérifier la conservation des angles, et utiliser le facteur $k^2$ pour résoudre des problèmes d'échelle et de modèles réduits.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Aire du rectangle](rectangle-area.md)
- [Aire du triangle](triangle-area.md)
- [Proportionnalité directe](direct-proportionality.md)

---

## En bref

Agrandir une figure, c'est multiplier toutes ses longueurs par un même nombre $k$ (le rapport). Si $k > 1$, c'est un agrandissement ; si $0 < k < 1$, une réduction. Les angles et la forme sont conservés, mais les aires sont multipliées par $k^2$ : un agrandissement de rapport 2 quadruple les surfaces, et un rapport $k$ sur les longueurs multiplie les volumes par $k^3$.

---

## Définition

### Définition précise

Une figure $F'$ est une image de la figure $F$ par un agrandissement-réduction de rapport $k > 0$ si, pour toute longueur $l$ de $F$ et sa correspondante $l'$ dans $F'$ :
$$l' = k \times l$$

**Conséquences :**
- le périmètre est multiplié par $k$ ;
- chaque aire est multipliée par $k^2$ : $A' = k^2 \times A$ ;
- pour un solide, chaque volume est multiplié par $k^3$ : $V' = k^3 \times V$ ;
- les angles sont conservés : $F$ et $F'$ ont la même forme.

**Vocabulaire :** $k > 1$ : agrandissement ; $0 < k < 1$ : réduction ; $k = 1$ : figure isométrique (superposable). Pour revenir de $F'$ à $F$, on multiplie par $\dfrac{1}{k}$.

**Preuve (idée) :** un rectangle $L \times l$ devient $kL \times kl$, d'aire $k^2 Ll$ ; toute figure se recouvre de petits rectangles, donc la règle $k^2$ s'étend à toutes les aires. De même, un pavé de volume $L \times l \times h$ devient $kL \times kl \times kh = k^3 Llh$.

---

## Pourquoi cette notion est-elle utile ?

- **Plans et cartes** : sur un plan à l'échelle $\dfrac{1}{2000}$, chaque longueur réelle est multipliée par $\dfrac{1}{2000}$ ; une surface du plan correspond à une surface réelle multipliée par $\left(\dfrac{1}{2000}\right)^2 = \dfrac{1}{4\,000\,000}$.
- **Photos et photocopies** : agrandir une image de $10 \times 15$ cm pour que sa largeur atteigne $25$ cm impose le même rapport sur la hauteur, sinon l'image est déformée.
- **Maquettes** : le rapport de maquette donne directement le volume réel (facteur $k^3$), utile en architecture et en modélisme.
- **Fondement du théorème de Thalès** : les triangles semblables sont des agrandissements-réductions l'un de l'autre ; le rapport des côtés $k$ est précisément le rapport $\dfrac{AD}{AB}$ de la configuration de Thalès.

---

## Méthode

1. **Déterminer le rapport** $k = \dfrac{\text{longueur image}}{\text{longueur originale}}$ (dans la même unité).
2. **Multiplier chaque longueur par $k$** pour obtenir les longueurs de la figure image.
3. **Calculer les aires** : soit multiplier l'aire originale par $k^2$, soit recalculer avec les nouvelles dimensions — les deux doivent donner le même résultat.
4. **Vérifier la cohérence** : si $k < 1$, les longueurs diminuent et l'aire diminue encore davantage (facteur $k^2 < k$) ; les angles, eux, ne changent pas.
5. **Revenir en arrière** (problème inverse) : diviser par $k$, c'est multiplier par $\dfrac{1}{k}$.

---

## Exemple 1 — Application directe

**Énoncé :** On agrandit un triangle rectangle de côtés $3$ cm, $4$ cm et $5$ cm avec un rapport $k = 2$. Déterminer les longueurs, le périmètre et l'aire de la figure image.

**Résolution :**
1. Longueurs : $3 \times 2 = 6$ cm, $4 \times 2 = 8$ cm, $5 \times 2 = 10$ cm.
2. Périmètre : $6 + 8 + 10 = 24$ cm ; l'original mesure $3 + 4 + 5 = 12$ cm : on retrouve bien $12 \times 2 = 24$ cm.
3. Aire originale : $\dfrac{3 \times 4}{2} = 6$ cm² ; aire image : $\dfrac{6 \times 8}{2} = 24$ cm², soit $6 \times 2^2$.

**Vérification :** le triangle image est encore rectangle : $6^2 + 8^2 = 36 + 64 = 100 = 10^2$. Les angles sont conservés, les longueurs multipliées par $2$ et l'aire par $4$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Une photo mesure $10$ cm sur $15$ cm. On l'agrandit pour que sa largeur atteigne $25$ cm. Quelle sera sa hauteur ? Quelle surface occupera-t-elle ?

**Résolution :**
- Modélisation : l'agrandissement ne doit pas déformer la photo : toutes les longueurs sont multipliées par le même rapport $k$.
- Calculs :
  - rapport : $k = \dfrac{25}{10} = 2{,}5$ ;
  - hauteur : $15 \times 2{,}5 = 37{,}5$ cm ;
  - surface : $25 \times 37{,}5 = 937{,}5$ cm² ; avec la règle des aires : $10 \times 15 = 150$ cm² et $150 \times 2{,}5^2 = 150 \times 6{,}25 = 937{,}5$ cm².
- Vérification : les proportions sont conservées : $\dfrac{10}{15} = \dfrac{25}{37{,}5}$, car $10 \times 37{,}5 = 375$ et $15 \times 25 = 375$. Une hauteur différente (par exemple $35$ cm) aurait déformé la photo.

**Conclusion :** la photo agrandie mesure $37{,}5$ cm de haut et occupe $937{,}5$ cm².

---

## Erreurs fréquentes

- **Multiplier les aires par $k$** : pour $k = 2$, une aire est multipliée par $4$, pas par $2$ — l'erreur classique consiste à appliquer le rapport une seule fois.
- **Croire que les angles changent** : un agrandissement conserve les angles ; seule la taille change.
- **Confondre échelle et rapport** : l'échelle $\dfrac{1}{2000}$ est précisément le rapport $k = \dfrac{1}{2000}$ (longueur du plan divisée par la longueur réelle) ; ne pas lui faire subir d'autre traitement.
- **Diviser au lieu de multiplier pour une réduction** : réduire de moitié, c'est multiplier par $\dfrac12$ ; « diviser par 2 » donne le même résultat, mais la règle unique reste « multiplier par $k$ ».
- **Appliquer $k^2$ aux longueurs** : les longueurs se multiplient par $k$ ; c'est l'aire qui reçoit $k^2$.
- **Utiliser des rapports différents selon les dimensions** : toutes les longueurs doivent être multipliées par le même $k$, sinon la figure est déformée.

---

## À retenir

- Longueurs $\times k$, aires $\times k^2$, volumes $\times k^3$.
- $k > 1$ : agrandissement ; $0 < k < 1$ : réduction ; $k = 1$ : figure identique.
- Les angles et la forme sont conservés.
- Pour revenir en arrière, multiplier par $\dfrac{1}{k}$.
- Piège majeur : l'aire n'est pas proportionnelle à la longueur, mais à son carré.

---

## Référentiel officiel

* **Année du référentiel :** `S2`
* **Année :** 2e
* **Domaine :** Géométrie (Champ 1)
* **Type :** Propriété

> FWB : Référentiel du tronc commun — Mathématiques (2e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Homothétie](https://fr.wikipedia.org/wiki/Homoth%C3%A9tie)
* [Wikipédia — Proportionnalité](https://fr.wikipedia.org/wiki/Proportionnalit%C3%A9)
* [Khan Academy — Agrandissements et réductions](https://fr.khanacademy.org/math/geometrie) (rechercher « agrandissement et réduction »)
* [Maths et tiques — Agrandissement-réduction](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème de Thalès](thales-theorem.md)
- [Réciproque de Thalès](converse-of-thales.md)
- [Propriétés des angles et parallèles](angles-and-parallels.md)
- [Volume du parallélépipède rectangle](rectangular-prism-volume.md)
- [Volume du cylindre](cylinder-volume.md)

---

## Retour

[Vue d'ensemble 2e](year-2-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

> **Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
