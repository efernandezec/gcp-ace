# Guía Unificada de Laboratorio: Build a Secure Google Cloud Network: Challenge Lab (GSP322)

---

## 1. Resumen del Objetivo del Laboratorio

El propósito de **GSP322** es asegurar una red corporativa previamente expuesta en Google Cloud aplicando el **principio de mínimo privilegio (*Least Privilege*)**, segmentación mediante **VPC Firewall Rules**, **Network Tags** y acceso administrativo sin IP pública mediante **Bastion Host + Identity-Aware Proxy (IAP)**.

En términos prácticos, el laboratorio evalúa cuatro competencias esenciales para la certificación **Associate Cloud Engineer (ACE)**:
1. **Endurecimiento (*Hardening*) de VPC Firewall:** Identificar y eliminar reglas de firewall demasiado permisivas (como `0.0.0.0/0` abierto a todos los puertos) que anularían cualquier restricción posterior.
2. **Aislamiento de Plano de Administración (Bastion Host sin IP Pública):** Encender una instancia `bastion` sin dirección IP externa y habilitar su acceso SSH únicamente desde el rango reservado de Google para **Identity-Aware Proxy** (`35.235.240.0/20`).
3. **Exposición Selectiva de Servicios Web (`juice-shop`):** Permitir tráfico público (`0.0.0.0/0`) únicamente al puerto web **HTTP (`tcp:80`)** hacia el servidor de aplicaciones `juice-shop` mediante un *Network Tag* específico, manteniendo cerrado su puerto SSH (`tcp:22`) hacia internet.
4. **Salto Administrativo Interno (*Jump Host*):** Habilitar tráfico SSH interno (`tcp:22`) hacia `juice-shop` restringido exclusivamente al rango CIDR de la subred de administración (`acme-mgmt-subnet`) donde reside el `bastion`, y validar el salto completo (`IAP -> bastion -> juice-shop`).

---

## 2. Diagramas de Arquitectura, Flujos de Tráfico e Interacciones

### 2.1 Arquitectura de Seguridad, Reglas de Firewall y Network Tags

```mermaid
flowchart TB
    subgraph External["🌍 Internet / Clientes Externos"]
        User["👤 Usuario Web<br/>(Cualquier IP: 0.0.0.0/0)"]
        Admin["🧑‍💻 Administrador / Cloud Shell<br/>(Identidad IAM verificada)"]
    end

    subgraph Google_IAP["🛡️ Google Identity-Aware Proxy (IAP)"]
        IAP["Proxy Perimetral IAP<br/>Rango IP reservado: 35.235.240.0/20<br/>(Túnel TCP Forwarding hacia puerto 22)"]
    end

    subgraph VPC_Acme["🔵 VPC: acme-vpc (Custom VPC)"]
        subgraph Sub_Mgmt["📍 Subred: acme-mgmt-subnet"]
            Bastion["🖥️ VM: bastion<br/>• IP Pública: Ninguna (None)<br/>• Network Tag: <TAG_SSH_IAP>"]
        end

        subgraph Sub_App["📍 Subred de Aplicación"]
            Juice["🖥️ VM: juice-shop (Servidor Web)<br/>• Network Tags: <TAG_HTTP>, <TAG_SSH_INTERNAL>"]
        end

        FW_IAP["🧱 Firewall 1: allow-ssh-from-iap<br/>• Ingress | tcp:22 | Source: 35.235.240.0/20<br/>• Target Tag: <TAG_SSH_IAP>"]
        FW_HTTP["🧱 Firewall 2: allow-http-public<br/>• Ingress | tcp:80 | Source: 0.0.0.0/0<br/>• Target Tag: <TAG_HTTP>"]
        FW_INT["🧱 Firewall 3: allow-ssh-internal<br/>• Ingress | tcp:22 | Source: <CIDR_ACME_MGMT_SUBNET><br/>• Target Tag: <TAG_SSH_INTERNAL>"]
    end

    User -- "✅ HTTP :80" --> FW_HTTP --> Juice
    User -. "❌ SSH :22 (Bloqueado - Default Deny)" .-> Juice
    Admin -- "1️⃣ Túnel SSH cifrado" --> IAP
    IAP -- "2️⃣ SSH :22 permitido" --> FW_IAP --> Bastion
    Bastion -- "3️⃣ Salto SSH interno :22" --> FW_INT --> Juice
```

