https://www.skills.google/course_templates/637/labs/592549
# Guía Completa y Unificada: Cloud Pub/Sub con Librería Cliente de Python (Consola + CLI)

Esta guía consolida los fundamentos de arquitectura de **Google Cloud Pub/Sub**, el aislamiento de dependencias mediante entornos virtuales en Python, el flujo operativo completo utilizando la librería cliente oficial `google-cloud-pubsub` junto con `gcloud` (**GSP094**), su equivalencia en la **Consola Web**, y la resolución de errores frecuentes para la certificación **Associate Cloud Engineer (ACE)**.

---

## 1. Fundamentos Conceptuales de Cloud Pub/Sub y SDK de Python

- **Arquitectura Desacoplada y Retención:** Pub/Sub permite el intercambio asíncrono de eventos entre productores (*Publishers*) y consumidores (*Subscribers*). Los mensajes no entregados o sin confirmar se retienen de forma duradera hasta por **7 días** por defecto (configurable entre 10 minutos y 31 días).
- **Clientes Oficiales (`PublisherClient` y `SubscriberClient`):** A diferencia de la herramienta `gcloud` (ideal para administración rápida y scripts operativos), el SDK de Python (`google-cloud-pubsub`) utiliza conexiones persistentes gRPC de alto rendimiento:
  - **Publicación asíncrona por lotes (*Batching*):** `PublisherClient` agrupa mensajes en memoria y devuelve objetos `Future` para maximizar el rendimiento.
  - **Streaming Pull:** `SubscriberClient.subscribe()` abre un flujo bidireccional continuo (escucha activa en segundo plano mediante hilos) que recibe mensajes en tiempo real y envía los *acks* automáticamente tras ejecutar el *callback*.
- **Aislamiento con Entornos Virtuales (`venv`):** En imágenes modernas de Linux (Cloud Shell y Compute Engine), el sistema operativo protege su instalación global de Python (PEP 668) para evitar que instalaciones con `pip` rompan herramientas internas como `gcloud`. Crear un `venv` aísla las librerías cliente en una carpeta local autocontenida.
- **Autenticación Automática (ADC):** Al ejecutar scripts de Python dentro de Cloud Shell o en una VM con Service Account asociada, la librería `google-cloud-pubsub` detecta automáticamente las credenciales activas mediante *Application Default Credentials (ADC)* sin necesidad de descargar llaves JSON.

---

## 2. Flujo Completo en Cloud Shell / CLI + Python (Lab GSP094)

### Configuración Inicial y Entorno Virtual (Task 1 y Task 2)
```bash
# Verificar sesión activa y variable de entorno del proyecto
gcloud auth list
echo $GOOGLE_CLOUD_PROJECT

# Crear y activar el entorno virtual de Python
python3 -m venv venv
source venv/bin/activate

# Instalar la librería cliente oficial de Pub/Sub dentro del venv
pip install --upgrade google-cloud-pubsub

# Clonar el repositorio oficial de ejemplos y entrar al directorio de snippets
git clone [https://github.com/googleapis/python-pubsub.git](https://github.com/googleapis/python-pubsub.git)
cd python-pubsub/samples/snippets
```

### Task 4: Crear y Listar Tópicos con Python (`publisher.py`)
```bash
# Consultar opciones disponibles en el script publisher.py
python publisher.py -h

# Crear el tópico MyTopic usando el SDK de Python
python publisher.py $GOOGLE_CLOUD_PROJECT create MyTopic

# Listar todos los tópicos del proyecto para verificar
python publisher.py $GOOGLE_CLOUD_PROJECT list
```

### Task 5: Crear y Listar Suscripciones con Python (`subscriber.py`)
```bash
# Consultar opciones disponibles en el script subscriber.py
python subscriber.py -h

# Crear una suscripción Pull llamada MySub vinculada a MyTopic
python subscriber.py $GOOGLE_CLOUD_PROJECT create MyTopic MySub

# Listar todas las suscripciones existentes en el proyecto
python subscriber.py $GOOGLE_CLOUD_PROJECT list-in-project
```

