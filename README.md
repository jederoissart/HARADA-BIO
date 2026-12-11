# HARADA-BIO — v6.5

**Application web 100 % locale (*Local-First*) de pilotage physiologique, d'entraînement structuré (RPT & modulaire) et de suivi par la méthode Harada (1 · 8 · 64 · 192).**

Accès direct : **https://jederoissart.github.io/HARADA-BIO/**

## Philosophie & Confidentialité

* **Zéro serveur, zéro compte, zéro traceur :** toutes les données saisies (profil, sommeil, séances, grille Harada) restent strictement dans le `localStorage` du navigateur de chaque appareil.

* **Un seul lien pour tous :** l'application démarre de façon neutre via un assistant de configuration en 4 étapes. Chaque utilisateur dispose de son espace totalement isolé.

* **Sauvegarde portable :** export et import complets au format `.json` en 1 clic pour archiver ou transférer son profil entre téléphone et ordinateur.

* **Mises à jour non destructives :** les évolutions de `index.html` mettent automatiquement à jour l'interface sans écraser l'historique local grâce à une fusion rétrocompatible (`mergeState`).

## Fonctionnalités principales (v6.5)

### 1. Onglet `Jour` — Cockpit épuré

Les blocs de la page principale sont repliés par défaut, avec accès direct depuis les 4 indicateurs en tête de page :

* **Sommeil & Récupération (anti-biais) :** s'ouvre dans une **fenêtre superposée** (fermeture par ✕, `Échap` ou clic à l'extérieur). Saisie rapide *Coucher* / *Lever*, interrupteur optionnel de *Latence d'endormissement* (5 paliers), suivi des éveils nocturnes (*WASO* calculé en silence), sieste et fréquences cardiaques (*FC coucher* / *FC réveil* + calcul du *dipping*). Aucun score de qualité subjectif n'est affiché le jour J afin d'éviter l'effet nocebo.