### 2.2 Secuencia de Conexión y Autenticación SSH (IAP $\rightarrow$ Bastion $\rightarrow$ Juice-Shop)

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 🧑‍💻 Consola GCP / Cloud Shell
    participant IAP as 🛡️ Google IAP (35.235.240.0/20)
    participant FW as 🧱 VPC Firewall (acme-vpc)
    participant Bastion as 🖥️ bastion (Sin IP Pública)
    participant Juice as 🖥️ juice-shop (IP Privada)

    Note over Admin,Juice: Fase 1: Conexión al Bastion vía IAP
    Admin->>IAP: Inicia sesión SSH (Botón SSH o gcloud compute ssh)
    IAP->>IAP: Valida permisos IAM (roles/iap.tunnelResourceAccessor)
    IAP->>FW: Reenvía paquete TCP :22 desde 35.235.240.0/20
    FW->>FW: Evalúa tag <TAG_SSH_IAP> -> ALLOW
    FW->>Bastion: Entrega tráfico al demonio sshd (:22)
    Bastion-->>Admin: Sesión shell abierta en bastion

    Note over Admin,Juice: Fase 2: Salto desde Bastion hacia juice-shop
    Admin->>Bastion: Ejecuta: gcloud compute ssh juice-shop --internal-ip
    Bastion->>Bastion: Genera par de llaves SSH y sube llave pública a metadata
    Bastion->>FW: Solicita conexión TCP :22 desde acme-mgmt-subnet
    FW->>FW: Evalúa CIDR origen y tag <TAG_SSH_INTERNAL> -> ALLOW
    FW->>Juice: Entrega tráfico al demonio sshd (:22)
    Juice-->>Bastion: Valida llave pública en metadata -> Sesión abierta
```

### 2.3 Arquitectura General y Flujo de Red

```text
+-----------------------------------------------------------------------------------+
|                          INTERNET / CLIENTES EXTERNOS                             |
|                                                                                   |
|   [ Usuario Web (0.0.0.0/0) ]                 [ Administrador GCP (IAM Auth) ]    |
+--------------|------------------------------------------------|-------------------+
               | HTTP :80                                       | HTTPS (Túnel IAP)
               |                                                v
               |                       +--------------------------------------------+
               |                       |   GOOGLE IDENTITY-AWARE PROXY (IAP)        |
               |                       |   Rango IP Origen: 35.235.240.0/20         |
               |                       +------------------------|-------------------+
               |                                                | TCP :22 (Interno)
               v                                                v
+-----------------------------------------------------------------------------------+
|                              VPC NETWORK: acme-vpc                                |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | REGLAS DE FIREWALL (INGRESS)                                                |  |
|  |  • [ELIMINADA] Regla permisiva inicial (0.0.0.0/0 -> All/Permissive)        |  |
|  |  • allow-ssh-from-iap : 35.235.240.0/20           -> tcp:22 [TAG_SSH_IAP]   |  |
|  |  • allow-http-public  : 0.0.0.0/0                 -> tcp:80 [TAG_HTTP]      |  |
|  |  • allow-ssh-internal : <CIDR_acme-mgmt-subnet>   -> tcp:22 [TAG_SSH_INT]   |  |
|  +-------------------|-------------------------------------|-------------------+  |
|                      |                                     |                      |
|                      v                                     v                      |
|  +-----------------------------------+   +-------------------------------------+  |
|  | SUBRED: acme-mgmt-subnet          |   | SUBRED DE APLICACIÓN                |  |
|  |                                   |   |                                     |  |
|  |  [ VM: bastion ]                  |   |  [ VM: juice-shop ]                 |  |
|  |  • External IP: None              |   |  • External IP: Efímera (HTTP)      |  |
|  |  • Tag: <TAG_SSH_IAP>             |   |  • Tags: <TAG_HTTP>, <TAG_SSH_INT>  |  |
|  +-------------------|---------------+   +------------------^------------------+  |
|                      |                                      |                     |
|                      +-------- SSH Interno (tcp:22) --------+                     |
|                         (gcloud compute ssh --internal-ip)                        |
+-----------------------------------------------------------------------------------+
```

### 2.4 Matriz de Decisión de Tráfico (Lo Permitido vs. Lo Bloqueado)

```text
TRÁFICO ENTRANTE A LA VPC (acme-vpc):
[Internet 0.0.0.0/0]  ===(TCP :80)===> [juice-shop]  ---> ✅ PERMITIDO (Tag HTTP)
[Internet 0.0.0.0/0]  ===(TCP :22)===> [juice-shop]  ---> ❌ BLOQUEADO (Implied Deny Ingress)
[Internet 0.0.0.0/0]  ===(TCP :22)===> [bastion]     ---> ❌ BLOQUEADO (Sin IP pública + Firewall)
[Google IAP /20]      ===(TCP :22)===> [bastion]     ---> ✅ PERMITIDO (Tag SSH IAP)
[acme-mgmt-subnet]    ===(TCP :22)===> [juice-shop]  ---> ✅ PERMITIDO (Tag SSH Internal)
```

### 2.5 Lab 
![alt text](image-1.png)

---

## 3. Solución Completa 100 % CLI (`gcloud`)

> **Nota crítica sobre los nombres de los Network Tags y Subredes:** En este Challenge Lab, Qwiklabs muestra los nombres literales de los tres *Network Tags* y del rango de `acme-mgmt-subnet` en el diagrama/enunciado de tu sesión (por ejemplo: `ssh-iap`, `http-server`, `ssh-internal` o variantes asignadas dinámicamente). Antes de ejecutar los comandos, sustituye las variables `<TAG_...>` con los nombres exactos que aparecen en tu pantalla.

### Preparación de Variables de Entorno

```bash
# 1. Reemplaza estos valores con los Network Tags exactos indicados en tu sesión del lab
export TAG_SSH_IAP="<REEMPLAZAR_POR_SSH_IAP_TAG>"
export TAG_HTTP="<REEMPLAZAR_POR_HTTP_TAG>"
export TAG_SSH_INTERNAL="<REEMPLAZAR_POR_SSH_INTERNAL_TAG>"

