https://www.skills.google/course_templates/637/labs/592546

# Guía Completa y Unificada: Cloud Run Functions con Pub/Sub vía CLI (GSP080 - 100% CLI + Consola)

Esta guía consolida los conceptos fundamentales de **Google Cloud Run functions (2ª generación)** activadas por eventos de **Cloud Pub/Sub**, el flujo completo del laboratorio **GSP080** (*Cloud Run Functions: Qwik Start - Command Line*) tanto por **Línea de Comandos (`gcloud`)** como por **Consola Web**, y la solución de errores comunes para la certificación **Associate Cloud Engineer (ACE)**.

---

## 1. Fundamentos Conceptuales de Cloud Run Functions + Pub/Sub

- **Arquitectura Orientada a Eventos (*Event-Driven*):** A diferencia de los disparadores HTTP síncronos (como en GSP081), las funciones activadas por **Pub/Sub** operan de forma **asíncrona y desacoplada**. El publicador envía un mensaje a un tópico (*Topic*) y continúa su ejecución sin esperar respuesta; **Eventarc** entrega automáticamente ese mensaje en formato **CloudEvent** a la función suscrita.
- **Formato del Payload de Pub/Sub en CloudEvents:** Cuando Pub/Sub invoca una función de 2ª generación (`functions.cloudEvent`), el contenido del mensaje llega codificado en **Base64** dentro de `cloudEvent.data.message.data`. Para leer el texto original en Node.js, es obligatorio decodificarlo mediante `Buffer.from(base64name, 'base64').toString()`.
- **Identidad del Recurso vs. Punto de Entrada (`--entry-point`):**
  - **Nombre del recurso (`nodejs-pubsub-function`):** Identificador del servicio en Cloud Run / Cloud Functions, de la imagen en Artifact Registry y de los logs en Cloud Logging.
  - **Entry Point (`helloPubSub`):** Nombre exacto de la función registrada en `index.js` con el *Functions Framework* que se ejecuta al recibir el evento.
- **Principio de Mínimo Privilegio en Ejecución (`--service-account`):** En lugar de usar la cuenta de servicio por defecto de Compute Engine (que posee el rol amplio `Editor`), en producción y laboratorios se asigna una **Service Account dedicada** (`cloudfunctionsa@...`) con únicamente los permisos estrictamente necesarios para la función.

---

## 2. Parámetros Clave del Despliegue por CLI (2ª Generación)

| Parámetro / Bandera | Valor en el Lab (GSP080) | Propósito Principal |
| :--- | :--- | :--- |
| **Nombre del servicio** | `nodejs-pubsub-function` | Identificador único del recurso desplegado en la región. |
| **`--gen2`** | *(Flag)* | Despliega sobre la arquitectura de **2ª generación** (Cloud Run + Eventarc), habilitando concurrencia y mayor capacidad. |
| **`--runtime`** | `nodejs22` *(o según panel)* | Entorno de ejecución base construido mediante Google Cloud Buildpacks. |
| **`--region`** | `<REGION>` | Región de despliegue (debe coincidir con `gcloud config set run/region`). |
| **`--source`** | `.` | Ruta local donde residen `index.js` y `package.json`. |
| **`--entry-point`** | `helloPubSub` | Nombre de la función exportada dentro de `index.js` que procesará el CloudEvent. |
| **`--trigger-topic`** | `cf-demo` | Tópico de **Pub/Sub** que dispara la función cada vez que recibe un mensaje (se crea automáticamente si no existe). |
| **`--stage-bucket`** | `${PROJECT_ID}-bucket` | Bucket de Cloud Storage donde `gcloud` empaqueta el código fuente antes de compilarlo con Cloud Build. |
| **`--service-account`** | `cloudfunctionsa@${PROJECT_ID}.iam.gserviceaccount.com` | Identidad IAM con la que se ejecuta el contenedor en tiempo de ejecución (*Runtime Service Account*). |
| **`--allow-unauthenticated`** | *(Flag)* | Asigna `roles/run.invoker` a `allUsers` para permitir la invocación del endpoint HTTP interno desde Eventarc/Pub/Sub. |

---

## 3. Flujo Completo del Laboratorio por CLI (`gcloud`)

### Configuración Inicial (Variables de Entorno y Región)
```bash
# Verificar autenticación y proyecto activo
gcloud auth list

# Exportar variables del laboratorio (reemplazar REGION y RUNTIME según el panel del lab)
export PROJECT_ID=$(gcloud config get-value project)
export REGION="us-east1"             # Ajustar según instrucciones del lab
export RUNTIME="nodejs22"            # Ajustar si el lab indica otra versión (ej. nodejs20)
export FUNCTION_NAME="nodejs-pubsub-function"
export TOPIC_NAME="cf-demo"

# Establecer la región por defecto para Cloud Run / Cloud Run functions
gcloud config set run/region $REGION
```

