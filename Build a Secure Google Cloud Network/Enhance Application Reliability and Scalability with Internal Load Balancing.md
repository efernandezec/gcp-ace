https://www.skills.google/course_templates/654/labs/592555

# Guía Unificada de Laboratorio: Enhance Application Reliability and Scalability with Internal Load Balancing (GSP216)

---

## 1. Resumen del Objetivo del Laboratorio

El propósito de **GSP216** es diseñar, asegurar y validar una arquitectura de **alta disponibilidad (HA) y escalabilidad exclusivamente interna** dentro de una VPC personalizada (`my-internal-app`), exponiendo múltiples grupos de servidores privados detrás de una única dirección IP privada estática, sin que ninguna instancia quede expuesta a Internet.

En términos prácticos, el laboratorio cubre cuatro ejes fundamentales para el examen **Associate Cloud Engineer (ACE)**:
1. **Reglas de Firewall Internas y de Health Check con Mínimo Privilegio:** Restringir el acceso HTTP (`tcp:80`) únicamente al rango CIDR interno de la VPC (`10.10.0.0/16`) y permitir los sondeos obligatorios de *Health Check* desde los rangos reservados de Google (`130.211.0.0/22` y `35.191.0.0/16`) únicamente hacia las máquinas con el *Network Tag* `lb-backend`.
2. **Estandarización y Tolerancia a Fallos Zonales (MIGs):** Crear *Instance Templates* sin IP externa (`--no-address`) y *Managed Instance Groups (MIGs)* con autoescalado (1 a 2 instancias, umbral de CPU al 80 %) distribuidos en dos zonas distintas dentro de una misma región (`subnet-a` y `subnet-b`).
3. **Internal Passthrough Network Load Balancer (Capa 4):** Configurar un balanceador interno regional sin intermediarios (*Passthrough*), agrupando ambos MIGs bajo un mismo *Backend Service* y exponiendo una IP privada estática (`10.10.30.5`) como punto de entrada único.
4. **Verificación de Distribución y Preservación de IP Origen:** Comprobar desde una máquina cliente interna (`utility-vm` en `10.10.20.50`) que el balanceador alterna el tráfico entre ambas zonas y que, al ser *Passthrough*, los servidores backend reciben directamente la IP real del cliente (`10.10.20.50`) sin enmascaramiento de proxy.

---

## 2. Diagramas de Arquitectura, Flujos de Tráfico e Interacciones

### 2.1 Arquitectura Interna Regional y Flujo Passthrough

```mermaid
flowchart TB
    subgraph VPC["🔵 VPC: my-internal-app (10.10.0.0/16) — Región: REGION"]
        NAT["🌐 Cloud NAT (Preconfigurado)<br/>Salida a Internet para instalar Apache/PHP<br/>(Sin acceso entrante desde Internet)"]

        subgraph SubnetA["📍 subnet-a (10.10.20.0/24) — Zona A"]
            Client["💻 utility-vm (Cliente Interno)<br/>IP Privada: 10.10.20.50 | Sin IP Pública<br/>Ejecuta: curl 10.10.30.5"]
            MIG1["📦 instance-group-1 (Autoscaling 1-2 VMs @ 80% CPU)<br/>Template: instance-template-1 (e2-micro, tag: lb-backend)<br/>Backend VM: 10.10.20.2 (Apache + PHP)"]
        end

        subgraph SubnetB["📍 subnet-b (10.10.30.0/24) — Zona B"]
            ILB_FE["⚖️ Frontend (Forwarding Rule): my-ilb-forwarding-rule<br/>IP Estática Privada: 10.10.30.5 | TCP :80 | Scheme: INTERNAL"]
            ILB_BE["⚙️ Regional Backend Service: my-ilb (Passthrough L4)<br/>Health Check: my-ilb-health-check (TCP :80 | 5s | 2 OK / 2 Fail)"]
            MIG2["📦 instance-group-2 (Autoscaling 1-2 VMs @ 80% CPU)<br/>Template: instance-template-2 (e2-micro, tag: lb-backend)<br/>Backend VM: 10.10.30.2 (Apache + PHP)"]
        end

        subgraph Firewall["🛡️ Reglas de Firewall (Target Tag: lb-backend)"]
            FW_HTTP["app-allow-http<br/>Source: 10.10.0.0/16 -> tcp:80"]
            FW_HC["app-allow-health-check<br/>Source: 130.211.0.0/22, 35.191.0.0/16 -> tcp"]
        end
    end

    Probers["🩺 Google Cloud Health Check Probers<br/>(130.211.0.0/22, 35.191.0.0/16)"]

    Client -- "1. HTTP GET -> 10.10.30.5:80" --> ILB_FE
    ILB_FE --> ILB_BE
    ILB_BE -- "2a. Enruta directo (Zona A)" --> MIG1
    ILB_BE -- "2b. Enruta directo (Zona B)" --> MIG2
    MIG1 -. "3. Respuesta directa (Direct Server Return)<br/>Ve Client IP: 10.10.20.50" .-> Client
    MIG2 -. "3. Respuesta directa (Direct Server Return)<br/>Ve Client IP: 10.10.20.50" .-> Client

    Probers -. "Sondeos TCP :80 (Permitidos por FW_HC)" .-> MIG1 & MIG2
    FW_HTTP -. "Autoriza tráfico interno de VPC" .-> MIG1 & MIG2
    MIG1 & MIG2 -. "Egress apt-get update" .-> NAT
```

