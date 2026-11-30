https://www.skills.google/course_templates/637/labs/592548

# Guía Completa y Unificada: Cloud Pub/Sub en Google Cloud (Consola + CLI)

Esta guía consolida los fundamentos de arquitectura de **Google Cloud Pub/Sub**, el flujo operativo completo en la **Línea de Comandos (GSP095)**, su equivalencia en la **Consola Web**, y la resolución de comportamientos y errores frecuentes durante la práctica para la certificación **Associate Cloud Engineer (ACE)**.

---

## 1. Fundamentos Conceptuales de Cloud Pub/Sub

- **Mensajería Asíncrona y Desacoplada:** Pub/Sub permite comunicar servicios independientes (*Publishers* y *Subscribers*) mediante eventos de baja latencia sin que se conozcan entre sí ni requieran disponibilidad simultánea.
- **Componentes Principales:**
  - **Topic (Tópico):** Canal con nombre donde los productores (*Publishers*) envían mensajes (`projects/<PROJECT_ID>/topics/<TOPIC>`).
  - **Message (Mensaje):** Unidad de datos (payload en Base64) acompañada opcionalmente de atributos clave-valor (`attributes`) y clave de ordenamiento (`ordering_key`).
  - **Subscription (Suscripción):** Recurso vinculado a un único tópico que representa el flujo de mensajes hacia los consumidores (`projects/<PROJECT_ID>/subscriptions/<SUB>`).
- **Patrones de Distribución:**
  - **Fan-out (1 tópico -> N suscripciones):** Cada suscripción recibe su propia copia independiente de todos los mensajes publicados en el tópico.
  - **Balanceo de carga (1 suscripción -> N consumidores):** Múltiples instancias leyendo de la misma suscripción se reparten los mensajes entre sí (cada mensaje se entrega a un solo consumidor del grupo).
- **Mecanismos de Entrega (Push vs. Pull):**
  - **Pull:** El consumidor solicita activamente los mensajes mediante la API o `gcloud`. Ideal para procesamiento por lotes o entornos sin endpoint HTTPS público.
  - **Push:** Pub/Sub envía cada mensaje mediante una petición HTTP `POST` hacia un endpoint HTTPS (Cloud Run, App Engine, webhook).
- **Garantías de Entrega y Orden:**
  - **At-least-once delivery (Al menos una vez):** Pub/Sub retiene cada mensaje hasta recibir su confirmación (*ack*) dentro del *Acknowledgement Deadline* (por defecto 10 segundos, configurable hasta 600 s). Si expira el tiempo sin *ack*, el mensaje vuelve a entregarse.
  - **Orden no garantizado por defecto:** Los mensajes se entregan conforme están disponibles para minimizar latencia. Para garantizar orden FIFO por entidad, se deben habilitar **Ordering Keys**.

---

## 2. Flujo Completo en Cloud Shell / CLI (Lab GSP095)

### Configuración Inicial
```bash
# Verificar cuenta activa y proyecto asignado
gcloud auth list
gcloud config list project
```

### Task 1: Crear, Listar y Eliminar Tópicos
```bash
# Crear el tópico principal y dos tópicos de prueba
gcloud pubsub topics create myTopic
gcloud pubsub topics create Test1
gcloud pubsub topics create Test2

# Listar todos los tópicos del proyecto
gcloud pubsub topics list

# Eliminar los tópicos de prueba
gcloud pubsub topics delete Test1
gcloud pubsub topics delete Test2

# Verificar que solo permanezca myTopic
gcloud pubsub topics list
```

### Task 2: Crear, Listar y Eliminar Suscripciones
```bash
# Crear la suscripción principal y dos de prueba asociadas a myTopic
gcloud pubsub subscriptions create --topic myTopic mySubscription
gcloud pubsub subscriptions create --topic myTopic Test1
gcloud pubsub subscriptions create --topic myTopic Test2

# Listar las suscripciones vinculadas específicamente a myTopic
gcloud pubsub topics list-subscriptions myTopic

# Eliminar las suscripciones de prueba
gcloud pubsub subscriptions delete Test1
gcloud pubsub subscriptions delete Test2

# Confirmar que solo quede mySubscription vinculada a myTopic
gcloud pubsub topics list-subscriptions myTopic
```

