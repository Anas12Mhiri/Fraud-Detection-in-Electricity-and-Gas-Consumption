# Nettoyage et création des features — Détection de fraude STEG

Cette partie du projet (Personne 2) transforme les factures brutes de la STEG en une table propre, avec **une ligne par client**. Cette table sert ensuite à entraîner les modèles qui détectent les clients frauduleux (`target = 1`).

Elle fait suite à l'analyse exploratoire (EDA, Personne 1) et prépare la modélisation (Personne 3).

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `CLEANING_STEG_clients_factures.ipynb` | Notebook complet : nettoyage, découpage, features, vérifications |
| `data_processed/features_train.parquet` | 108 394 clients (80 %), avec `target` : entraînement et validation croisée |
| `data_processed/features_holdout.parquet` | 27 099 clients (20 %), avec `target` : évaluation finale uniquement |
| `data_processed/features_test.parquet` | 58 069 clients, sans `target` : prédictions finales |
| `data_processed/dictionnaire_features.csv` | Définition et justification de chaque feature |
| `data_processed/parametres_nettoyage.json` | Seuils et durées appris sur le train |

## Données brutes

Les données brutes ne sont pas dans le dépôt, car elles sont trop volumineuses. Il faut les télécharger depuis [Kaggle](https://www.kaggle.com/datasets/mrmorj/fraud-detection-in-electricity-and-gas-consumption) :

- `client_train.csv`
- `client_test.csv`
- `invoice_train.csv` (le fichier complet contient **4 476 749 lignes**)
- `invoice_test.csv`

## Exécuter le notebook

1. Installer les bibliothèques :

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn pyarrow jupyter
   ```

2. Ouvrir le notebook et adapter le chemin du dossier des données dans les premières cellules de code (section 3).
3. Exécuter toutes les cellules dans l'ordre (**Restart**, puis **Run All**).

Les résultats sont écrits dans `data_processed/`. La dernière partie du notebook vérifie automatiquement les fichiers produits.

## Étapes du travail

1. **Nettoyage**
   - Lignes décalées d'une colonne : les valeurs sont remises à leur place.
   - Jour et mois inversés dans une partie des dates : après correction, la continuité des index de compteur passe d'environ 62 % à 93 %.
   - Reculs d'index lus comme un tour complet du compteur (fausse consommation de 999 910) : la consommation est mise à 0.
   - Doublons : seules les lignes strictement identiques sont supprimées.
2. **Découpage train / hold-out** : par client et stratifié, avec 5,58 % de fraudeurs dans chaque ensemble.
3. **Paramètres** : les seuils et les durées sont calculés sur le train seulement, pour éviter la fuite de données.
4. **Features** : 39 indicateurs par client (profil, historique de facturation, consommation, compteurs et relevés, anomalies d'index).

Aucun client n'est supprimé pendant le nettoyage.

## Résultats principaux

L'AUC mesure la capacité d'une feature, utilisée seule, à distinguer les fraudeurs (0,5 = aucune information).

| Feature | AUC (train) | Observation |
|---|---|---|
| `nb_compteurs` | 0,70 | Les fraudeurs ont eu plus de compteurs |
| `conso_max_elec` | 0,67 | Leurs pics de consommation électrique sont plus hauts |
| `nb_factures` | 0,66 | Ils ont plus de factures |
| `chute_annuelle_max_elec` | 0,64 | Leur consommation a connu de plus fortes baisses |

Aucune feature ne suffit seule : il faut un modèle qui les combine.

## Utiliser les tables pour la modélisation

```python
import pandas as pd

train = pd.read_csv("data_processed/features_train.csv")
X_train = train.drop(columns=["client_id", "target"])
y_train = train["target"]
```

- `disrict`, `client_catg` et `region` sont des codes : il faut les encoder, en apprenant l'encodage sur le train.
- Le hold-out ne doit servir ni à entraîner, ni à choisir le modèle ou le seuil.

## Limites

- `target` indique les fraudes **détectées** : un client ancien a eu plus d'occasions d'être contrôlé.
- Les résultats montrent des associations, pas des causes.
- Les tranches de consommation de la STEG ont changé en 2014. Les features `part_niveau_2`, `part_niveau_3` et `part_niveau_4` mélangent donc deux systèmes de tranches et sont à interpréter avec prudence.