### 2.2 Secuencia de Peticiones y Comportamiento Passthrough

```mermaid
sequenceDiagram
    autonumber
    participant U as 💻 utility-vm (10.10.20.50)
    participant SDN as ⚖️ my-ilb (10.10.30.5:80 - Andromeda SDN)
    participant B1 as 🖥️ instance-group-1 (10.10.20.2 - Zona A)
    participant B2 as 🖥️ instance-group-2 (10.10.30.2 - Zona B)
    participant HC as 🩺 Google Health Checkers

    loop Cada 5 segundos (Monitoreo continuo)
        HC->>B1: TCP SYN :80 (desde 130.211.0.0/22 o 35.191.0.0/16)
        B1-->>HC: TCP SYN-ACK (Estado: HEALTHY)
        HC->>B2: TCP SYN :80 (desde 130.211.0.0/22 o 35.191.0.0/16)
        B2-->>HC: TCP SYN-ACK (Estado: HEALTHY)
    end

    Note over U,B2: Petición 1: curl 10.10.30.5
    U->>SDN: HTTP GET a 10.10.30.5:80 (Source IP: 10.10.20.50)
    SDN->>B1: Redirige paquete intacto (Sin proxy intermedio)
    B1-->>U: HTTP 200 OK (Client IP: 10.10.20.50 | Hostname: instance-group-1-xxxx)

    Note over U,B2: Petición 2: curl 10.10.30.5
    U->>SDN: HTTP GET a 10.10.30.5:80 (Source IP: 10.10.20.50)
    SDN->>B2: Redirige paquete intacto (Sin proxy intermedio)
    B2-->>U: HTTP 200 OK (Client IP: 10.10.20.50 | Hostname: instance-group-2-yyyy)
```

### 2.3 Esquema de Red y Direccionamiento IP en la VPC

