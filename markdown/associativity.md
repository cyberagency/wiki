# Associativité

## Objectif d'apprentissage

Énoncer et utiliser l'associativité de l'addition et de la multiplication, regrouper les termes ou facteurs d'un calcul pour le simplifier, et distinguer le rôle des parenthèses.

---

## Prérequis

- [Commutativité](commutativity.md)
- [Distributivité](distributivity.md)

---

## En bref

Quand on additionne ou multiplie plusieurs nombres, le regroupement des parenthèses ne change pas le résultat : $(a + b) + c = a + (b + c)$ et $(a \times b) \times c = a \times (b \times c)$. C'est l'associativité, qui permet de calculer de tête en groupant les nombres « ronds ».

---

## Définition

### Définition précise

**Associativité de l'addition :** pour tous nombres $a$, $b$, $c$ :

$$ (a + b) + c = a + (b + c) $$

**Associativité de la multiplication :** pour tous nombres $a$, $b$, $c$ :

$$ (a \times b) \times c = a \times (b \times c) $$

**Hypothèses :** $a$, $b$, $c$ nombres entiers ou décimaux ; l'associativité se combine librement avec la [commutativité](commutativity.md) (on peut réordonner ET regrouper).
**Conclusion :** le résultat est le même quel que soit le groupement des parenthèses.
**Preuve (idée) :** compter $(a+b)$ puis ajouter $c$ revient à compter $a$ puis $(b+c)$ : le total des trois est le même. Pour la multiplication, compter $c$ groupes de $b$ colonnes de $a$ cases donne le même quadrillage en trois dimensions, quelle que soit la dimension comptée en premier.

---

## Pourquoi cette notion est-elle utile ?

- Elle permet le calcul mental efficace : $25 \times 4 \times 3 = (25 \times 4) \times 3 = 100 \times 3 = 300$.
- Elle évite les erreurs de parenthèses : dans une addition ou une multiplication seule, les parenthèses sont sans effet.
- Elle est le fondement du calcul littéral : distribuer et factoriser reposent sur le même esprit de regroupement.
- Dans la vie courante, totaliser une addition en plusieurs regroupements (par exemple par paquets) donne toujours le même total.
- Elle permet aussi de vérifier un calcul : faire la somme (ou le produit) dans l'autre ordre de parenthèses doit redonner exactement le même résultat.

---

## Méthode

1. **Repérer** une suite d'additions ou de multiplications (pas de $-$ ni de $\div$ entre les termes).
2. **Chercher** des groupements astucieux : compléments à 10, à 100 (addition) ; produits « ronds » comme $25 \times 4 = 100$, $125 \times 8 = 1000$ (multiplication).
3. **Placer les parenthèses** autour des termes groupés.
4. **Calculer**, puis **vérifier** en refaisant le calcul avec un autre groupement : les deux résultats doivent coïncider.

---

## Exemple 1 — Application directe

**Énoncé :** Calculer de tête $12 + 38 + 62$ en utilisant l'associativité.

**Résolution :**

On regroupe d'abord $38 + 62 = 100$ :

$12 + (38 + 62) = 12 + 100 = 112$

Vérification dans l'ordre initial : $(12 + 38) + 62 = 50 + 62 = 112$.

**Vérification :** les deux regroupements donnent $112$ ; l'ordre des parenthèses n'a pas changé la somme.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Un immeuble compte 25 rangées de 4 boîtes aux lettres, sur 8 étages. Combien de boîtes aux lettres cela fait-il ?

**Résolution :**
- Modélisation : le nombre total est le produit $25 \times 4 \times 8$.
- Regroupement astucieux : $25 \times 4 = 100$, donc $25 \times 4 \times 8 = (25 \times 4) \times 8 = 100 \times 8 = 800$.
- Autre regroupement possible : $25 \times (4 \times 8) = 25 \times 32 = 800$.
- Vérification : les deux groupements donnent $800$ boîtes aux lettres ; l'associativité garantit qu'on peut choisir le groupement le plus simple.

---

## Erreurs fréquentes

- **Utiliser l'associativité avec la soustraction ou la division** : $(12 - 5) - 3 = 4$ mais $12 - (5 - 3) = 10$ ; ces opérations ne sont pas associatives.
- **Croire que les parenthèses sont toujours inutiles** : elles le sont uniquement dans une suite de $+$ ou uniquement dans une suite de $×$ ; dans un calcul mélangé, la priorité des opérations reste valable.
- **Confondre associativité et commutativité** : l'associativité change le groupement (parenthèses), la commutativité change l'ordre (position des nombres) ; on peut les utiliser ensemble.
- **Mal regrouper avec une division** : $20 \div 5 \div 2 = (20 \div 5) \div 2 = 2$, mais $20 \div (5 \div 2) = 20 \div 2{,}5 = 8$ ; le groupement des parenthèses change tout dès qu'il y a $\div$.
- **Oublier de vérifier le résultat avec un autre groupement** : c'est pourtant le contrôle le plus rapide et le plus fiable.

---

## À retenir

- Addition : $(a + b) + c = a + (b + c)$.
- Multiplication : $(a \times b) \times c = a \times (b \times c)$.
- Groupements utiles : $25 \times 4 = 100$, $125 \times 8 = 1000$, compléments à 10 et à 100.
- L'associativité ne s'applique pas à la soustraction ni à la division.
- Vérification : recalculer avec un autre groupement doit toujours redonner le même nombre.
- Piège majeur : vérifier tout résultat par un second groupement.

---

## Référentiel officiel

* **Année du référentiel :** `S1`
* **Année :** 1re
* **Domaine :** Arithmétique (Champ 3)
* **Type :** Propriété

FWB : Référentiel du tronc commun – Mathématiques (1re année), IFPC-FWB

Aucune affirmation CEB/CE1D/CESS sans document vérifiable.

---

## Ressources complémentaires

* [Khan Academy — Les propriétés des opérations](https://fr.khanacademy.org) (rechercher « associativité »)
* [Wikipédia — Associativité](https://fr.wikipedia.org/wiki/Associativit%C3%A9)
* [maths-et-tiques — Associativité](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Commutativité](commutativity.md)
- [Distributivité](distributivity.md)
- [Identités remarquables](remarkable-identities.md)
- [Référentiel Mathématiques FWB — Accueil](../README.md)
- [Ressources officielles](resources.md)

---

## Retour

[Vue d'ensemble 1re](year-1-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
