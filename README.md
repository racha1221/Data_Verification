# Diagnostic de la maladie rénale chronique avec des données médicales manquantes

## 1. Présentation du projet

Ce projet étudie l'impact des données médicales manquantes sur le diagnostic de la maladie rénale chronique (Chronic Kidney Disease, CKD).

Les principaux objectifs sont les suivants :

- Explorer les données médicales et analyser les valeurs manquantes.
- Étudier les mécanismes de données manquantes : MCAR, MAR et MNAR.
- Simuler différents scénarios de données manquantes.
- Comparer plusieurs méthodes de traitement et d'imputation des valeurs manquantes.
- Évaluer l'impact des valeurs manquantes sur les performances des modèles de classification.
- Étudier la fiabilité, la calibration et la robustesse des modèles de diagnostic.

## 2. Jeu de données

Le projet utilise le jeu de données *Chronic Kidney Disease (CKD)* fourni dans le cadre du cours.

Le jeu de données comprend 24 variables médicales, un identifiant de patient (`id`) et une variable cible (`classification`).

Les données fournies sont divisées en deux ensembles :

- **Ensemble d'entraînement :** 280 patients.
- **Ensemble de test :** réservé à l'évaluation finale et aux tests de robustesse.

L'ensemble d'entraînement est utilisé pour l'exploration, l'analyse des valeurs manquantes et le développement des modèles.

L'ensemble de test est conservé séparément afin d'éviter les fuites de données.

## 3. Organisation du projet

```text
Projet_CKD/
├── notebooks/
│   └── 01_exploration.ipynb
├── results/
│   └── data_dictionary.csv
├── README.md
├── requirements.txt
└── CONTRIBUTIONS.md
```

- `notebooks/` : notebooks Python contenant les analyses et les expériences.
- `results/` : tableaux, graphiques et résultats des analyses.
- `README.md` : présentation et documentation du projet.
- `requirements.txt` : bibliothèques Python nécessaires.
- `CONTRIBUTIONS.md` : répartition et suivi des contributions des membres du groupe.

Les fichiers de données originaux sont conservés séparément et ne sont pas modifiés.

## 4. Analyse exploratoire des données (Étape 1)

La première étape comprend :

- L'exploration de la structure du jeu de données avec Pandas.
- L'identification des variables et de leurs types.
- L'analyse de la répartition des classes CKD / notCKD.
- Le calcul du nombre et du pourcentage de valeurs manquantes par variable.
- L'analyse des valeurs manquantes au niveau des patients.
- La visualisation des valeurs manquantes avec Missingno.
- L'étude des distributions des variables numériques.
- L'identification des premiers problèmes de qualité des données.
- La création d'un dictionnaire des variables (*Data Dictionary*).

### Principaux résultats

L'analyse exploratoire de l'ensemble d'entraînement a permis d'obtenir les résultats suivants :

- **Nombre de patients :** 280.
- **Patients CKD :** 174 (62,14 %).
- **Patients notCKD :** 106 (37,86 %).
- **Patients avec des données complètes :** 107 (38,21 %).
- **Patients présentant au moins une valeur manquante :** 173 (61,79 %).
- **Variables les plus touchées par les valeurs manquantes :** `rbc` (38,21 %), `rc` (33,57 %) et `wc` (27,86 %).

Plusieurs problèmes de qualité ont également été identifiés :

- Les variables `wc` et `rc` contiennent des marqueurs de valeurs manquantes non reconnus automatiquement par Pandas.
- Les variables `dm` et `cad` présentent des caractères de tabulation supplémentaires dans certaines modalités.
- La variable `sg` est considérée comme une variable catégorielle ordinale dans notre analyse.
- Certaines valeurs extrêmes des variables `sc`, `sod` et `pot` nécessitent une vérification lors du nettoyage.

L'analyse a également montré une différence importante dans la répartition des classes entre les patients complets et incomplets. Cette observation devra être prise en compte lors des simulations de données manquantes.

## 5. Exécution du projet

Installer les bibliothèques Python nécessaires :

```bash
pip install -r requirements.txt
```

Ouvrir ensuite le notebook :

`notebooks/01_exploration.ipynb`

Le fichier d'entraînement `kidney_disease_train.csv` doit être disponible à l'emplacement indiqué dans le notebook.

## 6. Avancement du projet

| Étape | Description | Statut |
|---|---|---|
| 1 | Exploration des données CKD | Terminée |
| 2 | Nettoyage et préparation des données | À faire |
| 3 et 3.5 | Analyse des mécanismes de valeurs manquantes et modèle de référence | À faire |
| 4 | Simulation des valeurs manquantes (MCAR, MAR, MNAR) | À faire |
| 5 | Traitement des valeurs manquantes | À faire |
| 6 | Expériences de diagnostic CKD | À faire |
| 7 | Calibration et interprétation des modèles | À faire |
| 8 | Tests de robustesse | À faire |
| 9 | Tableau de bord, rapport et présentation finale | À faire |

## 7. Contributions

La répartition du travail et les contributions de chaque membre sont documentées dans le fichier `CONTRIBUTIONS.md`.