```text
+-----------------------------------------------------------------------------------+
|                     VPC PERSONALIZADA: my-internal-app (10.10.0.0/16)             |
|                     (Sin IPs Públicas | Salida vía Cloud NAT)                     |
|                                                                                   |
|  +-------------------------------------+   +-----------------------------------+  |
|  | SUBNET-A: 10.10.20.0/24 (Zona A)    |   | SUBNET-B: 10.10.30.0/24 (Zona B)  |  |
|  |                                     |   |                                   |  |
|  | • 10.10.20.0  -> Network ID         |   | • 10.10.30.0  -> Network ID       |  |
|  | • 10.10.20.1  -> Default Gateway    |   | • 10.10.30.1  -> Default Gateway  |  |
|  | • 10.10.20.2  -> instance-group-1   |   | • 10.10.30.2  -> instance-group-2 |  |
|  |                  (Apache + PHP)     |   |                  (Apache + PHP)   |  |
|  | • 10.10.20.50 -> utility-vm         |   | • 10.10.30.5  -> my-ilb-ip (VIP)  |  |
|  |                  (Cliente curl)     |   |                  (Frontend ILB)   |  |
|  +------------------|------------------+   +-----------------|-----------------+  |
|                     |                                        ^                    |
|                     +----- 1. curl 10.10.30.5 (TCP:80) ------+                    |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | REGLAS DE FIREWALL (Aplicadas dinámicamente por Network Tag: lb-backend)    |  |
|  |  • app-allow-http         : 10.10.0.0/16                   --> tcp:80       |  |
|  |  • app-allow-health-check : 130.211.0.0/22, 35.191.0.0/16  --> tcp          |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

### 2.4 Flujo de Decisión (Passthrough vs. Direct Server Return)

```text
[utility-vm: 10.10.20.50]
       │
       ├──► (Task 2: Prueba directa) ──► curl 10.10.20.2 ──► Respuesta de Zona A
       ├──► (Task 2: Prueba directa) ──► curl 10.10.30.2 ──► Respuesta de Zona B
       │
       └──► (Task 4: Vía Balanceador) ─► curl 10.10.30.5 (Frontend ILB en subnet-b)
                                                │
                                                ▼ (Andromeda SDN - Sin Proxy)
                                      ┌─────────┴─────────┐
                                      ▼                   ▼
                             [instance-group-1]  [instance-group-2]
                             (10.10.20.2 - Z1)   (10.10.30.2 - Z2)
                                      │                   │
                                      └─────────┬─────────┘
                                                ▼ (Direct Server Return)
                                 Retorna HTML directo a 10.10.20.50
                                 (REMOTE_ADDR = 10.10.20.50 intacto)
```

### 2.5 Imagen lab 
![alt text](image.png)

---


## 3. Solución Completa 100 % CLI (`gcloud`)

### Preparación de Variables de Entorno
Reemplaza `REGION`, `ZONE_A` y `ZONE_B` con la región y dos zonas distintas dentro de esa misma región asignadas en tu laboratorio:

```bash
export REGION="us-central1"
export ZONE_A="us-central1-a"
export ZONE_B="us-central1-b"

export PROJECT_ID=$(gcloud config get-value project)
echo "Proyecto: $PROJECT_ID | Región: $REGION | Zona A: $ZONE_A | Zona B: $ZONE_B"
```

---

### Task 1: Configurar Reglas de Firewall (HTTP Interno y Health Checks)

```bash
# 1. Explorar la VPC preconfigurada 'my-internal-app' y sus subredes
gcloud compute networks subnets list --network=my-internal-app

# 2. Regla para permitir tráfico HTTP interno (tcp:80) desde toda la VPC (10.10.0.0/16) hacia tag 'lb-backend'
gcloud compute firewall-rules create app-allow-http \
  --network=my-internal-app \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=10.10.0.0/16 \
  --target-tags=lb-backend

# 3. Regla obligatoria para los Health Checks de Google Cloud (130.211.0.0/22 y 35.191.0.0/16)
gcloud compute firewall-rules create app-allow-health-check \
  --network=my-internal-app \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp \
  --source-ranges=130.211.0.0/22,35.191.0.0/16 \
  --target-tags=lb-backend
```

---

### Task 2: Crear Instance Templates, Managed Instance Groups (MIGs) y `utility-vm`

```bash
# 1. Crear el archivo local startup.sh que instala Apache, PHP y despliega la página dinámica
cat <<'EOF' > startup.sh
#!/bin/bash
apt-get update
apt-get install -y apache2 php libapache2-mod-php php-curl
cat <<'EOF_PHP' > /var/www/html/index.php
<h1>Internal Load Balancing Lab</h1>
<h2>Client IP</h2>
Your IP address : <?php echo $_SERVER['REMOTE_ADDR']; ?>
<h2>Hostname</h2>
Server Hostname: <?php echo gethostname(); ?>
<h2>Server Location</h2>
Region and Zone: <?php
  $ch = curl_init();
  curl_setopt($ch, CURLOPT_URL, "[http://metadata.google.internal/computeMetadata/v1/instance/zone](http://metadata.google.internal/computeMetadata/v1/instance/zone)");
  curl_setopt($ch, CURLOPT_HTTPHEADER, array('Metadata-Flavor: Google'));
  curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
  $zone = curl_exec($ch);
  $parts = explode('/', $zone);
  echo end($parts);