* **Séance du jour :** le menu propose **Upper 1, Upper 2, Lower, Pas de séance, BW2, Lutte, Libre, Tractions**.

  * **Upper 1** : HSPU, CTB, Pompes ; **Upper 2** : HSPU, CTB, Dips ; chacune avec des tractions australiennes (volume et arrière d'épaule). Les séances sont modifiables dans `Prog`.

  * Exercices en sous-menus déroulants avec steppers rapides (`±2,4 kg`, `±2,5 kg` ou pas personnalisé).

  * Logique **RPT** native (`6–8 / 8–10 / 10–12`), dégression automatique des charges (arrondie au pas inférieur : jamais au-dessus de la cible $-10\ \%$ / $-20\ \%$), suivi **unilatéral D/G** avec alerte d'asymétrie, **double progression** (proposition de montée de palier après 2 séances consécutives à ≥ 8 reps sur S1) et **Mode Express 20'** (S1 à 100 % + S2).

  * **BW2, Lutte, Libre, Tractions :** séance libre à blocs enchaînés en format **RPT**, **Pyramide**, **EMOM**, **Standard** ou **Corde** (formats distincts), intégrés au calcul de charge et au **ratio charge 7 j / 28 j**. BW2 et Lutte demandent la durée et des notes.

  * **Tractions :** choix du style d'entraînement au départ.

    * **Séries** : nombre de séries, puis reps de chacune.
    * **RPT** : trois séries, charge et reps modifiables à chaque série.
    * **Pyramide** : sommet, aller-retour ou montée seule ; chaque palier est modifiable. Un palier différent du prévu marque la pyramide « non propre », et le total compte les reps réellement faites.
    * **EMOM** : durée, reps par minute ; chaque minute est modifiable (le total suit).

* **Rituels & Complémentation :** suivi quotidien personnalisable avec barre de complétion.

* **Phase active (validation binaire `0 | 1`) :** menu déroulant dédié au bilan de fin de journée sur les actions de la phase en cours, avec rappel des 3 critères mesurables au clic. La phase suivante ne se débloque que lorsque le **score de la phase en cours atteint 90 %**.

### 2. Onglet `Harada` — Matrice 1 · 8 · 64 · 192 & Feuille de route

* **Matrice complète :** 1 objectif central, 8 piliers, 64 actions et **192 critères mesurables** (3 critères par action).

* **Courbe de Hill & moteurs de décroissance :** progression calibrée sur 5 mois ($\gamma = 1{,}5$, $K = 45$, $\ge 150$ unités) avec moteur individuel assignable par action :

  * **`Lally`** (habitudes quotidiennes, tolérance 2 j),

  * **`Physique`** (force & conditionnement, fenêtre 72 h puis $\tau_1 = 21{,}5\text{ j}$),

  * **`ACT-R`** (compétences & apprentissage, bonus d'espacement entre 2 et 7 j).

* **Feuille de route en 4 phases :** filtre `P1 / P2 / P3 / P4 / Tout`, double score (*Phase active* vs *Global 64*) et gel optionnel de la décroissance $\Delta t$ sur les phases non débloquées.

  * Les phases sont **cumulatives** : en phase $n$, les actions des phases $1$ à $n$ sont affichées. Seules celles de la phase en cours ont leurs critères dépliables (`Déplier critères`) ; les phases précédentes restent visibles sans sous-menu.

  * Le **score de phase** porte sur les actions de la phase en cours seule. À $\ge 90\ \%$, la phase suivante se débloque (aucun saut de phase possible).

* **Simulateur temporel (**$\Delta t$**)**, **Radar 8 axes** avec archives mensuelles (**M vs M-1**) et **Prompt IA** prêt à copier pour générer ou renouveler sa grille au format JSON.

### 3. Onglet `Courbes` — Débrief & Prévention

* **Débrief Sommeil (14 j) :** durée nette et qualité estimée automatiquement (horaires + continuité + FC), affichée uniquement sur les jours passés.

* **Charge & Forme (EWMA** $\tau_1 = 21{,}5\text{ j}$**) :** suivi de la charge quotidienne et du **ratio charge aiguë 7 j / chronique 28 j** (repère d'alerte $> 1{,}30$, affiché après 28 jours d'historique).

  > **Limites du ratio :** il s'agit d'un garde-fou simple contre un pic de volume brutal, pas d'un indicateur de risque de blessure ni d'une mesure de l'état des tendons. Le repère de $1{,}30$ vient de la littérature sur l'*acute:chronic workload ratio* (ACWR), établie en sports collectifs avec des charges GPS ou RPE de séance, pas en musculation. Sa validité est contestée sur le plan méthodologique (Impellizzeri et al., *IJSPP*, 2020). Le calcul est couplé : les 7 derniers jours font partie des 28, donc l'alerte ne se déclenche qu'à partir d'une semaine environ $44\ \%$ au-dessus de la base.

* **Synthèse terrain :** historique des alertes d'asymétrie D/G et état de la double progression RPT.

### 4. Onglets `Prog` & `Données`

* **Éditeur complet :** biométrie, mode simplifié sans FC, 5 thèmes visuels (*Cyber Cyan*, *Tactique Olive*, *Obsidienne & Or*, *Clair Minimaliste*, et **Nuit Rouge** monochrome pur $G=0, B=0$ accessible en 1 clic), éditeur de séances/exercices et de rituels.

* **Fiche Papier A5 :** mise en page dédiée (`Ctrl+P` / impression mobile) pour tenir le suivi matinal sans écran.

* **Interface adaptative :** navigation tactile en bas sur mobile et cockpit 2 colonnes avec barre latérale fixe sur ordinateur ($\ge 960\text{ px}$).

## Démarrage rapide

1. Ouvrir **https://jederoissart.github.io/HARADA-BIO/** dans Chrome, Brave ou Safari.

2. *(Optionnel)* Ajouter à l'écran d'accueil depuis le menu du navigateur pour l'utiliser comme une application.

3. Suivre l'assistant en 4 étapes (ou cliquer sur **`⬆ Importer mon .json existant`** pour restaurer une sauvegarde).

## Structure du dépôt

```
HARADA-BIO/
├── index.html    # Application complète autonome (HTML + CSS + JS, 100 % neutre)
└── README.md     # Documentation du projet

```

> **Note vie privée :** ne jamais publier de fichier de sauvegarde personnelle `.json` sur un dépôt public.

## Historique des versions

* **v6.5** — Séances Upper 1 / Upper 2 / Lower et menu simplifié (BW2, Lutte, Libre, Tractions), module Tractions par style (séries, RPT, pyramide, EMOM), paliers de pyramide et minutes d'EMOM modifiables, formats Standard et Corde séparés, sommeil en fenêtre superposée, déblocage de phase à 90 % du score de la phase, critères dépliables sur la phase en cours seulement, interface allégée des phrases d'aide. L'indice « IDMT tendon » devient **Ratio charge 7 j / 28 j** (repère d'alerte $1{,}08 \rightarrow 1{,}30$, documenté comme garde-fou sans valeur clinique) ; ratio masqué tant que l'historique fait moins de 28 jours ; charges dégressives RPT arrondies au pas inférieur (ne dépassent plus la cible −10 % / −20 %) ; export `.json` et réinitialisation fiabilisés.

* **v6.4** — Feuille de route Harada en 4 phases, validation fin de journée `0 / 1`, refonte de l'onglet `Jour` intégralement en menus déroulants (blocs + exercices), modales intégrées sans dialogues natifs.

* **v6.3** — Constructeur *Séance libre* multi-formats (*RPT*, *Pyramide*, *EMOM*, *Standard / Corde*) et synchronisation des charges partagées entre séances.

* **v6.2** — Sommeil anti-biais : latence en interrupteur 5 paliers, WASO masqué et qualité estimée réservée au débrief sur les jours passés.

* **v6.1** — Matrice Harada 192 critères avec moteurs par action, RPT `6–8 / 8–10 / 10–12` avec double progression 2/2, IDMT tendon et cockpit 2 colonnes sur ordinateur.

* **v6.0** — Version autonome publique neutre (5 thèmes dont *Nuit Rouge*, assistant 4 étapes, Fiche A5, export/import `.json`).