# 2. Detectar automáticamente el proyecto, VPC, zona de las instancias y CIDR de acme-mgmt-subnet
export PROJECT_ID=$(gcloud config get-value project)
export VPC_NAME=$(gcloud compute networks list --filter="name!=default" --format="value(name)" | head -n 1)
export ZONE=$(gcloud compute instances list --filter="name=bastion" --format="value(zone)")
export REGION=$(echo $ZONE | sed 's/-[a-z]$//')
export MGMT_SUBNET_CIDR=$(gcloud compute networks subnets describe acme-mgmt-subnet --region=$REGION --format="value(ipCidrRange)")

echo "Proyecto: $PROJECT_ID | VPC: $VPC_NAME | Zona: $ZONE | CIDR Mgmt: $MGMT_SUBNET_CIDR"
```

---

### Task 1: Eliminar las Reglas de Firewall Demasiado Permisivas

```bash
# 1. Listar todas las reglas de firewall en la VPC del laboratorio para identificar la regla permisiva
gcloud compute firewall-rules list --filter="network:$VPC_NAME" \
  --format="table(name,network,direction,sourceRanges.list():label=SRC_RANGES,allowed[].map().firewall_rule().list():label=ALLOW,targetTags.list():label=TAGS)"

# 2. Eliminar la regla abierta (ej. open-access o cualquier regla con 0.0.0.0/0 hacia todos los puertos/SSH)
export PERMISSIVE_RULE=$(gcloud compute firewall-rules list --filter="network:$VPC_NAME AND sourceRanges:0.0.0.0/0" --format="value(name)")
echo "Eliminando regla permisiva: $PERMISSIVE_RULE"

gcloud compute firewall-rules delete $PERMISSIVE_RULE --quiet
```

---

### Task 2: Encender la Instancia `bastion` y Verificar que No Tenga IP Pública

```bash
# 1. Iniciar la instancia bastion (que inicialmente está en estado TERMINATED/STOPPED)
gcloud compute instances start bastion --zone=$ZONE

# 2. Verificar estado RUNNING y confirmar que EXTERNAL_IP esté vacío (sin IP pública)
gcloud compute instances list --format="table(name,zone,status,networkInterfaces[0].networkIP:label=INTERNAL_IP,networkInterfaces[0].accessConfigs[0].natIP:label=EXTERNAL_IP)"
```

---

### Task 3: Permitir SSH (`tcp:22`) al `bastion` Únicamente desde IAP

```bash
# 1. Crear regla de firewall Ingress permitiendo tcp:22 desde el rango reservado de Google IAP (35.235.240.0/20)
gcloud compute firewall-rules create allow-ssh-from-iap \
  --network=$VPC_NAME \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=35.235.240.0/20 \
  --target-tags=$TAG_SSH_IAP