?>
EOF_PHP
rm -f /var/www/html/index.html
systemctl restart apache2
EOF

# 2. Crear Instance Template 1 (Global, e2-micro, subnet-a, sin IP externa, tag lb-backend)
gcloud compute instance-templates create instance-template-1 \
  --machine-type=e2-micro \
  --network-interface=network=my-internal-app,subnet=subnet-a,no-address \
  --tags=lb-backend \
  --metadata-from-file=startup-script=startup.sh

# 3. Crear Instance Template 2 (Idéntico, pero apuntando a subnet-b)
gcloud compute instance-templates create instance-template-2 \
  --machine-type=e2-micro \
  --network-interface=network=my-internal-app,subnet=subnet-b,no-address \
  --tags=lb-backend \
  --metadata-from-file=startup-script=startup.sh

# 4. Crear Managed Instance Group 1 en Zona A con Autoscaling (1 a 2 VMs, CPU 80%, warm-up 45s)
gcloud compute instance-groups managed create instance-group-1 \
  --base-instance-name=instance-group-1 \
  --template=instance-template-1 \
  --size=1 \
  --zone=$ZONE_A

gcloud compute instance-groups managed set-autoscaling instance-group-1 \
  --zone=$ZONE_A \
  --min-num-replicas=1 \
  --max-num-replicas=2 \
  --target-cpu-utilization=0.80 \
  --cool-down-period=45

# 5. Crear Managed Instance Group 2 en Zona B con Autoscaling (1 a 2 VMs, CPU 80%, warm-up 45s)
gcloud compute instance-groups managed create instance-group-2 \
  --base-instance-name=instance-group-2 \
  --template=instance-template-2 \
  --size=1 \
  --zone=$ZONE_B

gcloud compute instance-groups managed set-autoscaling instance-group-2 \
  --zone=$ZONE_B \
  --min-num-replicas=1 \
  --max-num-replicas=2 \
  --target-cpu-utilization=0.80 \
  --cool-down-period=45

# 6. Crear 'utility-vm' en subnet-a con IP privada fija 10.10.20.50 para pruebas internas
gcloud compute instances create utility-vm \
  --zone=$ZONE_A \
  --machine-type=e2-micro \
  --network-interface=network=my-internal-app,subnet=subnet-a,private-network-ip=10.10.20.50

# 7. Esperar ~60s para que los startup scripts instalen Apache/PHP y listar las IPs internas
sleep 60
gcloud compute instances list

# 8. Verificar acceso directo desde utility-vm hacia cada backend individual (10.10.20.2 y 10.10.30.2)
gcloud compute ssh utility-vm --zone=$ZONE_A --quiet --command="
  echo '--- Respuesta directa Backend 1 (10.10.20.2) ---' && curl -s 10.10.20.2 &&
  echo -e '\n--- Respuesta directa Backend 2 (10.10.30.2) ---' && curl -s 10.10.30.2
"
```

---

### Task 3: Configurar el Internal Passthrough Network Load Balancer (`my-ilb`)

En `gcloud`, un Internal Passthrough Network Load Balancer se construye ensamblando sus recursos regionales de adentro hacia afuera (*Health Check -> Backend Service -> Backends -> IP Estática Interna -> Forwarding Rule*):

```bash
# 1. Crear el Health Check TCP regional en el puerto 80
gcloud compute health-checks create tcp my-ilb-health-check \
  --region=$REGION \
  --port=80

# 2. Crear el Regional Backend Service con esquema INTERNAL (Passthrough TCP)
gcloud compute backend-services create my-ilb \
  --load-balancing-scheme=INTERNAL \
  --protocol=TCP \
  --region=$REGION \
  --health-checks=my-ilb-health-check \
  --health-checks-region=$REGION

# 3. Adjuntar instance-group-1 (Zona A) al Backend Service
gcloud compute backend-services add-backend my-ilb \
  --region=$REGION \
  --instance-group=instance-group-1 \
  --instance-group-zone=$ZONE_A

# 4. Adjuntar instance-group-2 (Zona B) al Backend Service
gcloud compute backend-services add-backend my-ilb \
  --region=$REGION \
  --instance-group=instance-group-2 \
  --instance-group-zone=$ZONE_B

