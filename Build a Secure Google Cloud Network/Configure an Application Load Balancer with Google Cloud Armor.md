https://www.skills.google/course_templates/654/labs/592554

# Guía Unificada de Laboratorio: HTTP Load Balancer with Cloud Armor (GSP215)

---

## 1. Resumen del Objetivo del Laboratorio

El propósito de **GSP215** es desplegar una arquitectura web global altamente disponible y protegida en el borde (*Google Edge*) combinando un **Global External Application Load Balancer** (Capa 7) con **Managed Instance Groups (MIGs)** multirregionales y políticas de seguridad perimetral en **Google Cloud Armor**.

En términos prácticos, el laboratorio cubre cuatro ejes fundamentales para el examen **Associate Cloud Engineer (ACE)**:
1. **Reglas de Firewall para Balanceo de Carga:** Permitir el tráfico HTTP externo (`tcp:80`) y los sondeos obligatorios de *Health Check* desde los rangos reservados de Google (`130.211.0.0/22` y `35.191.0.0/16`) únicamente hacia las instancias con el *Network Tag* `http-server`.
2. **Arquitectura Global y Failover/Overflow Multirregional:** Crear *Instance Templates* y *Managed Instance Groups* con autoescalado (1 a 2 instancias, umbral de CPU al 80 %) en dos regiones distintas, unificándolos bajo un mismo *Backend Service* (`http-backend`) con modos de balanceo diferenciados (`RATE` a 50 RPS vs. `UTILIZATION` al 80 % CPU).
3. **Terminación Anycast IPv4/IPv6 y Pruebas de Estrés (`siege`):** Verificar cómo Google enruta el tráfico al backend más cercano geográficamente bajo carga normal, y cómo desborda (*overflow*) el exceso de peticiones hacia la segunda región cuando la carga supera la capacidad del backend primario.
4. **Mitigación DDoS/Flood en el Borde con Cloud Armor:** Bloquear (`403 Forbidden`) la IP pública de la máquina atacante (`siege-vm`) mediante una política de seguridad (`denylist-siege`) adjunta al *Backend Service*, deteniendo el ataque en el borde de Google antes de que consuma recursos de la VPC o de las VMs.

---

## 2. Diagramas de Arquitectura, Flujos de Tráfico e Interacciones

### 2.1 Arquitectura Global, Modos de Balanceo y Desbordamiento (*Overflow*)

```mermaid
flowchart TB
    subgraph Clients["🌍 Clientes Externos (Internet)"]
        User["👤 Usuario Legítimo<br/>(Navegador / Cloud Shell)"]
        Siege["⚡ siege-vm (en Region 3)<br/>150 conexiones concurrentes (-c 150)"]
    end

    subgraph Google_Edge["🛡️ Google Edge (Anycast Global PoP)"]
        FE_v4["Frontend IPv4<br/>http-lb-forwarding-rule (:80)"]
        FE_v6["Frontend IPv6<br/>http-lb-ipv6-forwarding-rule (:80)<br/>(Termina IPv6 -> Proxy IPv4)"]
        Armor["🧱 Cloud Armor Policy: denylist-siege<br/>Adjunta a: http-backend<br/>• Priority 1000: SIEGE_IP/32 -> DENY (403)<br/>• Priority 2147483647 (Default): * -> ALLOW"]
        URLMap["🔀 URL Map: http-lb<br/>Default Service -> http-backend"]
        Proxy["⚙️ Target HTTP Proxy: http-lb-target-proxy"]
    end

    subgraph VPC_Default["🔵 VPC: default (Global) & Firewall"]
        FW_HTTP["Firewall: default-allow-http<br/>0.0.0.0/0 -> tcp:80 | Tag: http-server"]
        FW_HC["Firewall: default-allow-health-check<br/>130.211.0.0/22, 35.191.0.0/16 -> tcp | Tag: http-server"]
        HC["🩺 Health Check: http-health-check<br/>TCP :80 (Cada 5s | 2 OK / 2 Fail)"]

        subgraph Reg1["📍 Region 1 (Más cercana a Region 3)"]
            MIG1["📦 Region 1-mig (Autoscaling 1-2 VMs @ 80% CPU)<br/>Template: Region 1-template (e2-micro, tag: http-server)<br/>Balancing Mode: RATE (Max 50 RPS / instancia)"]
        end

        subgraph Reg2["📍 Region 2 (Región de Respaldo / Overflow)"]
            MIG2["📦 Region 2-mig (Autoscaling 1-2 VMs @ 80% CPU)<br/>Template: Region 2-template (e2-micro, tag: http-server)<br/>Balancing Mode: UTILIZATION (Max 80% CPU)"]
        end
    end

    User --> FE_v4 & FE_v6
    Siege --> FE_v4
    FE_v4 & FE_v6 --> Proxy --> URLMap --> Armor

    Armor -- "✅ Default ALLOW (Usuario)" --> MIG1
    Armor -- "1️⃣ Tráfico inicial (Menor latencia)" --> MIG1
    Armor -. "2️⃣ Overflow cuando Region 1 > 50 RPS" .-> MIG2
    Armor -- "❌ Tras Task 5: 403 Forbidden en Edge<br/>(No llega a VPC ni VMs)" --> Siege

    HC -. "Sondeos permitidos por FW_HC" .-> MIG1 & MIG2
    FW_HTTP -. "Tráfico web permitido por tag" .-> MIG1 & MIG2
```

