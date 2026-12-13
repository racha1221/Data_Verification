# Contributions des membres du groupe

# 1. Organisation du travail

Ce document présente la répartition des tâches et les contributions réalisées par chaque membre du binôme dans le cadre du projet sur les données médicales manquantes et le diagnostic de la maladie rénale chronique (CKD).

Il sera mis à jour régulièrement au fur et à mesure de l'avancement du projet.

## Répartition prévisionnelle des tâches

| Étape | Description | Responsable |
|---|---|---|
| 1 | Exploration des données CKD (EDA), identification des variables, analyse des distributions et cartographie des valeurs manquantes. | ZHAO Yajie |
| 2 | Nettoyage des données, vérification de la plausibilité médicale, détection des valeurs aberrantes, harmonisation des formats et définition de la stratégie de prétraitement. | ZHAO Yajie |
| 3 | Analyse des mécanismes de données manquantes (MCAR, MAR, MNAR), extraction des observations complètes et construction d'un modèle de référence par imputation et régression logistique. | ZHAO Yajie |
| 4 | Simulation contrôlée des valeurs manquantes selon les mécanismes MCAR, MAR et MNAR, avec des taux de 10 %, 30 % et 50 %. | ZHAO Yajie |
| 5 | Comparaison des méthodes de traitement des valeurs manquantes : suppression des observations, méthodes d'imputation et modèle prenant en charge nativement les valeurs manquantes. Évaluation de la qualité des imputations. | Racha |
| 6 | Comparaison des modèles de diagnostic CKD, validation croisée stratifiée, évaluation des performances (AUC, sensibilité, spécificité, F1-score) et analyse de leur stabilité. | Racha |
| 7 | Évaluation et calibration des probabilités de diagnostic, analyse des courbes de calibration et du score de Brier, interprétation des modèles avec SHAP. | Racha |
| 8 | Étude de la robustesse des modèles : évaluation sur d'autres données, généralisation et simulation de nouveaux patients présentant des valeurs manquantes. | Racha |
| 9 | Développement du tableau de bord, rédaction du rapport technique, préparation de la présentation PowerPoint, organisation du dépôt GitHub et finalisation des livrables. | ZHAO Yajie et Racha |

Cette répartition correspond à l'organisation convenue entre les deux membres du groupe. Elle permet à chaque membre de prendre en charge des étapes complètes du projet, tout en maintenant une collaboration sur les résultats et les livrables.

ZHAO Yajie est responsable des étapes 1 à 4, consacrées à l'exploration, au nettoyage, à l'analyse des mécanismes de données manquantes et à leur simulation.

Racha est responsable des étapes 5 à 8, consacrées au traitement des valeurs manquantes, aux expériences de diagnostic, à la calibration et aux tests de robustesse.

L'étape 9 sera réalisée conjointement. Elle comprend notamment le développement du tableau de bord, la finalisation du rapport technique, la préparation de la soutenance et l'organisation des fichiers sur GitHub.

Chaque membre pourra vérifier les résultats de l'autre afin d'assurer la cohérence et la qualité du travail final. Les contributions effectivement réalisées seront documentées dans les sections suivantes.
## 2. Contributions réalisées

### Étape 1 – Exploration des données CKD

**Responsable : ZHAO Yajie**

**Statut : Terminée**

Travail réalisé :

- Chargement et exploration du jeu de données CKD avec Pandas.
- Analyse de la structure du jeu de données (280 patients, 26 colonnes).
- Identification des variables et de leurs types.
- Analyse de la répartition des classes CKD / notCKD.
- Calcul du nombre et du pourcentage de valeurs manquantes.
- Identification des marqueurs de valeurs manquantes non reconnus automatiquement.
- Analyse des valeurs manquantes par patient.
- Comparaison des patients avec données complètes et incomplètes.
- Visualisation des données manquantes avec Missingno (matrice et carte de chaleur).
- Analyse descriptive et visualisation des variables numériques.
- Identification de plusieurs problèmes de qualité des données.
- Création d'un dictionnaire des variables (*Data Dictionary*).