# 5. Reservar la dirección IP privada estática 10.10.30.5 en subnet-b
gcloud compute addresses create my-ilb-ip \
  --region=$REGION \
  --subnet=subnet-b \
  --addresses=10.10.30.5

# 6. Crear la Forwarding Rule (Frontend) apuntando a 10.10.30.5 en TCP puerto 80
gcloud compute forwarding-rules create my-ilb-forwarding-rule \
  --load-balancing-scheme=INTERNAL \
  --network=my-internal-app \
  --subnet=subnet-b \
  --address=my-ilb-ip \
  --ip-protocol=TCP \
  --ports=80 \
  --backend-service=my-ilb \
  --backend-service-region=$REGION \
  --region=$REGION
```

---

### Task 4: Probar la Distribución de Tráfico del Internal Load Balancer

```bash
# 1. Verificar que ambos backends reportan estado HEALTHY en el Backend Service
gcloud compute backend-services get-health my-ilb --region=$REGION

# 2. Ejecutar múltiples peticiones curl hacia la IP del ILB (10.10.30.5) desde utility-vm
gcloud compute ssh utility-vm --zone=$ZONE_A --quiet --command="
  for i in {1..6}; do
    echo \"=== Petición #\$i ===\"
    curl -s 10.10.30.5 | grep -E 'Your IP address|Server Hostname|Region and Zone'
  done
