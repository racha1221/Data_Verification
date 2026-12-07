# Contributions des membres du groupe

## 1. Organisation du travail

Ce document présente la répartition des tâches et les contributions réalisées par chaque membre du groupe dans le cadre du projet sur les données médicales manquantes et le diagnostic de la maladie rénale chronique (CKD).

Il sera mis à jour régulièrement au fur et à mesure de l'avancement du projet.

### Répartition prévisionnelle des tâches

| Étape | Description | Responsable |
|---|---|---|
| 1 | Exploration des données CKD (EDA) | ZHAO Yajie |
| 2 | Nettoyage et préparation des données | ZHAO Yajie |
| 3 et 3.5 | Analyse des mécanismes de valeurs manquantes et modèle de référence (baseline) | ZHAO Yajie |
| 4.1 | Simulation des valeurs manquantes MCAR (10 %, 30 %, 50 %) | ZHAO Yajie |
| 5.1 | Traitement des valeurs manquantes MCAR | Racha |
| 6.1 | Expériences de diagnostic CKD sur les données MCAR | Racha |
| Étapes suivantes | Expériences complémentaires et préparation des livrables | À préciser ensemble |

Cette répartition correspond à l'organisation initiale et pourra être adaptée selon l'avancement du projet.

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
