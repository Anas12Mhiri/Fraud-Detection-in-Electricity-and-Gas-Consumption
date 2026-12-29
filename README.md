# Détection de fraude STEG — analyse exploratoire

## Objectif

Ce projet explore les données de clients et de factures de la STEG (Tunisie) afin de mieux comprendre les variables disponibles et leur relation avec la cible `target`, qui indique les clients frauduleux. Le notebook actuel est consacré à l’analyse exploratoire des données (EDA) et à leur visualisation. Il ne réalise pas de nettoyage définitif, de préparation pour un modèle ni d’entraînement.

## Contenu du dépôt

Le dépôt contient un notebook : [`notebooks/EDA_STEG_clients_factures.ipynb`](notebooks/EDA_STEG_clients_factures%20.ipynb). Il couvre notamment :

- l’exploration des tables clients et factures, de leurs types et valeurs manquantes ;
- les distributions des variables catégorielles, des consommations et de la cible ;
- les dates de création des clients et de facturation ;
- les relations descriptives entre les attributs clients, les agrégats de factures par client et `target` ;
- une comparaison des distributions clients entre train et test, puis une synthèse des constats.

Les conversions de dates et agrégations par client sont temporaires et destinées à l’analyse. Les constats observés sont descriptifs : ils ne démontrent pas de causalité.

## Données

Le notebook attend les quatre fichiers Kaggle suivants dans le répertoire courant, à la racine du dépôt, car il les charge avec des chemins relatifs directs :

```text
client_train.csv
client_test.csv
invoice_train.csv
invoice_test.csv
```

Téléchargez-les depuis [Fraud Detection in Electricity and Gas Consumption](https://www.kaggle.com/datasets/mrmorj/fraud-detection-in-electricity-and-gas-consumption). Ouvrez le notebook depuis la racine du dépôt et conservez les noms de fichiers ci-dessus. Le fichier d’exemple de soumission n’est pas utilisé par l’EDA. Les CSV ne sont pas suivis par Git.

## Installation et exécution

Python 3.10 ou plus récent est recommandé. Depuis la racine du dépôt :

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux : source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install seaborn
python -m ipykernel install --user --name steg-eda --display-name "Python (steg-eda)"
```

Dans Jupyter ou VS Code, sélectionnez le kernel `Python (steg-eda)`, ouvrez le notebook et exécutez ses cellules dans l’ordre.

## Principaux constats documentés

- Le jeu d’entraînement contient 135 493 clients et 4 476 749 factures. La cible est déséquilibrée : 7 566 clients (5,58 %) sont dans la classe `1`.
- Les tables clients ne présentent pas de valeurs manquantes dans les contrôles du notebook. Des valeurs manquantes et des modalités inhabituelles sont observées dans certaines colonnes de factures ; elles sont signalées pour investigation, sans correction dans cette EDA.
- Les consommations sont très asymétriques et comportent des valeurs extrêmes. `months_number` présente également des valeurs extrêmes qui influencent fortement sa moyenne agrégée par client.
- Plusieurs colonnes numériques sont des codes ou des identifiants : leur corrélation numérique ne constitue pas nécessairement une relation métier interprétable.
- Les proportions des principales catégories clients sont proches entre train et test. Les différences observées selon `target` restent des associations descriptives.

## Limites et suite du travail

Cette version du projet s’arrête à l’EDA. Les règles de nettoyage, la construction définitive des variables, la validation d’un modèle et le choix d’un seuil de décision restent à définir dans des étapes ultérieures. Les codes rares et valeurs extrêmes doivent être vérifiés avec la documentation métier avant toute décision de traitement.