"
```

---

## 4. Matriz de Componentes y Causalidad (Qué crea cada recurso)

| Recurso Creado | Configuración Clave | Efecto Directo en el Comportamiento del Sistema |
| :--- | :--- | :--- |
| **`app-allow-http`** | `10.10.0.0/16` -> `tcp:80` (`tag: lb-backend`) | Habilita la comunicación HTTP interna dentro de toda la VPC (`subnet-a` y `subnet-b`) hacia las VMs backend sin abrir acceso desde Internet. |
| **`app-allow-health-check`** | `130.211.0.0/22`, `35.191.0.0/16` -> `tcp` (`tag: lb-backend`) | Permite que los sondadores centrales de Google verifiquen el estado de los backends. **Sin esta regla, el ILB marca los backends como `UNHEALTHY` y no enruta tráfico.** |
| **`instance-template-1` / `2`** | `e2-micro`, `--no-address`, `tag: lb-backend`, `startup.sh` | Estandariza la creación de VMs privadas (sin IP pública) que instalan Apache/PHP saliendo a Internet exclusivamente a través de **Cloud NAT**. |
| **`instance-group-1` / `2`** | MIGs zonales en `ZONE_A` y `ZONE_B` (1–2 VMs @ 80 % CPU) | Proporciona resiliencia frente a caídas de una zona completa y autoescalado horizontal automático ante picos de CPU. |
| **`utility-vm`** | `10.10.20.50` en `subnet-a` (sin tag `lb-backend`) | Simula un servicio consumidor interno dentro de la VPC para ejecutar `curl` contra los backends directos y contra la VIP del balanceador. |
| **`my-ilb` + `my-ilb-ip`** | `INTERNAL`, `Passthrough`, `TCP:80`, VIP `10.10.30.5` | Expone una IP privada fija que distribuye conexiones TCP entre ambas zonas a nivel SDN (Andromeda) preservando la IP origen del cliente (`10.10.20.50`). |

---

## 5. Conceptos Clave y Reglas de Oro para el Examen ACE

1. **Alcance Regional vs. Multirregional en Internal Load Balancers:**
   - Un **Internal Passthrough Network Load Balancer** (esquema `INTERNAL`) y un **Internal Application Load Balancer** estándar (esquema `INTERNAL_MANAGED` regional) exigen que todos sus MIGs residan en la **misma región** que el balanceador (aunque pueden estar en distintas zonas para alta disponibilidad zonal).
   - Si necesitas balanceo interno entre **múltiples regiones** (por ejemplo, `us-central1` y `us-east1`), debes usar las variantes **Cross-Region** (`Cross-Region Internal Application LB` o `Cross-Region Internal Proxy Network LB`).
   - *Trampa de examen (`--allow-global-access`):* Activar **Global Access** en un Internal Load Balancer regional permite que clientes ubicados en *otras regiones* consuman su IP interna, pero **no** permite adjuntar MIGs de otras regiones detrás del balanceador.
2. **Passthrough vs. Proxy (Preservación de IP y Proxy-only Subnet):**
   - **Passthrough (Capa 4):** El tráfico viaja directo al backend sin intermediario; el backend ve la **IP real del cliente** (`10.10.20.50`) en `REMOTE_ADDR` y **no requiere** una *Proxy-only subnet*.
   - **Proxy (Capa 7 / Envoy):** El proxy termina la conexión del cliente y abre una nueva hacia el backend; requiere crear una subred dedicada con `--purpose=REGIONAL_MANAGED_PROXY` en la misma región.
3. **Jerarquía CIDR y Subredes en VPC:**
   - En GCP, las VPCs son globales, pero las **subredes son regionales** y sus rangos CIDR **no pueden solaparse**. Una regla de firewall con origen `10.10.0.0/16` (65.536 IPs) cubre automáticamente tanto `10.10.20.0/24` (`subnet-a`) como `10.10.30.0/24` (`subnet-b`), simplificando la administración frente a crear una regla por subred.
4. **Orden de Asignación DHCP en Subredes de GCP:**
   - GCP siempre reserva las dos primeras direcciones de cada subred (`.0` para la red y `.1` para el *default gateway*), así como las dos últimas (`.254` y `.255` en un `/24`). Por ello, la primera VM creada en `subnet-a` y `subnet-b` recibe `.2` (`10.10.20.2` y `10.10.30.2`).
5. **Rangos IP de Health Checks en GCP:**
   - Para **Internal Load Balancers** (Passthrough y Application) y **Global External Application Load Balancers**, las sondas de salud siempre provienen de **`130.211.0.0/22`** y **`35.191.0.0/16`**. *(Excepción: el External Passthrough Network Load Balancer clásico usa `209.85.152.0/22`, `209.85.204.0/22` y `35.191.0.0/16`).*

---

## 6. Resolución de Errores Comunes (Troubleshooting)

| Error o Síntoma | Causa Raíz | Solución |
| :--- | :--- | :--- |
| Error de validación en Task 2: *"Instance template is missing the 'lb-backend' network tag, the startup script..., or the 'my-internal-app' / 'subnet-a' subnetwork"* | Al crear el *Instance Template* por consola, el campo `startup-script` en **Management > Automation** no quedó guardado en *Custom metadata* (o `instance-template-2` se clonó antes de corregirlo). | Verificar con `gcloud compute instance-templates describe instance-template-1` que `startup-script` exista en `metadata.items`. Como los templates son inmutables, eliminar el MIG y el template defectuoso y recrearlos con `--metadata-from-file=startup-script=startup.sh`. |
| `curl: (7) Failed to connect to 10.10.20.2 port 80: Connection refused` justo tras crear las VMs | El *startup script* tarda entre **60 y 90 segundos** en descargar e instalar `apache2` y `php` a través de Cloud NAT. | Esperar 30–60 segundos y reintentar `curl 10.10.20.2`. Verificar que el router Cloud NAT esté activo si la instalación no avanza. |
| `curl 10.10.30.5` se queda colgado o falla mientras `curl 10.10.20.2` funciona | Falta la regla de firewall `app-allow-health-check` (`130.211.0.0/22`, `35.191.0.0/16`), o las VMs no tienen el tag `lb-backend`, provocando que el ILB vea todos los backends como `UNHEALTHY`. | Ejecutar `gcloud compute backend-services get-health my-ilb --region=$REGION` y validar que ambos MIGs muestren `healthState: HEALTHY`. |
| `curl 10.10.30.5` siempre responde desde el mismo MIG (`instance-group-1`) en pruebas rápidas | El algoritmo de distribución por defecto en Internal Passthrough NLB usa hashing de 5 tuplas (IP origen, puerto origen, IP destino, puerto destino, protocolo); con conexiones secuenciales rápidas o pocas muestras puede coincidir el hash. | Ejecutar un bucle de 10–15 peticiones `curl` o lanzar conexiones concurrentes desde `utility-vm` para observar el reparto entre `ZONE_A` y `ZONE_B`. |