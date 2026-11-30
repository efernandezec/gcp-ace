### Crear Bucket: contenedor de datos
gcloud storage buckets create gs://qwiklabs-gcp-03-98025b5a62db \
    --default-storage-class=STANDARD \
    --location=US-CENTRAL1 \
    --uniform-bucket-level-access \
    --public-access-prevention