### 2.2 Secuencia de Comportamiento por Fase del Laboratorio

```mermaid
sequenceDiagram
    autonumber
    participant S as ⚡ siege-vm (Region 3)
    participant Edge as 🛡️ Google Edge + Cloud Armor
    participant LB as ⚖️ http-backend (Global LB)
    participant R1 as 🖥️ Region 1-mig (Max 50 RPS)
    participant R2 as 🖥️ Region 2-mig (Max 80% CPU)

    Note over S,R2: Fase 1 (Task 4): Sin política Cloud Armor - Carga normal vs. Estrés
    S->>Edge: Peticiones bajas (< 50 RPS)
    Edge->>LB: Pasa al Backend Service
    LB->>R1: Enruta 100% a Region 1 (menor latencia desde Region 3)
    R1-->>S: HTTP 200 OK (Hostname: Region 1-mig-xxxx)

    S->>Edge: siege -c 150 -t120s (~200+ RPS)
    Edge->>LB: Pasa al Backend Service
    LB->>R1: Satura capacidad (50 RPS)
    LB->>R2: Desborda (Overflow) excedente de tráfico a Region 2
    R1-->>S: HTTP 200 OK
    R2-->>S: HTTP 200 OK (Hostname: Region 2-mig-yyyy)

    Note over S,R2: Fase 2 (Task 5): Política Cloud Armor 'denylist-siege' activa
    S->>Edge: curl / siege -c 150 desde [SIEGE_IP]
    Edge->>Edge: Evalúa regla Priority 1000 (Match SIEGE_IP/32)
    Edge-->>S: HTTP 403 Forbidden (Bloqueado en el borde)
    Note right of Edge: Tráfico descartado antes de cruzar la VPC.<br/>CPU de Region 1 y Region 2 permanece en reposo.
```
## 2.3 Arquitectura General y Flujo de Red

