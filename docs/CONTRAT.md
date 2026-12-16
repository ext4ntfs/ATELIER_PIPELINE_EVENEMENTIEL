# Contrat d'interface - v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir ensemble en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 ».
> Toute modification ultérieure passe par une PR relue par les rôles concernés.
>
> Validé par : API ☐ · Worker ☑ · Plateforme ☑ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` passé par `secure_filename`) |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f1c9e2a-6b1d-4c8e-9a43-0c2d5e7f8a10",
  "bucket": "uploads",
  "key": "3f1c9e2a-6b1d-4c8e-9a43-0c2d5e7f8a10/rapport.txt",
  "submitted_at": "2026-12-16T14:30:00+00:00"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition (UUID v4, 36 caractères) |
| `status` | S | API puis worker | valeurs possibles : `PENDING`, `DONE`, `FAILED` |
| `filename` | S | API puis worker | nom du fichier déposé |
| `submitted_at` | S | API | date ISO 8601 UTC du dépôt |
| `processed_at` | S | worker | date ISO 8601 UTC du traitement |
| `lines` | N | worker | nombre de lignes (`str.splitlines`) |
| `words` | N | worker | nombre de mots (`str.split`) |
| `bytes` | N | worker | taille en octets |
| `sha256` | S | worker | empreinte SHA-256 hexadécimale (64 caractères) |
| `error` | S | worker | message d'erreur, seulement si `FAILED` |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | multipart, champ `file` (10 Mo max) | `202 {"job_id": "..."}`, `400` champ absent, `413` trop gros |
| `GET /status/<job_id>` | aucune | `200` item DynamoDB (nombres en entiers), `404 {"error": "..."}` |
| `GET /healthz` | aucune | `200 {"status": "ok", "version": "..."}`, `503 {"status": "error"}` si Floci injoignable |
| `GET /metrics` | aucune | `200` format texte Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` + statistiques, `delete_message` |
| Fichier S3 absent | erreur définitive : item `FAILED` + `error`, `delete_message` |
| Message illisible | erreur passagère : visibilité remise à 0, retry, DLQ `jobs-dlq` après 3 réceptions |

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total`, `http_requests_total{route,code}`, `upload_bytes` (histogramme) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total`, `jobs_failed_total`, `job_processing_seconds` (histogramme) |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |
| `METRICS_PORT` (worker) | `9100` |
| `APP_VERSION` (API) | `1.0.0` (build-arg) |

Secrets : `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>` (Docker secrets, mode Swarm). S'ils sont absents (mode compose), repli sur les variables `AWS_ACCESS_KEY_ID` et `AWS_SECRET_ACCESS_KEY`.