**Fichiers produits :**
- `notebooks/01_exploration.ipynb`
- `results/data_dictionary.csv`

## 3. Suivi des contributions

Les contributions seront ajoutées dans ce document à la fin de chaque étape, en précisant :

- Le membre responsable.
- Les tâches effectivement réalisées.
- Les fichiers ou résultats produits.
- Les éventuelles difficultés rencontrées.
- Les modifications importantes apportées au projet.

### Étape 2 – Nettoyage et prétraitement des données

**Responsable : ZHAO Yajie — Terminée**

- Vérification de la plausibilité médicale des valeurs numériques.
- Détection et analyse des valeurs aberrantes par la méthode IQR.
- Identification et remplacement de trois mesures médicalement non plausibles par des valeurs manquantes.
- Uniformisation des formats, des types de données et des catégories.
- Définition de la stratégie d'encodage et de standardisation, en tenant compte des risques de fuite de données.
- Création du jeu de données nettoyé et du journal de nettoyage.
- Mise à jour des statistiques de valeurs manquantes et validation finale.

**Livrable principal :** `notebooks/02_data_cleaning.ipynb`.

### Étape 3 – Analyse des mécanismes de données manquantes et modèle de référence

**Responsable : ZHAO Yajie — Terminée**

- Analyse des mécanismes de données manquantes MCAR, MAR et MNAR.
- Réalisation du test de Little sur 11 variables numériques.
- Analyse des associations entre les valeurs manquantes et le diagnostic CKD à l'aide des tests du Chi-deux et de Fisher.
- Application de la correction Benjamini–Hochberg (FDR) pour les comparaisons multiples.
- Étude des associations entre les valeurs manquantes et les variables cliniques observées, notamment l'anémie.
- Élaboration d'un tableau de synthèse des mécanismes de données manquantes et discussion de leurs causes possibles.
- Analyse des co-occurrences de valeurs manquantes et identification des principaux groupes de variables médicales manquantes simultanément.
- Étude des associations entre les absences simultanées et les variables cliniques observées, notamment entre les examens urinaires (sg, al, su) et l'anémie.
- Extraction d'un sous-ensemble de 106 patients sans valeurs manquantes pour les simulations futures.
- Construction d'un modèle de référence avec imputation, encodage, standardisation et régression logistique.
- Évaluation du modèle par validation croisée stratifiée à 5 plis, répétée 10 fois.

**Livrables :**
- `notebooks/03_missing_mechanisms.ipynb`
- `results/missing_mechanism_summary.csv`
- `results/baseline_logistic_regression.csv`

Les données individuelles des patients sont conservées localement et ne sont pas publiées dans le dépôt GitHub.

**Étape 4 – Simulation contrôlée des données manquantes (ZHAO Yajie)**

- Extraction et validation d'un sous-ensemble de 106 patients sans valeurs manquantes.
- Simulation de neuf scénarios combinant trois mécanismes (MCAR, MAR et MNAR) et trois taux de valeurs manquantes (10 %, 30 % et 50 %).
- Conception du mécanisme MAR à partir des variables cliniques observées et des groupes de variables médicales présentant des absences simultanées.
- Conception du mécanisme MNAR à partir d'hypothèses de dépendance aux valeurs réelles, en s'appuyant sur des principes issus de la littérature médicale.
- Vérification des taux de valeurs manquantes, de la reproductibilité et des principales dépendances simulées.
- Création des fichiers de données simulées et des masques correspondants pour les expériences suivantes.
- Production des tableaux récapitulatifs `simulation_summary.csv` et `feature_missingness_summary.csv`.
- Développement du notebook `04_missing_simulation.ipynb` et rédaction de la partie correspondante du rapport.
