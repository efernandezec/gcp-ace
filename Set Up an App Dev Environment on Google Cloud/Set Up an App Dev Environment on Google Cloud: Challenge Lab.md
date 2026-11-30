https://www.skills.google/course_templates/637/labs/592550

# Guía Completa y Unificada: Arquitectura Event-Driven con Cloud Storage, Pub/Sub, Cloud Run Functions e IAM (Consola + CLI)

Esta guía consolida la arquitectura orientada a eventos en Google Cloud, el flujo operativo completo por **Línea de Comandos (Challenge Lab GSP315)** para desplegar una **Cloud Run function (2nd Gen)** disparada por eventos de **Cloud Storage** que publica notificaciones en **Cloud Pub/Sub**, la gestión de permisos **IAM**, su equivalencia en la **Consola Web**, y la resolución de errores críticos de permisos y contenedores para la certificación **Associate Cloud Engineer (ACE)**.

---

## 1. Fundamentos Conceptuales de la Arquitectura Event-Driven en GCP

- **Cloud Run Functions (2nd Generation):** A diferencia de la 1ra generación, las funciones de 2da generación se construyen y ejecutan directamente sobre **Cloud Run** y utilizan **Eventarc** como bus de eventos. Esto ofrece mayor tiempo de ejecución (hasta 60 minutos para eventos), mayor concurrencia por instancia y soporte nativo para el estándar **CloudEvents**.
- **Flujo de Eventos con Eventarc (`google.cloud.storage.object.v1.finalized`):**
  1. Un usuario sube un archivo al bucket de **Cloud Storage**.
  2. El agente de servicio de Cloud Storage (`service-<PROJECT_NUMBER>@gs-project-accounts.iam.gserviceaccount.com`) emite un evento hacia **Eventarc** (que internamente usa un tópico y suscripción de Pub/Sub gestionados por Google).
  3. **Eventarc** invoca mediante HTTP POST el endpoint de **Cloud Run** enviando un payload en formato `CloudEvent` (`cloudEvent.data.bucket` y `cloudEvent.data.name`).
  4. La función descarga la imagen, genera una miniatura (`_64x64_thumbnail`) y publica el nombre del nuevo archivo en un tópico de **Cloud Pub/Sub**.
- **Prevención de Bucles Infinitos (Recursión):** Como el código escribe la miniatura en el **mismo bucket** que dispara la función, se volverá a generar un evento `finalized`. El código evita un bucle infinito mediante la condición `if (fileName.search("64x64_thumbnail") === -1)`, ignorando cualquier archivo que ya contenga ese sufijo.
- **IAM y Agentes de Servicio (Service Agents):** En arquitecturas desacopladas, no basta con los permisos de tu usuario; los servicios internos de Google requieren roles explícitos para comunicarse entre sí:
  - `roles/pubsub.publisher`: Permite que el agente de servicio de Cloud Storage publique eventos hacia Eventarc.
  - `roles/eventarc.eventReceiver`: Permite que la Service Account que ejecuta la función reciba eventos de Eventarc.
  - `roles/run.invoker`: Permite que el trigger de Eventarc invoque el servicio subyacente de Cloud Run.

---

## 2. Flujo Completo en Cloud Shell / CLI (Challenge Lab GSP315)

### Configuración Inicial y Variables de Entorno
```bash
# Definir las variables exactas proporcionadas en el panel del laboratorio
export REGION="<REGION>"
export BUCKET_NAME="<BUCKET_NAME>"
export TOPIC_NAME="<TOPIC_NAME>"
export FUNCTION_NAME="<CLOUD_RUN_FUNCTION_NAME>"
export PREV_ENGINEER="<USERNAME_2>"

export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format="value(projectNumber)")

# Configurar región por defecto y habilitar APIs necesarias
gcloud config set compute/region $REGION
gcloud services enable \
  artifactregistry.googleapis.com \
  cloudfunctions.googleapis.com \
  cloudbuild.googleapis.com \
  eventarc.googleapis.com \
  run.googleapis.com \
  logging.googleapis.com \
  pubsub.googleapis.com
```

### Task 1: Crear el Bucket Regional en Cloud Storage
```bash
# Crear bucket regional en la ubicación especificada
gcloud storage buckets create gs://$BUCKET_NAME --location=$REGION
```

