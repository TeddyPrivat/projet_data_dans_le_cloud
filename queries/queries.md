Repartition des catégories des compteurs

```
[
  {"$group": {"_id": "$categorie", "nb": {"$sum": 1}}},
  {"$sort": {"nb": -1}}
]
```

Répartition par collectivité

```
[
  {"$group": {"_id": "$collectivite", "nb": {"$sum": 1}}},
  {"$project": {"_id": 0, "collectivite": "$_id", "nb": 1}}
]
```

Répartition par catégories et par communes

```
[
  {"$group": {"_id": {"commune": "$nom_commune", "categorie": "$categorie"}, "nb": {"$sum": 1}}},
  {"$project": {"_id": 0, "commune": "$_id.commune", "categorie": "$_id.categorie", "nb": 1}},
  {"$sort": {"nb": -1}}
]
```

Emplacement des compteurs à Rennes et dans sa métropole

```
[
  {"$project": {
      "_id": 0,
      "nom": 1,
      "categorie": 1,
      "nom_commune": 1,
      "longitude": 1,
      "latitude":  1
  }}
]
```

Répartition des sous-types pour les compteurs faisant partie de la catégorie Bâtiment

```
[
  {"$match": {"categorie": "Bâtiment"}},
  {"$group": {"_id": "$sous_type", "nb": {"$sum": 1}}},
  {"$project": {"_id": 0, "sous_type": "$_id", "nb": 1}},
  {"$sort": {"nb": -1}}
]
```
