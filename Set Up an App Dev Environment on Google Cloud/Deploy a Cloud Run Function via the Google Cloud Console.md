https://www.skills.google/course_templates/637/labs/592545

# Guía Completa y Unificada: Cloud Run Functions en Google Cloud (GSP081 - 100% CLI + Consola)

Esta guía consolida los conceptos fundamentales de **Google Cloud Run functions** (antes *Cloud Functions*), el flujo completo del laboratorio **GSP081** (*Cloud Run Functions: Qwik Start - Console*) tanto por **Consola Web** como por **Línea de Comandos (`gcloud`)**, y la solución de errores comunes para la certificación **Associate Cloud Engineer (ACE)**.

---

## 1. Fundamentos Conceptuales de Cloud Run Functions

- **FaaS (Function-as-a-Service) sobre Cloud Run:** Desde su convergencia con **Cloud Run (2ª generación)**, las *Cloud Run functions* se despliegan directamente como servicios subyacentes de Cloud Run construidos mediante **Google Cloud Buildpacks** (convirtiendo tu código fuente en una imagen de contenedor OCI sin necesidad de escribir un `Dockerfile`).
- **Modelo Basado en Eventos (*Event-Driven*):** El código permanece inactivo (escalado a **0 instancias**, costo **$0**) y se ejecuta únicamente cuando ocurre un disparador (*trigger*):
  - **HTTP/HTTPS Triggers:** Peticiones web síncronas (`GET`, `POST`, etc.) expuestas mediante una URL TLS automática (`[https://...run.app](https://...run.app)`).
  - **Eventarc / Cloud Events:** Eventos asíncronos emitidos por servicios de Google Cloud (subida de archivos a **Cloud Storage**, mensajes en **Pub/Sub**, cambios en **Firestore** o registros de auditoría en **Cloud Logging**).
- **Control de Acceso e Invocación:**
  - **Allow public access (`--allow-unauthenticated`):** Asigna el rol `roles/run.invoker` a `allUsers`, permitiendo que cualquier cliente en Internet invoque la función vía HTTPS sin token IAM.
  - **Require authentication (`--no-allow-unauthenticated`):** Exige un token OIDC válido con permiso `run.invokers.invoke` en las cabeceras de la petición.
- **Entorno de Ejecución de Segunda Generación (*Second Generation*):** Ofrece instancias de hasta 32 GB de RAM y 8 vCPU, tiempos de espera (*timeouts*) de hasta 60 minutos para HTTP, concurrencia de hasta 1,000 peticiones simultáneas por instancia y división de tráfico entre revisiones (*Traffic Splitting*).

---

## 2. Arquitectura y Parámetros de Despliegue (2ª Generación)

| Parámetro | Valor en el Lab (GSP081) | Equivalente CLI (`gcloud`) | Propósito Principal |
| :--- | :--- | :--- | :--- |
| **Service / Function Name** | `gcfunction` | `gcfunction` (argumento posicional) | Nombre único del servicio en Cloud Run dentro de la región. |
| **Region** | `<REGION>` | `--region=$REGION` | Ubicación geográfica donde se despliega y ejecuta el contenedor. |
| **Authentication** | Allow public access | `--allow-unauthenticated` | Permite invocaciones HTTP públicas (`allUsers` $\rightarrow$ `roles/run.invoker`). |
| **Execution Environment** | Second generation | `--execution-environment=gen2` | Proporciona compatibilidad total con Linux, mejor red y mayor rendimiento. |
| **Max Instances** | `5` | `--max-instances=5` | Límite superior de autoescalado horizontal para controlar costos y cuotas. |
| **Runtime / Entry Point** | Node.js / `helloHttp` | `--runtime=nodejs20 --entry-point=helloHttp` | Entorno de ejecución y función exportada que atiende las peticiones HTTP. |

---

## 3. Flujo Completo del Laboratorio por CLI (`gcloud`)

### Configuración Inicial (Habilitar APIs y Variables de Entorno)
```bash
# Verificar autenticación y proyecto activo
gcloud auth list

# Exportar variables del laboratorio (reemplazar REGION por la asignada en el panel)
export PROJECT_ID=$(gcloud config get-value project)
export REGION="us-central1"          # Ajustar según instrucciones del lab
export SERVICE_NAME="gcfunction"

# Habilitar las APIs requeridas para construir y desplegar Cloud Run functions (Gen 2)
gcloud services enable \
  cloudfunctions.googleapis.com \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com
```

### Task 1 y 2: Crear el Código Fuente (`index.js`, `package.json`) y Desplegar la Función
*(Nota: En la Consola Web, el editor inline genera automáticamente el boilerplate de Node.js con `functions-framework`. Desde CLI creamos esos dos archivos localmente antes de ejecutar el despliegue).*

