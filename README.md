# Lakehouse local : Trino + Iceberg + MinIO + PostgreSQL

Cette stack fournit :

- MinIO/S3 pour les fichiers bruts et les donnees Iceberg.
- PostgreSQL pour les metadonnees du Hive Metastore.
- Hive Metastore comme catalogue partage par les tables brutes et Iceberg.
- Trino pour interroger les CSV/Parquet bruts et les tables Iceberg en SQL.
- Lakehouse Studio pour uploader, explorer S3, requeter Trino et discuter avec les donnees.

## Demarrer et verifier

```powershell
.\scripts\start.ps1
.\scripts\verify.ps1
```

Interfaces :

| Service | Adresse | Identifiants |
|---|---|---|
| Trino UI / SQL | http://localhost:8080 | utilisateur libre, par exemple `powerbi` |
| MinIO Console | http://localhost:9001 | `minioadmin` / `minioadmin123` |
| MinIO S3 API | http://localhost:9000 | memes identifiants |
| PostgreSQL | `localhost:5432/metastore` | `hive` / `hive_password` |
| Hive Metastore | `localhost:9083` | Thrift |
| Lakehouse Studio | http://localhost:3000 | Interface upload, SQL et assistant |

Exemple SQL :

```powershell
docker compose exec trino trino --server http://localhost:8080 --user admin
```

```sql
SELECT * FROM raw.demo.sales_csv;
SELECT * FROM iceberg.analytics.sales;
SELECT * FROM iceberg.analytics."sales$snapshots";
```

## Importer le futur dataset Kaggle

Chargez un CSV ou Parquet dans MinIO :

```powershell
.\scripts\upload-data.ps1 -File "C:\chemin\dataset.parquet" -Destination "kaggle/dataset"
```

Le fichier arrive dans `s3://raw/kaggle/dataset/`. Adaptez ensuite
`sql/import_parquet_template.sql` a son schema, puis executez :

```powershell
Get-Content -Raw .\sql\import_parquet_template.sql |
  docker compose exec -T trino trino --server http://localhost:8080 --user admin
```

## Power BI

Power BI Desktop est installe et le connecteur communautaire Trino est copie ici :

```text
C:\Users\bouzoubaa\Documents\Microsoft Power BI Desktop\Custom Connectors\Trino.mez
```

Ce connecteur communique directement avec l'API REST de Trino. Aucun pilote ODBC
n'est necessaire.

Le connecteur n'etant pas signe par Microsoft, activez-le une fois dans Power BI :

1. Ouvrez **Fichier > Options et parametres > Options > Securite**.
2. Dans **Extensions de donnees**, autorisez le chargement des extensions sans validation.
3. Redemarrez Power BI Desktop.
4. Choisissez **Obtenir des donnees > Trino**.

Parametres de connexion :

| Champ | Valeur |
|---|---|
| Server | `localhost` |
| Port | `8080` |
| Catalog | `iceberg` |
| Username | `powerbi` |

Le fichier `powerbi/PowerQuery.m` contient une requete prete a coller dans
l'editeur avance Power Query.

## Lakehouse Studio

Ouvrez http://localhost:3000.

- Tous les fichiers originaux sont conserves dans `s3://raw/uploads/`.
- CSV, TSV, JSON, Parquet et Excel sont normalises en Parquet puis publies
  automatiquement dans `iceberg.uploads`.
- PDF, DOCX, texte, images et autres fichiers non structures restent dans S3.
  Leurs metadonnees et le texte extractible sont stockes dans
  `iceberg.analytics.uploaded_files`.
- L'editeur SQL execute des requetes Trino en lecture seule.
- L'assistant IA local Ollama transforme les demandes en francais en SQL Trino
  controle, puis execute la requete en lecture seule.

L'assistant utilise Ollama en local, donc aucun compte externe n'est necessaire.
Le modele par defaut se configure dans `.env` :

```text
OLLAMA_MODEL=qwen2.5-coder:1.5b
```

Pour changer de modele, modifiez cette valeur puis relancez :

```powershell
docker compose up -d --build ollama-init lakehouse-ui
```

Le backend envoie au modele le schema reel des tables, demande une reponse JSON
structuree, valide que le SQL est en lecture seule, puis execute la requete via
Trino. Si le modele local n'est pas disponible, un moteur de secours gere les
demandes simples comme `liste les fichiers`, `combien de lignes` ou
`affiche le revenu total par pays`.

## Arreter

```powershell
docker compose down
```

Pour supprimer aussi toutes les donnees :

```powershell
docker compose down -v
```