```text
+-----------------------------------------------------------------------------------+
|                          INTERNET / CLIENTES EXTERNOS                             |
|                                                                                   |
|   [ Usuario Legítimo ]                        [ siege-vm (us-east4-a) ]           |
|     (IP Pública)                                [SIEGE_IP] — 150 conn             |
+----------|------------------------------------------------|-----------------------+
           | HTTP :80                                       | HTTP :80 (Ráfaga)
           v                                                v
+-----------------------------------------------------------------------------------+
|                      GOOGLE EDGE (PoP / Anycast Global)                           |
|                                                                                   |
|  +----------------------------------+    +-------------------------------------+  |
|  | Forwarding Rule IPv4             |    | Forwarding Rule IPv6                |  |
|  | http-lb-forwarding-rule          |    | http-lb-forwarding-rule-2           |  |
|  | [LB_IP_v4]:80                    |    | [LB_IP_v6]:80                       |  |
|  +----------------|-----------------+    +------------------|------------------+  |
|                   +--------------------+--------------------+                     |
|                                        |                                          |
|                                        v                                          |
|  +-----------------------------------------------------------------------------+  |
|  | Target HTTP Proxy (http-lb-target-proxy)  -->  URL Map (http-lb: /*)        |  |
|  +-------------------------------------|---------------------------------------+  |
|                                        |                                          |
|                                        v                                          |
|  +-----------------------------------------------------------------------------+  |
|  | CLOUD ARMOR SECURITY POLICY: denylist-siege                                 |  |
|  |  • Prioridad 1000 : Match [SIEGE_IP]/32  --> DENY (403 Forbidden) [Borde]   |  |
|  |  • Regla Default  : Match *              --> ALLOW (Pasa al Backend)        |  |
|  +-------------------------------------|---------------------------------------+  |
+----------------------------------------|------------------------------------------+
                                         | Tráfico autorizado (Red privada Google)
                                         v
+-----------------------------------------------------------------------------------+
|                            VPC NETWORK: default                                   |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | Backend Service: http-backend (HTTP:80 | Logging Sample Rate: 1.0)          |  |
|  | Health Check: http-health-check (TCP:80 | Interval: 5s | Threshold: 2)      |  |
|  +-------------------|-------------------------------------|-------------------+  |
|                      |                                     |                      |
|      1. Tráfico Primario (<= 50 RPS)       2. Desbordamiento / Overflow (> 50 RPS)|
|                      |                                     |                      |
|                      v                                     v                      |
|  +-----------------------------------+   +-------------------------------------+  |
|  | REGION 1: us-central1             |   | REGION 2: us-east1                  |  |
|  | MIG: us-central1-mig (Multizona)  |   | MIG: us-east1-mig (Multizona)       |  |
|  | Template: us-central1-template    |   | Template: us-east1-template         |  |
|  | Balancing: RATE (Max 50 RPS)      |   | Balancing: UTILIZATION (80% CPU)    |  |
|  | Autoscaling: 1-2 VMs (e2-micro)   |   | Autoscaling: 1-2 VMs (e2-micro)     |  |
|  +-------------------|---------------+   +-------------------|-----------------+  |
|                      |                                       |                    |
|  +-------------------v---------------------------------------v-----------------+  |
|  | REGLAS DE FIREWALL (Aplicadas por Network Tag: http-server)                 |  |
|  |  • default-allow-http         : 0.0.0.0/0                      --> tcp:80   |  |
|  |  • default-allow-health-check : 130.211.0.0/22, 35.191.0.0/16  --> tcp      |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

## 2.4 Flujo de Decisión (Prueba de Estrés vs. Bloqueo Cloud Armor)

```text
FASE A: Prueba de carga con siege (Antes de Cloud Armor)
[siege-vm] ===(200 RPS)===> [ALB] ===(50 RPS)===> [us-central1-mig] (Tope RATE alcanzado)
                              |
                              +===(150 RPS)===> [us-east1-mig]    (Absorbe overflow < 80% CPU)

FASE B: Mitigación en el borde (Con Cloud Armor 'denylist-siege' activo)
[siege-vm] ===(curl/siege)===> [Cloud Armor] --X (403 Forbidden en el borde; nunca entra a la VPC)
[Usuario ] ===(Navegador )===> [Cloud Armor] ===> [http-backend] ===> [MIGs] (200 OK)
```
---

## 3. Solución Completa 100 % CLI (`gcloud`)

> **Nota crítica sobre nombres de recursos en CLI vs. Consola:** En Google Cloud CLI (`gcloud`), los nombres de recursos (`instance-templates` e `instance-groups`) **no admiten espacios ni letras mayúsculas** (deben cumplir la expresión regular `[a-z]([-a-z0-9]*[a-z0-9])?`). Mientras la consola muestra visualmente `Region 1-template`, en CLI se crean en minúsculas con guiones (`region-1-template`, `region-1-mig`). Los scripts de verificación de Qwiklabs validan la configuración funcional de los recursos (tags, subredes, MIGs, backend service y política de Cloud Armor).

### Preparación de Variables de Entorno
Reemplaza `REGION_1`, `REGION_2`, `REGION_3` y `ZONE_3` con los valores asignados en el panel izquierdo de tu laboratorio en Qwiklabs:

```bash
export REGION_1="us-east1"
export REGION_2="europe-west1"
export REGION_3="us-west1"
export ZONE_3="us-west1-b"