### Task 2: Crear el Tópico de Cloud Pub/Sub
```bash
# Crear el tópico donde la función publicará las notificaciones de miniaturas
gcloud pubsub topics create $TOPIC_NAME
```

### Task 3: Preparar Permisos IAM, Código Fuente y Desplegar Cloud Run Function (2nd Gen)

#### Paso 3.1: Configurar Roles IAM para los Agentes de Servicio (Evita fallos de Eventarc)
```bash
# 1. Permitir que el agente de Cloud Storage publique eventos hacia Eventarc
GCS_SERVICE_ACCOUNT="service-${PROJECT_NUMBER}@gs-project-accounts.iam.gserviceaccount.com"
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${GCS_SERVICE_ACCOUNT}" \
  --role="roles/pubsub.publisher"

# 2. Permitir que la Compute Engine default service account reciba eventos e invoque Cloud Run
COMPUTE_SA="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${COMPUTE_SA}" \
  --role="roles/eventarc.eventReceiver"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${COMPUTE_SA}" \
  --role="roles/run.invoker"
```

#### Paso 3.2: Crear Directorio y Archivos (`index.js` y `package.json`)
```bash
mkdir -p ~/memories-function && cd ~/memories-function

# Generar index.js inyectando dinámicamente $FUNCTION_NAME y $TOPIC_NAME
cat <<EOF> index.js
const functions = require('@google-cloud/functions-framework');
const { Storage } = require('@google-cloud/storage');
const { PubSub } = require('@google-cloud/pubsub');
const sharp = require('sharp');

functions.cloudEvent('${FUNCTION_NAME}', async cloudEvent => {
  const event = cloudEvent.data;

  console.log(\`Event: \${JSON.stringify(event)}\`);
  console.log(\`Hello \${event.bucket}\`);

  const fileName = event.name;
  const bucketName = event.bucket;
  const size = "64x64";
  const bucket = new Storage().bucket(bucketName);
  const topicName = "${TOPIC_NAME}";
  const pubsub = new PubSub();

  if (fileName.search("64x64_thumbnail") === -1) {
    const filename_split = fileName.split('.');
    const filename_ext = filename_split[filename_split.length - 1].toLowerCase();
    const filename_without_ext = fileName.substring(0, fileName.length - filename_ext.length - 1);

    if (filename_ext === 'png' || filename_ext === 'jpg' || filename_ext === 'jpeg') {
      console.log(\`Processing Original: gs://\${bucketName}/\${fileName}\`);
      const gcsObject = bucket.file(fileName);
      const newFilename = \`\${filename_without_ext}_64x64_thumbnail.\${filename_ext}\`;
      const gcsNewObject = bucket.file(newFilename);

      try {
        const [buffer] = await gcsObject.download();
        const resizedBuffer = await sharp(buffer)
          .resize(64, 64, {
            fit: 'inside',
            withoutEnlargement: true,
          })
          .toFormat(filename_ext)
          .toBuffer();

        await gcsNewObject.save(resizedBuffer, {
          metadata: {
            contentType: \`image/\${filename_ext}\`,
          },
        });

        console.log(\`Success: \${fileName} -> \${newFilename}\`);

        await pubsub
          .topic(topicName)
          .publishMessage({ data: Buffer.from(newFilename) });

        console.log(\`Message published to \${topicName}\`);
      } catch (err) {
        console.error(\`Error: \${err}\`);
      }
    } else {
      console.log(\`gs://\${bucketName}/\${fileName} is not an image I can handle\`);
    }
  } else {
    console.log(\`gs://\${bucketName}/\${fileName} already has a thumbnail\`);
  }
});
EOF

# Generar package.json con las dependencias requeridas
cat <<EOF> package.json
{
  "name": "thumbnails",
  "version": "1.0.0",
  "description": "Create Thumbnail of uploaded image",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "@google-cloud/functions-framework": "^3.0.0",
    "@google-cloud/pubsub": "^2.0.0",
    "@google-cloud/storage": "^6.11.0",
    "sharp": "^0.32.1"
  },
  "devDependencies": {},
  "engines": {
    "node": ">=4.3.2"
  }
}
EOF
```