### Task 6: Publicar Mensajes con `gcloud` CLI
```bash
# Publicar cuatro mensajes de prueba en MyTopic
gcloud pubsub topics publish MyTopic --message "Hello"
gcloud pubsub topics publish MyTopic --message "Publisher's name is Estiben"
gcloud pubsub topics publish MyTopic --message "Publisher likes to eat Empanaditas"
gcloud pubsub topics publish MyTopic --message "Publisher thinks Pub/Sub is awesome"
```

### Task 7: Consumir Mensajes en Tiempo Real con Python (`subscriber.py`)
```bash
# Iniciar el consumidor en modo Streaming Pull (recibe y confirma todos los mensajes pendientes)
python subscriber.py $GOOGLE_CLOUD_PROJECT receive MySub

# Presionar Ctrl + C en la terminal para detener la escucha activa cuando termine de imprimir los mensajes
```

---

## 3. Equivalencia Rápida: Consola Web vs. CLI / Python SDK

| Operación | Consola Web (UI) | Python SDK (`samples/snippets`) | Comando CLI (`gcloud`) |
| :--- | :--- | :--- | :--- |
| **Crear tópico** | *Pub/Sub > Topics > + Create topic* | `python publisher.py $PROJECT create <TOPICO>` | `gcloud pubsub topics create <TOPICO>` |
| **Listar tópicos** | *Pub/Sub > Topics* | `python publisher.py $PROJECT list` | `gcloud pubsub topics list` |
| **Crear suscripción** | *Subscriptions > + Create subscription* | `python subscriber.py $PROJECT create <TOPICO> <SUB>` | `gcloud pubsub subscriptions create --topic <TOPICO> <SUB>` |
| **Listar suscripciones** | *Pub/Sub > Subscriptions* | `python subscriber.py $PROJECT list-in-project` | `gcloud pubsub subscriptions list` |
| **Publicar mensaje** | *Topic details > Messages > Publish* | `python publisher.py $PROJECT publish <TOPICO>` | `gcloud pubsub topics publish <TOPICO> --message "<TEXTO>"` |
| **Consumir mensajes** | *Subscription details > Messages > Pull* | `python subscriber.py $PROJECT receive <SUB>` | `gcloud pubsub subscriptions pull <SUB> --limit=10 --auto-ack` |

---

## 4. Solución de Errores y Comportamientos Comunes (Troubleshooting)

1. **`error: externally-managed-environment` o `ModuleNotFoundError: No module named 'google.cloud'`**
   - **Causa:** Intentaste ejecutar `pip install` o correr `publisher.py` / `subscriber.py` fuera del entorno virtual (o abriste una nueva pestaña de Cloud Shell sin reactivarlo).
   - **Solución:** Regresa al directorio donde creaste `venv` y actívalo antes de ejecutar Python (el prompt debe mostrar `(venv)`):
     ```bash
     source ~/venv/bin/activate
     ```

2. **`subscriber.py ... receive MySub` entrega los mensajes desordenados respecto al orden en que se publicaron**
   - **Causa:** A diferencia de `gcloud pubsub subscriptions pull` (que suele traer 1 mensaje por llamada), el SDK de Python usa *Streaming Pull* y descarga todos los mensajes disponibles concurrentemente desde múltiples particiones de Pub/Sub, donde **no existe garantía FIFO por defecto**.
   - **Solución:** Es el comportamiento normal esperado. Si una aplicación requiere orden estricto por entidad, se debe habilitar `--enable-message-ordering` al crear la suscripción y enviar una `ordering_key` al publicar.

3. **El script `subscriber.py ... receive MySub` se queda bloqueado y no devuelve el prompt**
   - **Causa:** El método `receive` abre un listener continuo (*daemon* en segundo plano) diseñado para mantenerse escuchando nuevos eventos indefinidamente.
   - **Solución:** Una vez que veas todos tus mensajes impresos en pantalla, presiona **`Ctrl + C`** para interrumpir el proceso y recuperar la terminal.

4. **`google.api_core.exceptions.NotFound: 404 Resource not found` al ejecutar los scripts**
   - **Causa:** La variable `$GOOGLE_CLOUD_PROJECT` está vacía en la sesión o el nombre del tópico/suscripción (`MyTopic` / `MySub`) no coincide exactamente en mayúsculas y minúsculas.
   - **Solución:** Exporta explícitamente el proyecto activo y verifica los nombres exactos:
     ```bash
     export GOOGLE_CLOUD_PROJECT=$(gcloud config get-value project)
     ```