export PROJECT_ID=$(gcloud config get-value project)
echo "Proyecto: $PROJECT_ID | R1: $REGION_1 | R2: $REGION_2 | R3: $REGION_3 ($ZONE_3)"
```

---

### Task 1: Configurar Reglas de Firewall (HTTP y Health Checks)

```bash
# 1. Regla para permitir tráfico HTTP (tcp:80) desde cualquier origen hacia instancias con tag 'http-server'
gcloud compute firewall-rules create default-allow-http \
  --network=default \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=http-server

# 2. Regla obligatoria para los Health Checks de Google Cloud (rangos 130.211.0.0/22 y 35.191.0.0/16)
gcloud compute firewall-rules create default-allow-health-check \
  --network=default \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp \
  --source-ranges=130.211.0.0/22,35.191.0.0/16 \
  --target-tags=http-server
```

---

### Task 2: Crear Instance Templates y Managed Instance Groups (MIGs)

```bash
# 1. Crear Instance Template para Region 1 (Global, e2-micro, tag http-server, startup-script-url)
gcloud compute instance-templates create region-1-template \
  --machine-type=e2-micro \
  --network-interface=network=default,subnet=default \
  --region=$REGION_1 \
  --tags=http-server \
  --metadata=startup-script-url=gs://spls/gsp215/gcpnet/httplb/startup.sh

# 2. Crear Instance Template para Region 2
gcloud compute instance-templates create region-2-template \
  --machine-type=e2-micro \
  --network-interface=network=default,subnet=default \
  --region=$REGION_2 \
  --tags=http-server \
  --metadata=startup-script-url=gs://spls/gsp215/gcpnet/httplb/startup.sh

# 3. Crear Managed Instance Group (MIG) regional multizona en Region 1
gcloud compute instance-groups managed create region-1-mig \
  --base-instance-name=region-1-mig \
  --template=region-1-template \
  --size=1 \
  --region=$REGION_1

# 4. Configurar Autoscaling (1 a 2 instancias, CPU 80%, warm-up 45s) y Named Port (http:80) en Region 1
gcloud compute instance-groups managed set-autoscaling region-1-mig \
  --region=$REGION_1 \
  --min-num-replicas=1 \
  --max-num-replicas=2 \
  --target-cpu-utilization=0.80 \
  --cool-down-period=45

gcloud compute instance-groups managed set-named-ports region-1-mig \
  --region=$REGION_1 \
  --named-ports=http:80

# 5. Crear Managed Instance Group (MIG) regional multizona en Region 2
gcloud compute instance-groups managed create region-2-mig \
  --base-instance-name=region-2-mig \
  --template=region-2-template \
  --size=1 \
  --region=$REGION_2

# 6. Configurar Autoscaling (1 a 2 instancias, CPU 80%, warm-up 45s) y Named Port (http:80) en Region 2
gcloud compute instance-groups managed set-autoscaling region-2-mig \
  --region=$REGION_2 \
  --min-num-replicas=1 \
  --max-num-replicas=2 \
  --target-cpu-utilization=0.80 \
  --cool-down-period=45

gcloud compute instance-groups managed set-named-ports region-2-mig \
  --region=$REGION_2 \
  --named-ports=http:80

# 7. Verificar que las VMs de ambos MIGs están RUNNING (esperar ~45s para Apache)
sleep 45
gcloud compute instances list
```

---

### Task 3: Configurar el Global External Application Load Balancer (`http-lb`)

En `gcloud`, un Application Load Balancer global se construye ensamblando sus bloques arquitectónicos de adentro hacia afuera (*Health Check -> Backend Service -> Backends -> URL Map -> Target Proxy -> Forwarding Rules*):

```bash
# 1. Crear el Health Check TCP en el puerto 80
gcloud compute health-checks create tcp http-health-check \
  --port=80