#### Paso 3.3: Desplegar la Función y Probarla
```bash
# Desplegar Cloud Run Function (2nd Gen) con trigger de Cloud Storage
gcloud functions deploy $FUNCTION_NAME \
  --gen2 \
  --runtime=nodejs22 \
  --region=$REGION \
  --source=. \
  --entry-point=$FUNCTION_NAME \
  --trigger-bucket=$BUCKET_NAME \
  --allow-unauthenticated

# Descargar imagen de prueba y subirla al bucket
curl -L "[https://storage.googleapis.com/cloud-training/gsp315/map.jpg](https://storage.googleapis.com/cloud-training/gsp315/map.jpg)" -o map.jpg
gcloud storage cp map.jpg gs://$BUCKET_NAME/

# Esperar ~15 segundos y verificar que se creó map_64x64_thumbnail.jpg
sleep 15
gcloud storage ls gs://$BUCKET_NAME
```

### Task 4: Revocar Acceso al Ingeniero Anterior en IAM
```bash
# Eliminar el rol roles/viewer asignado a Username 2 en el proyecto
gcloud projects remove-iam-policy-binding $PROJECT_ID \
  --member="user:${PREV_ENGINEER}" \
  --role="roles/viewer"

# Verificar que Username 2 ya no aparezca en la política IAM del proyecto
gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" \
  --format="table(bindings.role, bindings.members)" \
  --filter="bindings.members:user:"
```

---

## 3. Equivalencia Rápida: Consola Web vs. CLI

| Operación | Consola Web (UI) | Comando CLI (`gcloud`) |
| :--- | :--- | :--- |
| **Crear bucket regional** | *Cloud Storage > Buckets > + Create* (Location: Region) | `gcloud storage buckets create gs://$BUCKET_NAME --location=$REGION` |
| **Crear tópico Pub/Sub** | *Pub/Sub > Topics > + Create topic* | `gcloud pubsub topics create $TOPIC_NAME` |
| **Crear Cloud Run Function** | *Cloud Run > Write a function* (o *Cloud Run functions > Create*) | `gcloud functions deploy $FUNCTION_NAME --gen2 --runtime=nodejs22 ...` |
| **Subir archivo de prueba** | *Cloud Storage > Bucket > Objects > Upload files* | `gcloud storage cp map.jpg gs://$BUCKET_NAME/` |
| **Revocar acceso IAM** | *IAM & Admin > IAM > Editar usuario > Eliminar rol Viewer > Save* | `gcloud projects remove-iam-policy-binding $PROJECT_ID --member="user:$USER" --role="roles/viewer"` |

---

## 4. Solución de Errores y Comportamientos Comunes (Troubleshooting)

1. **`The user-provided container failed to start and listen on the port defined provided by the PORT=8080` con `Function ' ... ' is not defined in the provided module`**
   - **Causa:** El valor de `--entry-point` (o el campo *Function entry point* en la consola) no coincide exactamente con el primer argumento de `functions.cloudEvent('...', ...)` en `index.js`, o contiene **espacios en blanco accidentales** al copiar y pegar (ej. `' memories-thumbnail-creator '`).
   - **Solución:** Asegúrate de que `functions.cloudEvent('<NOMBRE>', ...)` en `index.js` y `--entry-point=<NOMBRE>` sean idénticos carácter por carácter y sin espacios.

2. **`Permission denied` al crear el trigger de Cloud Storage / Eventarc**
   - **Causa:** El agente de servicio de Cloud Storage (`service-<PROJECT_NUMBER>@gs-project-accounts.iam.gserviceaccount.com`) aún no tiene el rol `roles/pubsub.publisher`, o los permisos IAM recién asignados aún no han terminado de propagarse (tarda entre 1 y 2 minutos).
   - **Solución:** Ejecuta los comandos `gcloud projects add-iam-policy-binding` del Paso 3.1, espera 60 segundos y vuelve a ejecutar `gcloud functions deploy`.

3. **La función desplegó en verde, pero al subir `map.jpg` no aparece `map_64x64_thumbnail.jpg`**
   - **Causa:** Dos posibles motivos: (a) dejaste vacía la variable `const topicName = "";` dentro de `index.js`, provocando que `pubsub.topic("")` falle en el bloque `try/catch`; o (b) el trigger de Eventarc no quedó vinculado tras un reintento de despliegue.
   - **Solución:** Verifica en los logs de la función (`gcloud functions logs read $FUNCTION_NAME --gen2 --region=$REGION`) si hay errores de Pub/Sub, y confirma que `topicName` tiene el nombre exacto del tópico creado en la Task 2.