### Task 1: Crear el Directorio, Código Fuente (`index.js`, `package.json`) e Instalar Dependencias
```bash
# 1. Crear directorio de trabajo y entrar inmediatamente en él
mkdir gcf_hello_world && cd $_

# 2. Crear index.js con el manejador de CloudEvent para Pub/Sub
cat << 'EOF' > index.js
const functions = require('@google-cloud/functions-framework');

// Register a CloudEvent callback with the Functions Framework that will
// be executed when the Pub/Sub trigger topic receives a message.
functions.cloudEvent('helloPubSub', cloudEvent => {
  // The Pub/Sub message is passed as the CloudEvent's data payload.
  const base64name = cloudEvent.data.message.data;

  const name = base64name
    ? Buffer.from(base64name, 'base64').toString()
    : 'World';

  console.log(`Hello, ${name}!`);
});
EOF

# 3. Crear package.json declarando @google-cloud/functions-framework
cat << 'EOF' > package.json
{
  "name": "gcf_hello_world",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "dependencies": {
    "@google-cloud/functions-framework": "^3.0.0"
  }
}
EOF

# 4. Instalar dependencias localmente en Cloud Shell
npm install
```

### Task 2: Desplegar la Función (`nodejs-pubsub-function`) y Verificar Estado
```bash
# Desplegar la Cloud Run function Gen 2 vinculada al tópico cf-demo
gcloud functions deploy $FUNCTION_NAME \
  --gen2 \
  --runtime=$RUNTIME \
  --region=$REGION \
  --source=. \
  --entry-point=helloPubSub \
  --trigger-topic=$TOPIC_NAME \
  --stage-bucket=${PROJECT_ID}-bucket \
  --service-account=cloudfunctionsa@${PROJECT_ID}.iam.gserviceaccount.com \
  --allow-unauthenticated

# Verificar que el estado del despliegue sea ACTIVE
gcloud functions describe $FUNCTION_NAME \
  --region=$REGION \
  --format="yaml(name, state, buildConfig.entryPoint, eventTrigger.pubsubTopic, serviceConfig.serviceAccountEmail)"
```

### Task 3: Probar la Función Publicando un Mensaje en Pub/Sub
```bash
# Publicar un mensaje en el tópico cf-demo para disparar la función
gcloud pubsub topics publish $TOPIC_NAME --message="Cloud Function Gen2"

# (Opcional) Publicar un segundo mensaje de prueba
gcloud pubsub topics publish $TOPIC_NAME --message="Associate Cloud Engineer"
```

### Task 4: Consultar los Registros de Ejecución (`Logs`)
```bash
# Leer los logs directamente desde el subcomando de Cloud Functions
gcloud functions logs read $FUNCTION_NAME \
  --region=$REGION \
  --limit=10

# Alternativa equivalente usando Cloud Logging directamente (más rápida y filtrable)
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"$FUNCTION_NAME\"" \
  --limit=10 \
  --format="table(timestamp, severity, textPayload)"
```

---

## 4. Equivalencia Rápida: CLI vs. Consola Web

| Operación | Comando CLI (`gcloud`) | Consola Web (UI) |
| :--- | :--- | :--- |
| **Configurar región** | `gcloud config set run/region $REGION` | *Selector de región al crear el servicio en Cloud Run* |
| **Desplegar con trigger Pub/Sub** | `gcloud functions deploy nodejs-pubsub-function --gen2 --trigger-topic=cf-demo ...` | *Cloud Run > Write a function > Add trigger > Cloud Pub/Sub* |
| **Inspeccionar estado (`ACTIVE`)** | `gcloud functions describe nodejs-pubsub-function --region=$REGION` | *Cloud Run > Services > `nodejs-pubsub-function` (Check verde)* |
| **Disparar evento (Publicar mensaje)** | `gcloud pubsub topics publish cf-demo --message="Cloud Function Gen2"` | *Pub/Sub > Topics > `cf-demo` > Messages > Publish message* |
| **Ver salida (`console.log`)** | `gcloud functions logs read nodejs-pubsub-function --region=$REGION` | *Cloud Run > `nodejs-pubsub-function` > Observability > Logs* |

---

## 5. Solución de Errores Comunes (Troubleshooting)

1. **`ERROR: (gcloud.functions.deploy) unrecognized arguments` o fallo en `--runtime`**
   - **Causa:** En la guía del laboratorio aparece el marcador genérico `node_gcp_runtime` en lugar de una versión real soportada por Google Cloud Buildpacks.
   - **Solución:** Sustituye `node_gcp_runtime` por una versión válida de Node.js soportada en Gen 2 (como `nodejs22` o `nodejs20`). Puedes listar los runtimes disponibles ejecutando `gcloud functions runtimes list --region=$REGION`.

2. **Los logs tardan en aparecer o `gcloud functions logs read` devuelve vacío inmediatamente después de publicar**
   - **Causa:** Existe una latencia de ingestión entre la ejecución asíncrona del contenedor en Cloud Run y la indexación en Cloud Logging (puede tomar desde 30 segundos hasta un par de minutos).
   - **Solución:** Espera ~1 minuto y vuelve a ejecutar `gcloud functions logs read $FUNCTION_NAME --region=$REGION`, o consulta directamente desde *Logging > Logs Explorer* filtrando por el recurso **Cloud Run Revision** (`nodejs-pubsub-function`).

3. **Prompt interactivo sobre `roles/iam.serviceAccountTokenCreator` durante el deploy**
   - **Causa:** Eventarc/Pub/Sub requiere que el agente de servicio de Pub/Sub tenga permisos para generar tokens de autenticación al invocar el endpoint de Cloud Run.
   - **Solución:** En este laboratorio los permisos ya vienen preconfigurados; si `gcloud` llegara a mostrar el aviso interactivo preguntando si deseas asignar el rol, responde `n` (como indica la nota del Task 2) o añade `--quiet` al comando.