# 2. Crear el Backend Service global con logging habilitado (sample-rate=1.0)
gcloud compute backend-services create http-backend \
  --protocol=HTTP \
  --port-name=http \
  --health-checks=http-health-check \
  --enable-logging \
  --logging-sample-rate=1.0 \
  --global

# 3. Adjuntar Region 1-mig con Balancing Mode RATE (Max 50 RPS por instancia)
gcloud compute backend-services add-backend http-backend \
  --instance-group=region-1-mig \
  --instance-group-region=$REGION_1 \
  --balancing-mode=RATE \
  --max-rate-per-instance=50 \
  --capacity-scaler=1.0 \
  --global

# 4. Adjuntar Region 2-mig con Balancing Mode UTILIZATION (Max 80% CPU)
gcloud compute backend-services add-backend http-backend \
  --instance-group=region-2-mig \
  --instance-group-region=$REGION_2 \
  --balancing-mode=UTILIZATION \
  --max-utilization=0.80 \
  --capacity-scaler=1.0 \
  --global

# 5. Crear el URL Map apuntando todo el tráfico por defecto a http-backend
gcloud compute url-maps create http-lb \
  --default-service=http-backend

# 6. Crear el Target HTTP Proxy
gcloud compute target-http-proxies create http-lb-target-proxy \
  --url-map=http-lb

# 7. Crear las Forwarding Rules globales (IPv4 e IPv6) en puerto 80
gcloud compute forwarding-rules create http-lb-forwarding-rule \
  --load-balancing-scheme=EXTERNAL_MANAGED \
  --network-tier=PREMIUM \
  --ip-version=IPV4 \
  --global \
  --target-http-proxy=http-lb-target-proxy \
  --ports=80

gcloud compute forwarding-rules create http-lb-ipv6-forwarding-rule \
  --load-balancing-scheme=EXTERNAL_MANAGED \
  --network-tier=PREMIUM \
  --ip-version=IPV6 \
  --global \
  --target-http-proxy=http-lb-target-proxy \
  --ports=80

# 8. Obtener y exportar las IPs asignadas al Load Balancer
export LB_IP_V4=$(gcloud compute forwarding-rules describe http-lb-forwarding-rule --global --format="get(IPAddress)")
export LB_IP_V6=$(gcloud compute forwarding-rules describe http-lb-ipv6-forwarding-rule --global --format="get(IPAddress)")

echo "LB IPv4: http://$LB_IP_V4"
echo "LB IPv6: http://[$LB_IP_V6]"
```

---

### Task 4: Probar el Load Balancer y Ejecutar Prueba de Estrés (`siege`)

```bash
# 1. Verificar estado de salud de los backends (esperar hasta que healthState sea HEALTHY)
gcloud compute backend-services get-health http-backend --global

# 2. Probar acceso HTTP desde Cloud Shell (puede tardar 2-5 min en propagarse en el Edge)
curl -s http://$LB_IP_V4

# 3. Crear la máquina atacante 'siege-vm' en Region 3
gcloud compute instances create siege-vm \
  --zone=$ZONE_3 \
  --machine-type=e2-medium \
  --subnet=default

# 4. Guardar la IP externa de siege-vm para usarla en Cloud Armor (Task 5)
export SIEGE_IP=$(gcloud compute instances describe siege-vm --zone=$ZONE_3 --format="get(networkInterfaces[0].accessConfigs[0].natIP)")
echo "IP Externa de siege-vm: $SIEGE_IP"

# 5. Instalar siege y lanzar ataque de carga (150 usuarios concurrentes por 120s) vía SSH
gcloud compute ssh siege-vm --zone=$ZONE_3 --quiet --command="
  sudo apt-get update && sudo apt-get -y install siege &&
  siege -c 150 -t120s http://$LB_IP_V4
