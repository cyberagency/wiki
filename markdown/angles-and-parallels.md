# Propriétés des angles et parallèles

## Objectif d'apprentissage

Identifier les paires d'angles (opposés par le sommet, alternes-internes, correspondants, co-internes) formées par deux droites et une sécante, utiliser les égalités et les suppléments qu'implique le parallélisme pour calculer des angles, et appliquer les réciproques pour démontrer que deux droites sont parallèles.

---

## Prérequis

Pour aborder cette notion, l'élève doit notamment maîtriser :

- [Translation](translation.md)
- [Somme des angles d'un triangle](sum-of-triangle-angles.md)

---

## En bref

Quand deux droites parallèles sont coupées par une sécante, les angles de même position sont égaux et les angles d'un même côté sont supplémentaires. Réciproquement, si l'une de ces relations est vérifiée sur un dessin, alors les deux droites sont parallèles.

---

## Définition

### Vocabulaire des angles

Soient deux droites $d_1$ et $d_2$ coupées par une sécante $t$. On distingue quatre types de paires d'angles :

- **Angles opposés par le sommet** : deux angles dont les côtés sont dans le prolongement l'un de l'autre (au croisement de $t$ et d'une des droites). Ils sont **toujours égaux**, sans aucune hypothèse de parallélisme.
- **Angles alternes-internes** : deux angles situés à l'intérieur de la bande délimitée par $d_1$ et $d_2$, de part et d'autre de $t$ (dessin en « Z »).
- **Angles correspondants** : deux angles situés du même côté de $t$, dans la même position par rapport à $d_1$ et $d_2$ (dessin en « F »).
- **Angles co-internes** : deux angles situés à l'intérieur de la bande, du même côté de $t$.

### Propriété directe

**Hypothèses :** $d_1 \parallel d_2$ et $t$ coupe les deux droites.

**Conclusion :**
- les angles alternes-internes sont égaux ;
- les angles correspondants sont égaux ;
- les angles co-internes sont supplémentaires (leur somme vaut $180^\circ$).

### Réciproque

**Hypothèses :** deux droites $d_1$ et $d_2$ coupées par $t$ présentent deux angles alternes-internes égaux, ou deux angles correspondants égaux.

**Conclusion :** $d_1 \parallel d_2$.

**Preuve (idée) :** une translation qui amène $d_1$ sur $d_2$ superpose les angles de même position ; s'ils sont égaux, la direction est la même, donc les droites sont parallèles.

---

## Pourquoi cette notion est-elle utile ?

- **Calculer un angle inaccessible** : l'angle formé par une poutre et une traverse se retrouve sans se déplacer, par égalité d'angles alternes-internes ou correspondants.
- **Vérifier un parallélisme** : la réciproque permet de contrôler au rapporteur que deux montants, deux murs ou deux rails sont parallèles — un contrôle courant en bâtiment et en menuiserie.
- **Rayons de lumière** : les rayons du soleil sont considérés comme parallèles ; ces propriétés servent alors à modéliser les ombres et préparent le théorème de Thalès.
- **Fonder la géométrie** : c'est l'outil qui permet de démontrer la somme des angles d'un triangle ($180^\circ$) et les propriétés des quadrilatères.

---

## Méthode

1. **Repérer** les deux droites et la sécante, puis nommer les angles (par exemple $\alpha$, $\beta$, $\gamma$).
2. **Classer** chaque paire d'angles : opposés par le sommet, alternes-internes, correspondants ou co-internes. S'aider du dessin : les alternes-internes forment un « Z », les correspondants un « F ».
3. **Choisir la propriété** : si le parallélisme est donné, appliquer l'égalité ou le supplément ; si l'égalité d'angles est donnée, appliquer la réciproque.
4. **Calculer** les angles manquants, en utilisant $180^\circ$ pour un angle plat (et $180^\circ$ pour la somme des angles d'un triangle).
5. **Contrôler** : dans une figure saine, tous les angles aigus valent la même mesure et tous les angles obtus valent son supplément.

---

## Exemple 1 — Application directe

**Énoncé :** Les droites $d_1$ et $d_2$ sont parallèles et coupées par la sécante $t$. L'angle $\alpha$ situé en haut à gauche de la première intersection mesure $55^\circ$. Déterminer l'angle opposé par le sommet, l'angle alterné-interne, l'angle correspondant et l'angle co-interne.

**Résolution :**
1. **Angle opposé par le sommet** : il vaut $\alpha$, donc $55^\circ$.
2. **Angle correspondant** (même position, à l'intersection avec $d_2$) : $55^\circ$.
3. **Angle alterné-interne** (à l'intérieur de la bande, de l'autre côté de $t$) : $55^\circ$.
4. **Angle co-interne** (intérieur, même côté de $t$) : supplémentaire, donc $180^\circ - 55^\circ = 125^\circ$.

**Vérification :** $55^\circ + 125^\circ = 180^\circ$ : les deux angles d'un même côté sont bien supplémentaires ; les trois angles égaux valent $55^\circ$, ce qui est cohérent avec le parallélisme de $d_1$ et $d_2$.

---

## Exemple 2 — Problème contextualisé

**Énoncé :** Sur un plan, deux murs $m_1$ et $m_2$ sont parallèles. Une conduite diagonale les traverse en faisant un angle de $62^\circ$ avec $m_1$. (a) Quel angle la conduite fait-elle avec $m_2$ ? (b) Un triangle de renfort est formé par les deux murs et une barre d'angle : ses angles contre $m_1$ et contre $m_2$ valent chacun $62^\circ$. En déduire l'angle que la barre fait au troisième sommet.

**Résolution :**
- Modélisation : les murs jouent le rôle de $d_1$ et $d_2$, la conduite celui de la sécante $t$.
- Calculs :
  - (a) l'angle entre la conduite et $m_2$ est l'angle alterné-interne de celui formé avec $m_1$ : il mesure aussi $62^\circ$ ;
  - (b) dans le triangle de renfort, la somme des angles vaut $180^\circ$ : $62^\circ + 62^\circ = 124^\circ$, donc l'angle restant vaut $180^\circ - 124^\circ = 56^\circ$.
- Vérification : $62^\circ + 62^\circ + 56^\circ = 180^\circ$, et l'angle de la conduite avec $m_2$ est bien égal à celui avec $m_1$ puisque les murs sont parallèles.

**Conclusion :** la conduite fait un angle de $62^\circ$ avec $m_2$ et l'angle de la barre au troisième sommet vaut $56^\circ$.

---

## Erreurs fréquentes

- **Confondre alternes-internes et correspondants** — dessiner la paire avant d'appliquer la propriété : alternes-internes en « Z », correspondants en « F ».
- **Confondre supplémentaire et complémentaire** — les angles co-internes sont supplémentaires ($180^\circ$), pas complémentaires ($90^\circ$).
- **Utiliser la propriété directe sans le parallélisme** — si $d_1$ et $d_2$ ne sont pas parallèles, aucune égalité n'est garantie.
- **Utiliser la réciproque avec de mauvais angles** — la réciproque ne vaut que pour les alternes-internes ou les correspondants en bonne position, pas pour deux angles quelconques.
- **Croire que les opposés par le sommet annoncent un parallélisme** — ils sont toujours égaux, même sans droites parallèles.
- **Inverser l'angle et son supplément** — $55^\circ$ est aigu, $125^\circ$ est obtus ; vérifier la plausibilité sur la figure.

---

## À retenir

- Parallèles + sécante ⇒ alternes-internes égaux, correspondants égaux, co-internes supplémentaires.
- Réciproque : égalité d'alternes-internes ou de correspondants ⇒ parallélisme.
- Les angles opposés par le sommet sont toujours égaux.
- Supplément d'un angle : $180^\circ - \text{angle}$.
- Ces propriétés servent à démontrer la somme des angles d'un triangle et préparent le théorème de Thalès.

---

## Référentiel officiel

* **Année du référentiel :** `S2`
* **Année :** 2e
* **Domaine :** Géométrie (Champ 1)
* **Type :** Propriété

FWB : Référentiel du tronc commun — Mathématiques (2e secondaire), IFPC-FWB.

Aucune affirmation CEB/CE1D/CESS sans document vérifiable. Les épreuves externes portent sur des compétences, pas sur une formule isolée hors contexte.

---

## Ressources complémentaires

* [Wikipédia — Angles alternes-internes](https://fr.wikipedia.org/wiki/Angles_alternes-internes)
* [Wikipédia — Angles opposés par le sommet](https://fr.wikipedia.org/wiki/Angles_oppos%C3%A9s_par_le_sommet)
* [Wikipédia — Droites parallèles](https://fr.wikipedia.org/wiki/Droites_parall%C3%A8les)
* [Khan Academy — Les angles](https://fr.khanacademy.org/math/geometrie) (rechercher « angles alternes-internes »)
* [Maths et tiques — Les angles](https://www.maths-et-tiques.fr)

---

## Liens avec d'autres notions

- [Théorème de Thalès](thales-theorem.md)
- [Réciproque de Thalès](converse-of-thales.md)
- [Somme des angles d'un triangle](sum-of-triangle-angles.md)
- [Propriétés des quadrilatères](quadrilateral-properties.md)
- [Propriétés des agrandissements et réductions](scaling-properties.md)

---

## Exercices CE1D

Exercices issus des épreuves CE1D (2023-2026) de la Fédération Wallonie-Bruxelles. La réponse attendue est indiquée sous chaque exercice.

### 2023

**Item 21** — Dans la figure ci-dessous, les amplitudes des angles ne sont pas respectées. Le triangle $ABC$ est rectangle en $A$ ($E$ sur $[AB]$, $F$ sur $[AC]$). $BC \parallel EF$. L'angle $AEF$ vaut $65^\circ$. Le triangle $BCD$ a un angle droit en $C$ ($ACD = 90^\circ$) et $BD = CD$ (marques de longueurs égales). DÉTERMINE, sans mesurer, l'amplitude de l'angle $BDC$.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="560" height="450" viewBox="0 0 560 450">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="160.0,340.0 160.0,120.0 440.0,340.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="160.0" y1="120.0" x2="410.0" y2="90.0" stroke="currentColor" stroke-width="2"/>
<line x1="440.0" y1="340.0" x2="410.0" y2="90.0" stroke="currentColor" stroke-width="2"/>
<polygon points="160.0,340.0 160.0,326.0 174.0,326.0 174.0,340.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<polygon points="410.0,90.0 411.7,103.9 397.8,105.6 396.1,91.7" fill="none" stroke="currentColor" stroke-width="1.5"/>
<line x1="160.0" y1="200.0" x2="330.0" y2="340.0" stroke="currentColor" stroke-width="2"/>
<path d="M 187.0 222.3 A 35.0 35.0 0 0 1 160.0 235.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="181.0" y="245.0" text-anchor="middle" font-size="15" font-style="normal">65°</text>
<line x1="242.9" y1="106.0" x2="243.8" y2="114.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="326.2" y1="96.0" x2="327.1" y2="104.0" stroke="currentColor" stroke-width="1.5"/>
<line x1="426.0" y1="257.1" x2="434.0" y2="256.2" stroke="currentColor" stroke-width="1.5"/>
<line x1="416.0" y1="173.8" x2="424.0" y2="172.9" stroke="currentColor" stroke-width="1.5"/>
<text x="146.0" y="332.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="146.0" y="112.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
<text x="426.0" y="332.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="396.0" y="82.0" text-anchor="middle" font-size="16" font-style="normal">D</text>
<text x="146.0" y="192.0" text-anchor="middle" font-size="16" font-style="normal">E</text>
<text x="316.0" y="332.0" text-anchor="middle" font-size="16" font-style="normal">F</text>
</g>
</svg>
</div>

*Réponse :* $|BDC| = 50^\circ$


### 2024

**Item 12** — Dans la figure ci-dessous, les amplitudes des angles ne sont pas respectées. $DAC$ est un triangle rectangle en $A$ ; $DC$ est la bissectrice de l'angle $EDA$ ; $DA \parallel EB$ ; l'angle $DCA$ vaut $40^\circ$. DÉTERMINE, sans mesurer, l'amplitude de l'angle $DEF$. ÉCRIS ton raisonnement et tous tes calculs.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="620" height="420" viewBox="0 0 620 420">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="180.0,140.0 180.0,340.0 420.0,340.0" fill="none" stroke="currentColor" stroke-width="2"/>
<polygon points="180.0,340.0 180.0,326.0 194.0,326.0 194.0,340.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<line x1="180.0" y1="140.0" x2="420.0" y2="340.0" stroke="currentColor" stroke-width="2"/>
<line x1="300.0" y1="300.0" x2="300.0" y2="150.0" stroke="currentColor" stroke-width="2"/>
<path d="M 375.0 340.0 A 45.0 45.0 0 0 1 385.4 311.2" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="364.0" y="320.0" text-anchor="middle" font-size="15" font-style="normal">40°</text>
<path d="M 224.8 143.8 A 45.0 45.0 0 0 1 214.6 168.8" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="236.0" y="163.0" text-anchor="middle" font-size="15" font-style="normal">50°</text>
<path d="M 273.1 217.6 A 35.0 35.0 0 0 1 300.0 205.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="279.0" y="195.0" text-anchor="middle" font-size="15" font-style="normal">50°</text>
<text x="170.0" y="245.0" text-anchor="middle" font-size="18" font-style="normal">∥</text>
<text x="308.0" y="245.0" text-anchor="middle" font-size="18" font-style="normal">∥</text>
<text x="168.0" y="132.0" text-anchor="middle" font-size="16" font-style="normal">D</text>
<text x="168.0" y="332.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="408.0" y="332.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="288.0" y="232.0" text-anchor="middle" font-size="16" font-style="normal">F</text>
<text x="288.0" y="142.0" text-anchor="middle" font-size="16" font-style="normal">E</text>
<text x="288.0" y="292.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
</g>
</svg>
</div>

*Réponse :* $|DEF| = 80^\circ$ (étape intermédiaire : $|ADC| = 50^\circ$ ; $|EDF| = 50^\circ$ car $DC$ est bissectrice de $EDA$ ; $|EFD| = 50^\circ$ par alternes-internes car $EB \parallel DA$ ; donc $|DEF| = 180 - 50 - 50 = 80^\circ$).


### 2026

**Item 18** — Dans la figure ci-dessous, les amplitudes des angles ne sont pas respectées. $BC \parallel DE$, l'angle en $A$ vaut $60°$ et l'angle en $D$ vaut $50°$. Pour déterminer que $|ACB| = 70°$, deux propriétés peuvent suffire. COCHE ces deux propriétés.

<div style="text-align:center;margin:1rem 0">
<svg xmlns="http://www.w3.org/2000/svg" width="600" height="380" viewBox="0 0 600 380">
<g font-family="Arial, Helvetica, sans-serif" fill="currentColor">
<polygon points="300.0,120.0 120.0,260.0 480.0,260.0" fill="none" stroke="currentColor" stroke-width="2"/>
<line x1="180.0" y1="320.0" x2="500.0" y2="320.0" stroke="currentColor" stroke-width="2"/>
<path d="M 335.5 147.6 A 45.0 45.0 0 0 1 264.5 147.6" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="300.0" y="182.0" text-anchor="middle" font-size="15" font-style="normal">60°</text>
<path d="M 200.6 285.7 A 40.0 40.0 0 0 1 220.0 320.0" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="228.0" y="293.0" text-anchor="middle" font-size="15" font-style="normal">50°</text>
<polygon points="233.0,257.0 242.0,264.0 233.0,271.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<polygon points="273.0,257.0 282.0,264.0 273.0,271.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<polygon points="233.0,317.0 242.0,324.0 233.0,331.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<polygon points="273.0,317.0 282.0,324.0 273.0,331.0" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="288.0" y="112.0" text-anchor="middle" font-size="16" font-style="normal">A</text>
<text x="108.0" y="252.0" text-anchor="middle" font-size="16" font-style="normal">B</text>
<text x="468.0" y="252.0" text-anchor="middle" font-size="16" font-style="normal">C</text>
<text x="168.0" y="312.0" text-anchor="middle" font-size="16" font-style="normal">D</text>
<text x="488.0" y="312.0" text-anchor="middle" font-size="16" font-style="normal">E</text>
</g>
</svg>
</div>

*Réponse :* 2e proposition : la somme des amplitudes des angles d'un triangle vaut 180° ; 5e proposition : des angles correspondants formés par deux droites parallèles coupées par une sécante ont la même amplitude

---

## Retour

[Vue d'ensemble 2e](year-2-overview.md)
[Accueil](../README.md)
[Ressources globales](resources.md)


## Provenance

**Statut :** contenu du Wiki à visée pédagogique. Les références curriculaires ci-dessus indiquent le document à consulter ; elles ne signifient pas que chaque formulation de cette leçon est une citation du programme.
