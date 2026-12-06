# Analyse exploratoire de la biodiversité végétale

Projet de recherche reproductible réalisé dans le cadre du TP1. Le notebook explore un jeu de données de plantes : structure et qualité des données, statistiques descriptives, répartition des espèces et des sites, et relations visuelles entre mesures environnementales et végétales.

## Structure du projet

```text
Plant_Biodiversity_Project_Final/
├── data/          # Fichiers de données source
├── notebooks/     # Notebook d'analyse Jupyter
├── figures/       # Graphiques exportés par le notebook
├── results/       # Tableaux descriptifs exportés
├── README.md
└── requirements.txt
```

- `data/plants_tp1-0-1.csv` : données utilisées par le notebook.
- `data/plants_tp1-0-1.xlsx` : fichier Excel fourni avec le TP.
- `notebooks/01_analyse_exploratoire.ipynb` : analyse et visualisations.
- `figures/` : graphiques PNG enregistrés lors de l'exécution, dont la répartition des observations, les moyennes de biomasse et les relations entre mesures.
- `results/` : tableaux CSV enregistrés lors de l'exécution : statistiques descriptives, effectifs par espèce et site, biomasse moyenne par espèce et par site, et corrélation de Pearson entre surface foliaire et biomasse.
- `requirements.txt` : bibliothèques Python nécessaires.

## Reproduire l'analyse

1. Cloner ou télécharger ce dépôt.
2. Ouvrir le dossier du projet dans VS Code.
3. Installer Python et l'extension Jupyter de VS Code si nécessaire.
4. Installer les dépendances depuis le dossier du projet :

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Ouvrir `notebooks/01_analyse_exploratoire.ipynb`, choisir le noyau Python installé, puis utiliser **Run All**.

Le notebook cherche le CSV dans `data/` depuis la racine du projet ou dans `../data/` depuis le dossier `notebooks/`. Il crée `figures/` et `results/` si nécessaire, puis y enregistre les graphiques et les tableaux descriptifs. Les versions des dépendances directes sont fixées dans `requirements.txt`.

## Résultats principaux

Le fichier source contient 240 observations et 7 variables. Le contrôle trouve 17 valeurs manquantes (Rainfall : 5, Height : 4, Leaf_area : 5, Biomass : 3) et aucune ligne dupliquée. L'analyse conserve 237 lignes après exclusion des trois lignes sans Biomass; les autres valeurs manquantes restent prises en compte variable par variable. Les valeurs atypiques sont repérées par la règle IQR sans être supprimées automatiquement. La corrélation de Pearson entre Leaf_area et Biomass, calculée sur 232 paires complètes, vaut r = 0,857 et indique une association linéaire positive forte dans cet échantillon. Les graphiques et les moyennes décrivent l'échantillon; ils ne permettent pas de conclure à une causalité.

## Limites

L'analyse porte sur les seules observations fournies. Les valeurs manquantes limitent les résumés de certaines variables ; les résultats ne doivent donc pas être interprétés comme une preuve de causalité ni généralisés au-delà de ce jeu de données.