"
```

---

### Task 5: Bloquear `siege-vm` en el Borde con Cloud Armor (`denylist-siege`)

```bash
# 1. Crear la política de seguridad de Cloud Armor con acción por defecto ALLOW
gcloud compute security-policies create denylist-siege \
  --description="Denylist siege-vm IP at the Google Edge"

# 2. Agregar regla de prioridad 1000 para denegar (403) el tráfico proveniente de SIEGE_IP
gcloud compute security-policies rules create 1000 \
  --security-policy=denylist-siege \
  --src-ip-ranges="${SIEGE_IP}/32" \
  --action=deny-403 \
  --description="Deny traffic from siege-vm"

# 3. Adjuntar la política de seguridad al Backend Service 'http-backend'
gcloud compute backend-services update http-backend \
  --security-policy=denylist-siege \
  --global

# 4. Esperar ~60-90 segundos para la propagación de la regla en los PoPs de Google Edge
sleep 75

# 5. Verificar que siege-vm recibe HTTP 403 Forbidden
echo "--> Petición desde siege-vm (DEBE DEVOLVER 403 Forbidden):"
gcloud compute ssh siege-vm --zone=$ZONE_3 --quiet --command="curl -i -s http://$LB_IP_V4 | head -n 10"

# 6. Verificar que Cloud Shell (otra IP) sigue teniendo acceso HTTP 200 OK
echo "--> Petición desde Cloud Shell (DEBE DEVOLVER 200 OK):"
curl -i -s http://$LB_IP_V4 | head -n 10

# 7. Lanzar segundo ataque breve desde siege-vm para poblar los logs de Cloud Armor
gcloud compute ssh siege-vm --zone=$ZONE_3 --quiet --command="siege -c 150 -t20s http://$LB_IP_V4"

# 8. Consultar directamente desde CLI los logs de bloqueo de Cloud Armor en Cloud Logging
gcloud logging read 'resource.type="http_load_balancer" AND jsonPayload.enforcedSecurityPolicy.name="denylist-siege"' \
  --limit=5 \
  --format="table(timestamp,httpRequest.remoteIp,httpRequest.status,jsonPayload.enforcedSecurityPolicy.name,jsonPayload.enforcedSecurityPolicy.configuredAction)"
