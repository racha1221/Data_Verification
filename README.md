# Projet M1 MLSD – Données médicales manquantes

## 1. Présentation du projet

Ce projet porte sur l'analyse et le traitement des données médicales manquantes dans le cadre du Master 1 MLSD.

Nous utilisons un jeu de données sur la **maladie rénale chronique (CKD – Chronic Kidney Disease)** pour étudier les mécanismes de données manquantes et évaluer différentes méthodes de traitement.

L'objectif final est d'étudier l'influence des valeurs manquantes sur les performances des modèles de diagnostic médical.

## 2. Organisation du projet

Le projet comprend plusieurs étapes :

1. Analyse exploratoire des données (EDA).
2. Nettoyage et préparation des données.
3. Analyse des mécanismes de données manquantes et établissement d'un modèle de référence.
4. Simulation contrôlée des données manquantes.
5. Traitement des valeurs manquantes.
6. Évaluation des modèles de diagnostic.
7. Calibration des probabilités.
8. Tests de robustesse.
9. Dashboard et restitution des résultats.

Les étapes **1 à 4 sont terminées**. Les étapes suivantes sont en cours de préparation.

## 3. Travaux réalisés

### Étape 1 – Analyse exploratoire

- Analyse de la structure du jeu d'entraînement : 280 patients et 24 variables médicales.
- Identification des variables numériques, ordinales et catégorielles.
- Étude de la répartition des classes CKD et notCKD.
- Analyse des distributions et des valeurs manquantes.

### Étape 2 – Nettoyage des données

- Correction des formats et des valeurs incohérentes.
- Harmonisation des variables numériques et catégorielles.
- Identification et traitement des valeurs aberrantes manifestes.
- Conservation des 280 patients du jeu d'entraînement.

### Étape 3 – Analyse des mécanismes de données manquantes

- Analyse statistique de l'hypothèse MCAR.
- Étude des associations entre les absences, le diagnostic et les variables cliniques observées.
- Identification de groupes de variables présentant des absences simultanées.
- Extraction de 106 dossiers complets.
- Création d'un modèle de référence utilisant une imputation simple et une régression logistique, évalué par validation croisée stratifiée répétée.

### Étape 4 – Simulation des données manquantes

Neuf scénarios ont été générés à partir des 106 dossiers complets :

| Mécanisme | Taux simulés | Méthode |
|---|---|---|
| MCAR | 10 %, 30 %, 50 % | Masquage complètement aléatoire |
| MAR | 10 %, 30 %, 50 % | Dépendance à des variables observées et absences groupées |
| MNAR | 10 %, 30 %, 50 % | Dépendance aux valeurs réelles avant masquage |

Les simulations utilisent des graines aléatoires fixes pour assurer leur reproductibilité. Les données complètes d'origine sont conservées comme référence pour l'évaluation des imputations.

## 4. Structure du dépôt

```text
notebooks/
  01_exploration.ipynb
  02_data_cleaning.ipynb
  03_missing_mechanisms.ipynb
  04_missing_simulation.ipynb

results/
  data_dictionary.csv
  missing_mechanism_summary.csv
  baseline_logistic_regression.csv
  simulation_summary.csv
  feature_missingness_summary.csv

README.md
CONTRIBUTIONS.md
requirements.txt
.gitignore
```

Les données sources, les dossiers complets et les données simulées au niveau individuel ne sont pas publiés dans ce dépôt public.

## 5. Exécution du projet

1. Installer les dépendances indiquées dans `requirements.txt`.
2. Disposer localement du jeu de données CKD autorisé.
3. Exécuter les notebooks dans l'ordre : `01`, `02`, `03`, puis `04`.
4. Consulter les résultats agrégés dans le dossier `results/`.

Le notebook `04_missing_simulation.ipynb` génère localement les neuf jeux de données simulés et leurs masques de valeurs manquantes dans le dossier `simulated_data/`.

Chaque scénario comprend :

- Un fichier `*_data.csv` contenant les données simulées et la variable de diagnostic.
- Un fichier `*_mask.csv` indiquant les positions artificiellement masquées.

Ces fichiers seront utilisés pour comparer les méthodes de traitement des valeurs manquantes. Ils ne doivent pas être ajoutés au dépôt public.

## 6. Équipe et contributions

Le projet est réalisé par **ZHAO Yajie et Racha**.

Les responsabilités et les contributions de chaque membre sont détaillées dans le fichier `CONTRIBUTIONS.md`.