```bash
# 1. Crear directorio de trabajo para la función
mkdir -p ~/gcfunction && cd ~/gcfunction

# 2. Crear package.json con el Functions Framework de Google Cloud
cat << 'EOF' > package.json
{
  "name": "gcfunction",
  "version": "1.0.0",
  "main": "index.js",
  "dependencies": {
    "@google-cloud/functions-framework": "^3.4.0"
  }
}
EOF

# 3. Crear index.js con la función HTTP helloHttp (idéntica al editor inline del lab)
cat << 'EOF' > index.js
const functions = require('@google-cloud/functions-framework');

functions.http('helloHttp', (req, res) => {
  res.send(`Hello ${req.query.name || req.body.name || 'World'}!`);
});
EOF

# 4. Desplegar en Cloud Run (2da generación, acceso público y máximo 5 instancias)
gcloud run deploy $SERVICE_NAME \
  --source=. \
  --region=$REGION \
  --function=helloHttp \
  --base-image=nodejs20 \
  --execution-environment=gen2 \
  --max-instances=5 \
  --allow-unauthenticated
```
*(Nota sobre examen ACE: También es válido desplegar con el comando clásico de Cloud Functions Gen 2: `gcloud functions deploy gcfunction --gen2 --runtime=nodejs20 --region=$REGION --source=. --entry-point=helloHttp --trigger-http --allow-unauthenticated --max-instances=5`).*

### Task 3: Probar la Función Desplegada mediante HTTPS (`curl`)
```bash
# Obtener la URL HTTPS asignada automáticamente al servicio Cloud Run
export FUNCTION_URL=$(gcloud run services describe $SERVICE_NAME \
  --region=$REGION \
  --format='value(status.url)')
echo "Function URL: $FUNCTION_URL"

# Enviar una petición POST con el payload JSON solicitado en el Task 3
curl -X POST "$FUNCTION_URL" \
  -H "Content-Type: application/json" \
  -d '{"message":"Hello World!"}'

# Prueba adicional pasando el parámetro "name" en el cuerpo JSON
curl -X POST "$FUNCTION_URL" \
  -H "Content-Type: application/json" \
  -d '{"name":"Associate Cloud Engineer"}'
```

### Task 4: Inspeccionar los Logs de Ejecución en Cloud Logging
```bash
# Consultar los registros de ejecución recientes del servicio Cloud Run
gcloud logging read "resource.type=\"cloud_run_revision\" AND resource.labels.service_name=\"$SERVICE_NAME\"" \
  --limit=10 \
  --format="table(timestamp, severity, httpRequest.requestMethod, httpRequest.status, textPayload)"

# Limpiar el directorio temporal en Cloud Shell (opcional)
cd ~ && rm -rf ~/gcfunction
```

---

## 4. Equivalencia Rápida: Consola Web vs. CLI

| Operación | Consola Web (UI) | Comando CLI (`gcloud`) |
| :--- | :--- | :--- |
| **Habilitar APIs** | *Pop-up "Enable required APIs" > ENABLE* | `gcloud services enable run.googleapis.com cloudfunctions.googleapis.com cloudbuild.googleapis.com` |
| **Crear y desplegar función** | *Cloud Run > Services > WRITE A FUNCTION > SAVE and REDEPLOY* | `gcloud run deploy gcfunction --source=. --function=helloHttp --base-image=nodejs20 --region=$REGION --allow-unauthenticated` |
| **Limitar escalado máximo** | *Containers, Volumes, Networking, Security > Maximum instances: 5* | `--max-instances=5` |
| **Entorno 2ª generación** | *Execution environment > Second generation* | `--execution-environment=gen2` |
| **Probar función (Trigger)** | *Pestaña TEST > Triggering event `{"message":"Hello World!"}`* | `curl -X POST "$FUNCTION_URL" -H "Content-Type: application/json" -d '{"message":"Hello World!"}'` |
| **Ver logs de ejecución** | *Service Details > Observability > Logs* | `gcloud logging read 'resource.type="cloud_run_revision"' --limit=10` |

---

## 5. Solución de Errores Comunes (Troubleshooting)

1. **`403 Forbidden: Your client does not have permission to get URL` al probar con `curl`**
   - **Causa:** El servicio se creó sin habilitar el acceso público (*Allow public access* / `--allow-unauthenticated`), por lo que Cloud Run exige autenticación IAM.
   - **Solución:** Añade el permiso de invocación pública al servicio mediante:
     ```bash
     gcloud run services add-iam-policy-binding $SERVICE_NAME \
       --region=$REGION \
       --member="allUsers" \
       --role="roles/run.invoker"
     ```

2. **Fallo en el despliegue (`Cloud Build` / `Permission denied` en la cuenta de servicio por defecto)**
   - **Causa:** Al ejecutar el primer despliegue inmediatamente después de habilitar `cloudbuild.googleapis.com`, los permisos IAM automáticos de la cuenta de servicio de Compute Engine/Cloud Build pueden tardar unos segundos en propagarse.
   - **Solución:** Espera 30–60 segundos y vuelve a ejecutar el comando `gcloud run deploy` (o haz clic nuevamente en **SAVE and REDEPLOY** en la consola).

3. **El botón `Check my progress` no valida el Task 2 o Task 3**
   - **Causa:** El nombre del servicio (`gcfunction`), la región asignada en el panel del laboratorio o el límite de `--max-instances=5` no coinciden exactamente con lo esperado por el validador, o no se ha ejecutado al menos una invocación HTTP exitosa antes de verificar el Task 3.
   - **Solución:** Verifica la configuración activa con `gcloud run services describe gcfunction --region=$REGION` y realiza una petición `curl` hacia `$FUNCTION_URL` antes de pulsar *Check my progress*.