# 2. Asignar el Network Tag correspondiente a la instancia bastion
gcloud compute instances add-tags bastion \
  --zone=$ZONE \
  --tags=$TAG_SSH_IAP
```

---

### Task 4: Permitir Tráfico Público HTTP (`tcp:80`) hacia `juice-shop`

```bash
# 1. Crear regla de firewall Ingress permitiendo tcp:80 desde cualquier origen (0.0.0.0/0)
gcloud compute firewall-rules create allow-http-public \
  --network=$VPC_NAME \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=$TAG_HTTP

# 2. Asignar el Network Tag de HTTP a la instancia juice-shop
gcloud compute instances add-tags juice-shop \
  --zone=$ZONE \
  --tags=$TAG_HTTP
```

---

### Task 5: Permitir SSH Interno (`tcp:22`) desde `acme-mgmt-subnet` hacia `juice-shop`

```bash
# 1. Crear regla de firewall Ingress permitiendo tcp:22 solo desde el CIDR de acme-mgmt-subnet
gcloud compute firewall-rules create allow-ssh-internal \
  --network=$VPC_NAME \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=$MGMT_SUBNET_CIDR \
  --target-tags=$TAG_SSH_INTERNAL

# 2. Agregar el segundo Network Tag a juice-shop (se suma al tag HTTP existente)
gcloud compute instances add-tags juice-shop \
  --zone=$ZONE \
  --tags=$TAG_SSH_INTERNAL

# 3. Verificar que juice-shop tenga ambos tags aplicados correctamente
gcloud compute instances describe juice-shop --zone=$ZONE --format="value(tags.items)"
```

---

### Task 6: Validar el Acceso Encadenado (`IAP -> bastion -> juice-shop`)

```bash
# 1. Conectarse al bastion a través del túnel IAP y ejecutar inmediatamente el salto SSH interno hacia juice-shop
gcloud compute ssh bastion \
  --zone=$ZONE \
  --tunnel-through-iap \
  --command="gcloud compute ssh juice-shop --zone=$ZONE --internal-ip --quiet --command='hostname && whoami'"