### Task 3: Publicar y Consumir Mensajes Individuales (`--auto-ack`)
```bash
# Publicar cuatro mensajes en myTopic
gcloud pubsub topics publish myTopic --message "Hello"
gcloud pubsub topics publish myTopic --message "Publisher's name is Estiben"
gcloud pubsub topics publish myTopic --message "Publisher likes to eat Empanaditas"
gcloud pubsub topics publish myTopic --message "Publisher thinks Pub/Sub is awesome"

# Extraer y confirmar (ack) un mensaje a la vez (ejecutar 4 veces para vaciar)
gcloud pubsub subscriptions pull mySubscription --auto-ack

# Ejecutar una quinta vez para verificar que la cola quedó vacía (Listed 0 items.)
gcloud pubsub subscriptions pull mySubscription --auto-ack
```

### Task 4: Consumir Múltiples Mensajes con `--limit`
```bash
# Publicar un nuevo lote de tres mensajes
gcloud pubsub topics publish myTopic --message "Publisher is starting to get the hang of Pub/Sub"
gcloud pubsub topics publish myTopic --message "Publisher wonders if all messages will be pulled"
gcloud pubsub topics publish myTopic --message "Publisher will have to test to find out"

# Extraer hasta 3 mensajes en una sola llamada (sin --auto-ack)
gcloud pubsub subscriptions pull mySubscription --limit=3

# Recomendado en práctica real: combinar --limit y --auto-ack para confirmar la lectura
gcloud pubsub subscriptions pull mySubscription --limit=3 --auto-ack
```

---

## 3. Equivalencia Rápida: Consola Web vs. CLI

| Operación | Consola Web (UI) | Comando CLI (`gcloud pubsub`) |
| :--- | :--- | :--- |
| **Crear tópico** | *Pub/Sub > Topics > + Create topic* | `gcloud pubsub topics create <TOPICO>` |
| **Eliminar tópico** | *Topics > Seleccionar > Delete* | `gcloud pubsub topics delete <TOPICO>` |
| **Crear suscripción** | *Subscriptions > + Create subscription* | `gcloud pubsub subscriptions create --topic <TOPICO> <SUB>` |
| **Publicar mensaje** | *Topic details > Messages > Publish message* | `gcloud pubsub topics publish <TOPICO> --message "<TEXTO>"` |
| **Leer mensajes (Pull)** | *Subscription details > Messages > Pull* | `gcloud pubsub subscriptions pull <SUB> --limit=<N> --auto-ack` |
| **Ver suscripciones de tópico** | *Topic details > Subscriptions tab* | `gcloud pubsub topics list-subscriptions <TOPICO>` |

---

## 4. Solución de Errores y Comportamientos Comunes (Troubleshooting)

1. **`gcloud pubsub subscriptions pull` devuelve siempre el mismo mensaje repetido**
   - **Causa:** Ejecutaste `pull` usando `--limit=N` **sin** la bandera `--auto-ack`. Al no confirmar el mensaje, vence el *Acknowledgement Deadline* (10 s) y Pub/Sub lo reencola aplicando su política de entrega *at-least-once*.
   - **Solución:** Añade `--auto-ack` al comando `pull` (o confirma manualmente usando el `ACK_ID` con `gcloud pubsub subscriptions ack <SUB> --ack-ids=<ACK_ID>`).

2. **`--limit=3` o `--limit=5` devuelve menos mensajes de los publicados**
   - **Causa:** En Pub/Sub, `--limit` establece un **tope máximo**, no una espera bloqueante. El servidor responde inmediatamente con los mensajes que tenga disponibles en ese nodo en ese instante, y además **no garantiza orden FIFO**.
   - **Solución:** Ejecuta nuevamente el comando `gcloud pubsub subscriptions pull <SUB> --limit=10 --auto-ack` hasta que el resultado muestre `Listed 0 items.`.

3. **Un mensaje leído en `mySubscription` desaparece y no se puede volver a consultar**
   - **Causa:** Al usar `--auto-ack`, el mensaje queda marcado como procesado y se elimina de esa suscripción (a menos que hayas habilitado *Retain acknowledged messages* en la suscripción para poder hacer *Seek/Replay*).
   - **Solución:** Si necesitas que múltiples consumidores lean los mismos eventos sin borrarse entre sí, crea una **suscripción independiente** para cada consumidor sobre el mismo tópico.

4. **`ERROR: (gcloud.pubsub.subscriptions.pull) NOT_FOUND: Resource not found`**
   - **Causa:** Los nombres de tópicos y suscripciones en GCP distinguen estrictamente entre mayúsculas y minúsculas (*case-sensitive*), por ejemplo `mySUbscription` en lugar de `mySubscription`.
   - **Solución:** Verifica el nombre exacto con `gcloud pubsub subscriptions list`.