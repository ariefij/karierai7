# Deploy ke GCP Cloud Run

## 1. Siapkan project
```bash
gcloud auth login
gcloud config set project [PROJECT_ID]
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com
```

## 2. Build image
```bash
gcloud builds submit --tag gcr.io/[PROJECT_ID]/karierai
```

## 3. Deploy ke Cloud Run
```bash
ENV_VARS=$(grep -v '^#' .env | xargs | sed 's/ /,/g')

gcloud run deploy karierai   --image gcr.io/[PROJECT_ID]/karierai   --platform managed   --region us-central1   --allow-unauthenticated   --set-env-vars="$ENV_VARS"
```

## 4. Jalankan Streamlit lokal atau deploy terpisah
Streamlit di project ini didesain sebagai client yang memanggil endpoint REST API backend.

## Catatan
- Cloud Run memakai port `8080`.
- Untuk production, secret sebaiknya dipindah ke Secret Manager.
- SQLite cocok untuk demo dan prototyping. Untuk production scale, pertimbangkan Cloud SQL.