```

---

## 4. Matriz de Componentes y Causalidad (Qué crea cada recurso)

| Recurso Creado | Configuración Clave | Efecto Directo en el Comportamiento del Sistema |
| :--- | :--- | :--- |
| **`default-allow-http`** | `0.0.0.0/0` -> `tcp:80` (`tag: http-server`) | Permite que el tráfico web proxied desde el Load Balancer llegue al servidor Apache de las VMs. |
| **`default-allow-health-check`** | `130.211.0.0/22`, `35.191.0.0/16` -> `tcp` | Permite que los sondadores centrales de Google verifiquen la salud de las VMs. **Sin esta regla, el LB marca los backends como `UNHEALTHY` y devuelve `502 Bad Gateway`.** |
| **`region-1-mig` (Backend 1)** | Balancing Mode: `RATE` (`50 RPS` máx.) | Actúa como destino primario para clientes cercanos a *Region 1* (como `siege-vm` en *Region 3*). Al superar 50 RPS por instancia, fuerza al LB a desviar tráfico a *Region 2*. |
| **`region-2-mig` (Backend 2)** | Balancing Mode: `UTILIZATION` (`80% CPU` máx.) | Absorbe clientes cercanos a *Region 2* y recibe el tráfico desbordado (*overflow*) cuando *Region 1* alcanza su límite de RPS. |
| **`http-lb` (External ALB)** | `EXTERNAL_MANAGED`, Global Anycast, IPv4 + IPv6 | Expone una única IP global en el borde de Google. Termina conexiones IPv6 de clientes y las traduce a IPv4 hacia los backends internos. |
| **`denylist-siege` (Cloud Armor)** | Rule `1000`: `${SIEGE_IP}/32` -> `deny-403` | Intercepta y descarta los paquetes de `siege-vm` en el **Google Edge** (antes de entrar a la VPC), protegiendo la CPU y red de los MIGs. |

---

## 5. Conceptos Clave y Reglas de Oro para el Examen ACE

1. **Rangos IP de Health Checks de Google Cloud (Pregunta fija de examen):**
   - Para **Global External Application Load Balancers** (y Proxy Network Load Balancers), los *Health Checks* siempre provienen de **`130.211.0.0/22`** y **`35.191.0.0/16`**. Debes crear explícitamente una regla de firewall `INGRESS` permitiendo estos dos rangos hacia las instancias backend; de lo contrario, el balanceador asumirá que todas las instancias están caídas.
2. **Enrutamiento por Proximidad y Desbordamiento (*Overflow*):**
   - Un *Global External Application Load Balancer* utiliza **Anycast**: anuncia la misma IP global desde todos los *Points of Presence* (PoPs) de Google en el mundo.
   - El tráfico entra por el PoP más cercano al usuario y se enruta por la red troncal privada de Google hacia el **backend saludable más cercano** que aún tenga capacidad disponible. Solo cuando ese backend se satura (según su `Balancing mode`: `RATE` o `UTILIZATION`), el balanceador envía el excedente a otra región.
3. **¿Dónde se adjuntan las políticas de Cloud Armor?**
   - Las políticas de seguridad de **Cloud Armor** se adjuntan a nivel de **`Backend Service`** (`--security-policy`), **no** al *Frontend* ni al *URL Map*. Esto permite aplicar distintas reglas WAF/DDoS a diferentes microservicios detrás de un mismo balanceador.
4. **Prioridad de Reglas en Cloud Armor vs. VPC Firewall:**
   - En **Cloud Armor**, un número de prioridad **más bajo** tiene **mayor precedencia** (ej. prioridad `1000` se evalúa antes que la regla por defecto `2147483647`), y la evaluación se detiene en la **primera coincidencia** (*first-match wins*), a diferencia de las reglas de firewall de VPC donde reglas `ALLOW` y `DENY` de distinta prioridad siguen un orden estricto de evaluación.
5. **External vs. External Managed (`EXTERNAL_MANAGED`):**
   - Google Cloud ofrece el **Global external Application Load Balancer** moderno (`--load-balancing-scheme=EXTERNAL_MANAGED`), basado en Envoy, que soporta gestión avanzada de tráfico y políticas de Cloud Armor de última generación frente al modo clásico (`EXTERNAL`).

---

## 6. Resolución de Errores Comunes (Troubleshooting)

| Error o Síntoma | Causa Raíz | Solución |
| :--- | :--- | :--- |
| `HTTP 404` o `502 Bad Gateway` al abrir `http://$LB_IP_V4` justo tras crear el LB | Los recursos globales de Google Edge (proxy, forwarding rule y rutas Anycast) tardan **2 a 5 minutos** en propagarse mundialmente, o el script de Apache aún no termina. | Esperar 3–5 minutos y validar con `gcloud compute backend-services get-health http-backend --global` que el estado sea `HEALTHY`. |
| `get-health` muestra `UNHEALTHY` indefinidamente | Falta la regla `default-allow-health-check` con los rangos `130.211.0.0/22` y `35.191.0.0/16`, o los MIGs no tienen el tag `http-server` / puerto nombrado `http:80`. | Verificar tags de las VMs (`gcloud compute instances describe`) y ejecutar `set-named-ports` en ambos MIGs. |
| `curl` desde `siege-vm` sigue devolviendo `200 OK` justo después de aplicar Cloud Armor | Las políticas de Cloud Armor tardan entre **60 y 120 segundos** en sincronizarse hacia todos los nodos del borde de Google. | Esperar 1 minuto y volver a ejecutar `curl -i http://$LB_IP_V4` desde `siege-vm` hasta confirmar `403 Forbidden`. |
| Al crear `region-1-template` por CLI da error `Invalid value for field 'resource.name'` | La CLI no acepta espacios ni mayúsculas (`Region 1-template`). | Usar nombres en minúsculas con guiones (`region-1-template`, `region-1-mig`), tal como está en la sección 3. |