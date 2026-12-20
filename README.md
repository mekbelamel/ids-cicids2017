# Système de détection d'intrusions multi-classes sur CIC-IDS2017

Projet de TP du module « Machine Learning pour la sécurité des réseaux » (Sujet 1 : IDS).

Auteures : MEKBEL AMEL , MEHENNI SONIA

## Objectif

Construire un IDS multi-classes (trafic normal et 14 familles d'attaques) sur le jeu de données CIC-IDS2017, comparer plusieurs algorithmes avec validation croisée
Analyser de façon critique les performances (faux positifs, fuite de données, biais du dataset, généralisation, déploiement)
Le rapport complet est fourni séparément (PDF)

## Données

Le jeu de données sont des fichiers trop volumineux donc il n'est pas inclus dans le dépôt .

1. Télécharger CIC-IDS2017, version `MachineLearningCSV` 
2. Placer les 8 fichiers CSV dans le dossier `data/`.

Référence : I. Sharafaldin, A. H. Lashkari, A. A. Ghorbani, « Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization », ICISSP, 2018.



## Ordre d'exécution des notebooks

Les notebooks sont dans `notebooks/` et s'exécutent dans cet ordre.

| Notebook | Contenu | Fichiers produits |
|---|---|---|
| `01_exploration.ipynb` | Chargement des 8 CSV, nettoyage (valeurs manquantes et infinies, doublons, colonnes constantes, valeurs négatives, colonne en double) | `data/cic2017_clean.parquet` |
| `02_graphiques.ipynb` | Graphiques d'exploration : classes, durée des flux, corrélation | `figures/classes_log.png`, `hist_duree.png`, `correlation.png` |
| `03_preparation.ipynb` | Séparation train/test (80/20, stratifiée), sous-échantillonnage du train | `data/train_ech.parquet`, `data/test.parquet` |
| `04_selection_variables.ipynb` | Prétraitement, filtre de corrélation, importance Random Forest (69 variables, puis 43, puis 31) | `figures/importances.png`, `results/variables_selectionnees.csv` |
| `05_modeles.ipynb` | Validation croisée de 4 modèles, comparaison du déséquilibre, évaluation sur le test, vérifications de fuite de données | `figures/confusion.png` |

Les dossiers `data/` (non versionné), `figures/` et `results/` sont utilisés par les notebooks. Les graines aléatoires sont fixées (`random_state=42`).

## Méthode en bref

- Nettoyage : 2 830 743 flux bruts réduits à 2 520 798 flux uniques et valides.
- Séparation train/test avant tout calcul dépendant des données, test utilisé une seule fois.
- Prétraitement (médiane, StandardScaler) et SMOTE dans un pipeline, appris sur le train seulement.
- Modèles comparés : régression logistique, arbre de décision, forêt aléatoire, XGBoost.

## Résultats principaux

Modèle retenu : XGBoost, sur 31 variables.

- Test (504 160 flux) : F1 macro 0,885, PR-AUC macro 0,915, taux de faux positifs 0,124 %, environ 5 µs par flux.
- Points faibles : les trois classes Web Attack se confondent entre elles ; Heartbleed, Infiltration et Sql Injection ont trop peu d'exemples de test pour conclure.
- Vérifications de fuite de données : voir la section correspondante du rapport.

## Limites

Jeu de données de laboratoire (trafic simulé), hyperparamètres par défaut, test aléatoire sur l'ensemble des journées (chaque attaque n'existe qu'un seul jour), aucun test sur un autre jeu de données.