```

*(Nota: Si prefieres entrar de forma interactiva para que el marcador registre la sesión activa, ejecuta primero `gcloud compute ssh bastion --zone=$ZONE --tunnel-through-iap` y, una vez dentro de la terminal del bastion, ejecuta `gcloud compute ssh juice-shop --zone=$ZONE --internal-ip`).*

---

## 4. Matriz de Componentes y Causalidad (Qué crea cada recurso)

| Recurso / Acción | Configuración Clave | Efecto Directo en el Comportamiento del Sistema |
| :--- | :--- | :--- |
| **Eliminación de regla permisiva** | Borrar regla `INGRESS` con `0.0.0.0/0` abierto | Restaura la postura segura por defecto de GCP (*Implied Deny Ingress*), bloqueando cualquier acceso no autorizado a puertos administrativos. |
| **`bastion` (Sin IP Pública)** | `External IP: None`, alojada en `acme-mgmt-subnet` | Elimina por completo la superficie de ataque directa desde internet hacia la máquina de administración. |
| **`allow-ssh-from-iap`** | `35.235.240.0/20` $\rightarrow$ `tcp:22` (`$TAG_SSH_IAP`) \vert{} Permite que el proxy perimetral de Google IAP establezca túneles SSH cifrados hacia `bastion` tras validar la identidad IAM del usuario. \vert{} \vert{} **`allow-http-public`** \vert{} `0.0.0.0/0` $\rightarrow$ `tcp:80` (`$TAG_HTTP`) | Expone únicamente el servicio web de `juice-shop` a los clientes de internet, manteniendo cerrado su puerto `22`. |
| **`allow-ssh-internal`** | `$MGMT_SUBNET_CIDR` $\rightarrow$ `tcp:22` (`$TAG_SSH_INTERNAL`) | Habilita la administración de `juice-shop` exclusivamente mediante salto desde máquinas ubicadas en la subred de gestión (`bastion`). |
| **`gcloud compute ssh --internal-ip`** | Generación automática de llaves SSH en metadata | Resuelve el error `Permission denied (publickey)` al inyectar una llave pública efímera en los metadatos del proyecto desde el `bastion`. |

---

## 5. Conceptos Clave y Reglas de Oro para el Examen ACE

1. **Rango IP de Identity-Aware Proxy (`35.235.240.0/20`):**
   - **Dato obligatorio de examen:** Siempre que se requiera habilitar acceso administrativo **SSH (`tcp:22`)** o **RDP (`tcp:3389`)** a instancias sin IP externa utilizando **Cloud IAP**, debes crear una regla de firewall `INGRESS` permitiendo como origen exacto **`35.235.240.0/20`**.
2. **Alcance de las Reglas de Firewall (Nivel VPC, no Global):**
   - Las reglas de firewall en Google Cloud pertenecen exclusivamente a **una red VPC específica** (`acme-vpc`). Crear una regla en `default` no tiene ningún efecto sobre las instancias conectadas a una VPC personalizada.
3. **Evaluación de Reglas de Firewall por Defecto (*Implied Rules*):**
   - Toda VPC en GCP tiene dos reglas implícitas invisibles con la prioridad más baja (`65535`):
     - **Implied Deny Ingress (`0.0.0.0/0` $\rightarrow$ DENY):** Bloquea todo el tráfico entrante a menos que una regla explícita `ALLOW` de mayor precedencia (número menor) lo autorice.
     - **Implied Allow Egress (`0.0.0.0/0` $\rightarrow$ ALLOW):** Permite todo el tráfico saliente desde las VMs.
4. **Network Tags vs. Service Accounts vs. Labels:**
   - **Network Tags:** Cadenas de texto simples aplicadas a las VMs para vincularlas con reglas de firewall y rutas (como en este lab). No son seguras frente a usuarios con permisos de edición de instancias, pero son el estándar ligero para segmentación por función.
   - **Service Accounts:** Identidades criptográficas usadas cuando necesitas control basado en IAM estricto para reglas de firewall entre microservicios.
   - **Labels:** Pares `clave:valor` usados exclusivamente para organización, inventario y desglose de facturación (*Billing*); **no** tienen efecto alguno sobre la red ni el firewall.
5. **Requisitos Completos de IAP en Producción (Firewall + IAM):**
   - Aunque Qwiklabs preasigna los permisos IAM a la cuenta `student`, en un entorno real y en preguntas del examen ACE necesitas **dos cosas** para que un usuario se conecte por IAP:
     1. **Permiso IAM:** Rol **`IAP-secured Tunnel User`** (`roles/iap.tunnelResourceAccessor`) sobre la instancia o proyecto.
     2. **Regla de Firewall:** `ALLOW INGRESS tcp:22` desde **`35.235.240.0/20`**.

---

## 6. Resolución de Errores Comunes (Troubleshooting)

| Error o Síntoma | Causa Raíz | Solución |
| :--- | :--- | :--- |
| `Permission denied (publickey)` al ejecutar `ssh juice-shop` desde el `bastion` | El firewall sí dejó pasar el paquete, pero el `bastion` no tiene una llave SSH privada en `~/.ssh/` registrada en los metadatos de `juice-shop` (la sesión web `SSH-in-browser` guarda la llave solo en la memoria de tu navegador). | Ejecutar `gcloud compute ssh juice-shop --zone=$ZONE --internal-ip` desde el `bastion` para que `gcloud` genere y registre las llaves automáticamente, o conectar al bastion con `gcloud compute ssh bastion --tunnel-through-iap -- -A`. |
| La conexión SSH hacia `bastion` o `juice-shop` se queda colgada (`Connection timed out`) | Falta la regla de firewall correspondiente, la regla se creó en la VPC `default` en lugar de `acme-vpc`, el *Network Tag* tiene un error tipográfico o intentaste usar la IP pública de `juice-shop` en lugar de su IP interna/hostname. | Verificar que la regla esté en `acme-vpc`, revisar el nombre exacto del tag en la VM (`gcloud compute instances describe`) y conectarse siempre por nombre interno o IP privada (`192.168.x.x`). |
| El verificador de Qwiklabs marca en rojo el punto de la regla de firewall | El rango origen es demasiado amplio (ej. `0.0.0.0/0` en lugar de `35.235.240.0/20` o el CIDR exacto de `acme-mgmt-subnet`) o sigue existiendo la regla permisiva inicial. | Eliminar cualquier regla con rangos más amplios de lo pedido y confirmar que `--source-ranges` coincida exactamente con `35.235.240.0/20` (IAP) y el CIDR de `acme-mgmt-subnet` (SSH interno). |
| Error `Could not fetch resource` al describir `acme-mgmt-subnet` | Se consultó la subred usando una zona (`us-central1-c`) en lugar de su región (`us-central1`). | Las subredes en GCP son recursos **regionales**, no zonales. Pasar `--region=us-central1` (sin la letra final `-c`). |