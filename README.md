# CommandesTP

TP PySpark sur les ventes et livraisons de 2025. Le [notebook](notebooks/exercice_livraisons.ipynb) contient les analyses, les graphiques et le modèle MongoDB proposé.

## Lancer le TP

Démarrer Docker, puis lancer les services depuis la racine du dépôt.

```sh
docker-compose up --build -d
```

Ouvrir le [notebook dans JupyterLab](http://localhost:8888/lab/tree/notebooks/exercice_livraisons.ipynb). Pour recalculer les résultats, choisir **Run → Run All Cells**. La progression est visible dans la [Spark UI](http://localhost:4040) pendant l’exécution.

Pour arrêter les services, utiliser `docker-compose down`.

## Fichiers

- `data/` contient le catalogue, le journal des commandes, les communes et les traces GPS par véhicule et par mois.
- `resultats/` accueille les exports. Spark écrit ses journaux dans `events/`.
