# Compteurs d'eau de Rennes Métropole : ETL, classification et clustering par typologie

Projet de bout en bout autour du jeu de données ouvert des compteurs d'eau de Rennes Métropole : récupération via API, nettoyage, stockage dans MongoDB (Atlas), analyse par machine learning, visualisation avec Metabase et conteneurisation avec Docker.

## Sommaire

1. [Objectifs](#objectifs)
2. [Données](#données)
3. [Architecture](#architecture)
4. [Structure du dépôt](#structure-du-dépôt)
5. [Installation et lancement](#installation-et-lancement)
6. [Méthodologie et résultats](#méthodologie-et-résultats)
7. [Visualisation avec Metabase](#visualisation-avec-metabase)
8. [Limites](#limites)
9. [Pistes d'amélioration](#pistes-damélioration)

## Objectifs

- Construire un pipeline de données complet : **Extract** (API Rennes Métropole), **Transform** (pandas), **Load** (MongoDB Atlas).
- Prédire la **catégorie** d'un compteur (Bâtiment, Assainissement, Arrosage...) à partir de son nom, de son adresse et de son contexte, comme outil de contrôle qualité.
- Construire une **typologie des compteurs de la catégorie Bâtiment** (logements, scolaire, sport, culture...), qui regroupe près de la moitié du jeu de données.
- Visualiser les résultats dans un tableau de bord **Metabase**.

## Données

- **Source** : portail Open Data de Rennes Métropole, jeu `conso_eau_vdr_rm` (API Explore v2.1).
- **Contenu** : 1 111 compteurs, avec identifiant, contrat souscrit, collectivité, catégorie, nom, adresse, commune, équipe de télérelève et coordonnées géographiques.
- **Point important** : malgré son nom, ce jeu est un **registre de points de comptage**. Il ne contient **aucune valeur de consommation**, ce qui exclut toute régression sur le volume consommé.

Répartition des catégories :

| Catégorie      | Compteurs                                  |
| -------------- | ------------------------------------------ |
| Bâtiment       | 519                                        |
| Assainissement | 246                                        |
| Arrosage       | 186                                        |
| Sanitaire      | 61                                         |
| Gens du voyage | 38                                         |
| Manifestation  | 28                                         |
| Process        | 27                                         |
| Site sportif   | 6 (exclue de la classification, trop rare) |

## Architecture

```
API Rennes Métropole ──► pandas (nettoyage) ──► MongoDB Atlas ──► Scikit-learn (notebooks)
                                                     │
                                                     └──► Metabase (Docker, local) ──► tableau de bord
```

Transformations principales avant le chargement :

- éclatement de la colonne JSON des coordonnées en `longitude` et `latitude` ;
- conversion des `NaN` en `None` et des types numpy en types Python natifs ;
- chargement par **upsert** sur `id_conso_eau_vdr_rm` (script relançable sans doublons).

## Structure du dépôt

```
.
├── docs/
    ├── Images et pdf du dashboard
├── notebooks/
│   ├── etl_google_colab.ipynb        # extraction, nettoyage, chargement MongoDB depuis Google Colab
├── models/
    |── classification.ipynb          # classification de la catégorie
    |── clustering.ipynb              # typologie des Bâtiments (règles + K-means)
|── queries/
    |── queries.md
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example                     # modèle de configuration (sans secret)
├── .gitignore
|── .dockerignore
└── README.md
```

## Installation et lancement

### Prérequis

- Python 3.12
- Docker et Docker Compose
- Un cluster MongoDB Atlas (ou une instance MongoDB locale)

### Configuration

Crée un fichier `.env` à la racine (jamais versionné) :

```
MONGODB_URL=mongodb+srv://<utilisateur>:<mot_de_passe>@<cluster>.mongodb.net/projet_cloud?retryWrites=true&w=majority
```

Points d'attention :

- le nom de la base (`projet_cloud`) doit figurer dans l'URI, après le `/` ;
- les caractères spéciaux du mot de passe doivent être encodés (`@` devient `%40`) ;
- l'adresse IP de la machine doit être autorisée dans Atlas (_Network Access_).

### En local

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

Puis exécuter les notebooks dans l'ordre : `etl`, `classification`, `clustering`.

### Avec Docker

```bash
docker build -t compteurs-ml .
docker run --rm --env-file .env -v "$(pwd)/output:/app/output" compteurs-ml
```

### Metabase

```bash
docker compose up -d
```

Ouvrir http://localhost:3000, créer le compte administrateur, puis _Admin > Databases > Add database > MongoDB_ et renseigner l'URI de connexion (avec le nom de la base).

Les dashboards sont stockés dans le volume Docker `metabase-data`, et ne sont **pas** versionnés : un nouveau clone démarre avec un Metabase vide. Les requêtes natives sont dans `queries/` et des captures du tableau de bord se trouvent ci-dessous.

> Attention : `docker compose down -v` et `docker volume prune` suppriment le volume et donc les dashboards.

## Méthodologie et résultats

### 1. Classification de la catégorie

**Objectif** : prédire `categorie` à partir du registre, comme outil de contrôle qualité (repérer des catégories probablement mal renseignées, suggérer une catégorie pour de nouveaux compteurs).

**Modèle** : régression logistique (`class_weight="balanced"`) sur des variables textuelles (TF-IDF mots et caractères sur `nom`, mots sur `adresse`), catégorielles (collectivité, commune, contrat) et numériques standardisées (coordonnées, équipe de télérelève).

**Validation** : `StratifiedGroupKFold` à 5 plis, avec des groupes spatiaux d'environ 1 km pour éviter qu'un compteur voisin se retrouve à la fois dans l'entraînement et le test. Métrique principale : **F1 macro**, adaptée au déséquilibre des classes.

| Scénario                         | F1 macro | Accuracy |
| -------------------------------- | -------- | -------- |
| Baseline (toujours « Bâtiment ») | 0,09     | ~47 %    |
| Sans le nom (contexte seul)      | 0,32     | 51 %     |
| **Avec le nom**                  | **0,82** | **92 %** |

Lecture :

- Avec le nom, les grandes classes sont très bien reconnues (Assainissement 0,95, Bâtiment 0,94, Arrosage 0,91, Gens du voyage 0,99, Sanitaire 0,93). **Process (0,44)** et **Manifestation (0,57)** restent fragiles, avec respectivement 27 et 28 exemples.
- Ce score élevé repose surtout sur des mots-clés présents dans le nom : il montre que les noms sont cohérents avec les catégories, plus qu'il ne prouve une capacité de prédiction fine.
- Sans le nom, la position et le contexte administratif ne suffisent pas à déterminer l'usage d'un compteur. Seule la catégorie Assainissement reste bien identifiée (0,86).

### 2. Typologie des compteurs « Bâtiment »

**Objectif** : distinguer des sous-types au sein de la catégorie la plus nombreuse et la plus hétérogène (519 compteurs).

**Démarche** :

| Essai                                                  | Résultat                                                                     | Conclusion                                             |
| ------------------------------------------------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------ |
| K-means sur TF-IDF libre                               | Clusters formés autour de noms propres de sites, un bloc fourre-tout de 46 % | Pas de typologie par type de bâtiment                  |
| K-means sur TF-IDF nettoyé (stop words, sans chiffres) | Un cluster de 71 %                                                           | Silhouette plus haute mais clusters moins lisibles     |
| K-means sur vocabulaire de types                       | Familles nettes, mais cluster dominant d'environ 51 %                        | Silhouette gonflée par les vecteurs nuls ou identiques |
| **Règle de mots-clés**                                 | **Environ 74 % des compteurs classés**, libellés lisibles                    | **Retenue comme typologie finale**                     |

Répartition obtenue avec la règle de mots-clés :

| Sous-type          | Compteurs |
| ------------------ | --------- |
| Non classé         | 137       |
| Scolaire/enfance   | 100       |
| Logement           | 84        |
| Vie associative    | 55        |
| Sport              | 46        |
| Technique/stockage | 38        |
| Culture            | 30        |
| Administration     | 19        |
| Marché             | 7         |
| Espaces verts      | 3         |

**Comparaison règle / K-means** (K-means, k = 8, sur vocabulaire de types) :

- **Logement** : 70 des 84 compteurs se retrouvent dans un seul cluster, qui ne contient presque rien d'autre.
- **Technique/stockage**, **Vie associative**, **Sport** : concentrés pour l'essentiel dans un cluster dédié.
- **Scolaire/enfance** : subdivisée par K-means en sous-groupes cohérents (crèches, restauration et élémentaire, gymnases et groupes scolaires).
- **Cluster 0 (264 compteurs)** : regroupe les non classés (126) et les familles rares (administration, marché, culture, espaces verts), trop peu fréquentes pour être isolées par K-means.

**Conclusion** : sur les familles nombreuses, la règle et le clustering convergent, ce qui valide en partie la règle. Sur les familles rares, seule la règle fonctionne. La règle constitue donc la typologie finale, et le clustering sert d'outil d'exploration pour identifier les mots-clés. Le tableau croisé mesure l'accord entre deux méthodes qui partagent le même vocabulaire : il ne prouve pas l'exactitude de la règle.

## Visualisation avec Metabase

Requêtes principales (pipelines d'agrégation MongoDB, dossier `queries/`) :

- répartition des compteurs par catégorie, par commune et par collectivité ;
- carte à épingles des compteurs (longitude et latitude en champs numériques) ;
- répartition des sous-types de la catégorie Bâtiment.

Metabase ne lit pas les champs GeoJSON comme des géométries : les coordonnées sont donc projetées en colonnes numériques pour la carte.

Le visuel du dashboard créé est dans le dossier docs, qui répertorie toutes les images du dashboard, il sera présenté en direct lors de la soutenance, ce qui permettra d'avoir plus d'informations avec ces KPI dynamiques.

## Limites

- Aucune donnée de consommation : pas de régression, de prévision ni de détection de fuites possibles.
- Classes très petites (Process, Manifestation, Espaces verts) : scores instables et peu interprétables.
- La classification avec le nom s'appuie sur des mots-clés : elle sert surtout au contrôle qualité, pas à une prédiction à partir du seul contexte.
- Les clusters K-means sont exploratoires : ils dépendent de k, du vocabulaire et du prétraitement, et la silhouette est faussée par les vecteurs identiques.
- La précision de la règle `sous_type` n'est pas garantie : elle prend la première correspondance, et un nom peut être mal classé.
- Metabase tourne en local et n'est pas accessible publiquement.

## Pistes d'amélioration

- Analyser les erreurs de la classification avec le nom : elles peuvent révéler de vraies erreurs d'étiquetage dans les données sources.
- Regrouper ou enrichir les classes trop petites, ou collecter davantage d'exemples.
- Ajouter des variables de voisinage (catégorie dominante des compteurs proches), un modèle d'arbres (LightGBM) ou des embeddings de phrases multilingues.
- Réduire le « Non classé » en enrichissant les mots-clés, en s'appuyant sur les noms non classés.
- Joindre des données de **volumes consommés** via l'identifiant du compteur, pour permettre une vraie régression et de la détection d'anomalies.

## Source des données

Rennes Métropole, portail Open Data : https://data.rennesmetropole.fr
