https://www.skills.google/course_templates/654/labs/592553

# Guía Unificada de Laboratorio: VPC Networking - Controlling Access (GSP213)

---

## 1. Resumen del Objetivo del Laboratorio

El propósito de **GSP213** es implementar una arquitectura de servidores web redundantes y seguros en Google Cloud combinando **control de acceso a nivel de red** (*Network Tags* y reglas de Firewall) con **segregación de permisos administrativos** en Cloud IAM bajo el principio de mínimo privilegio (*Least Privilege*).

En términos prácticos, el laboratorio cubre tres ejes fundamentales para el examen **Associate Cloud Engineer (ACE)**:
1. **Despliegue automatizado con Startup Scripts y Network Tags:** Crear dos servidores web Nginx (`blue` con la etiqueta `web-server` y `green` sin etiquetas) en la VPC `default`, configurando sus páginas de bienvenida de forma desatendida al arrancar.
2. **Filtrado granular de tráfico HTTP (Externo vs. Interno):** Crear una regla de firewall (`allow-http-web-server`) que abra el puerto `tcp:80` e `icmp` hacia internet **únicamente** para las instancias etiquetadas con `web-server` (`blue`), bloqueando el acceso externo hacia `green` pero manteniendo la conectividad interna entre todas las máquinas de la VPC mediante `default-allow-internal`.
3. **Separación de funciones en IAM (*Network Admin* vs. *Security Admin*):** Autenticarse en CLI usando la llave de una *Service Account* (`network-admin`) para comprobar que el rol `Compute Network Admin` permite listar reglas de firewall pero **impide eliminarlas**, mientras que el rol `Compute Security Admin` otorga autoridad total para modificar y borrar reglas de firewall.

---

## 2. Diagramas de Arquitectura, Flujo de Red e IAM

### 2.1 Topología de Red y Filtrado por Network Tags

```mermaid
flowchart TB
    subgraph Internet["🌐 Internet Público / Cloud Shell (IPs Externas)"]
        ExtHTTP["Peticiones HTTP (tcp:80) / ICMP"]
    end

    subgraph VPC_Default["🔵 VPC: default (Auto Mode)"]
        subgraph Firewall_Rules["🛡️ Reglas de Firewall (Evaluación OR acumulativa)"]
            FW_Tag["allow-http-web-server (INGRESS)<br/>Origen: 0.0.0.0/0 | Puertos: tcp:80, icmp<br/>Target Tag: web-server"]
            FW_Int["default-allow-internal (Preexistente)<br/>Origen: 10.128.0.0/9 | Puertos: Todos<br/>Target: Todas las instancias de la VPC"]
        end

        VM_Blue["🖥️ blue (Debian 12 + Nginx)<br/>Tag: web-server<br/>Int: 10.128.0.2 | Ext: IP Pública"]
        VM_Green["🖥️ green (Debian 12 + Nginx)<br/>Tag: (Ninguno - Instancia de control)<br/>Int: 10.128.0.3 | Ext: IP Pública"]
        VM_Test["🖥️ test-vm (e2-micro)<br/>Cliente interno VPC<br/>Int: 10.128.0.4"]

        FW_Tag -- "✅ Coincide tag 'web-server'" --> VM_Blue
        FW_Tag -. "❌ Sin tag (Time out)" .-> VM_Green
        FW_Int <-- "✅ Tráfico HTTP interno permitido" --> VM_Blue
        FW_Int <-- "✅ Tráfico HTTP interno permitido" --> VM_Green
        FW_Int <-- "✅ Origen interno VPC" --> VM_Test
    end

    ExtHTTP --> FW_Tag
```

### 2.2 Flujo de Segregación de Roles IAM (`network-admin` Service Account)

```mermaid
flowchart LR
    SA["🤖 Service Account<br/>network-admin@PROJECT_ID.iam.gserviceaccount.com"]
    Key["🔑 credentials.json<br/>(gcloud auth activate-service-account)"]

    RoleNet["Rol 1: roles/compute.networkAdmin<br/>(Compute Network Admin)"]
    RoleSec["Rol 2: roles/compute.securityAdmin<br/>(Compute Security Admin)"]

    ActList["gcloud compute firewall-rules list<br/>✅ PERMITIDO en ambos roles"]
    ActDelNet["gcloud compute firewall-rules delete<br/>❌ DENEGADO (Falta compute.firewall.delete)"]
    ActDelSec["gcloud compute firewall-rules delete<br/>✅ PERMITIDO (Regla eliminada)"]

    SA --- Key
    Key --> RoleNet
    Key --> RoleSec

    RoleNet --> ActList
    RoleNet --> ActDelNet

    RoleSec --> ActList
    RoleSec --> ActDelSec
```

---

## 3. Solución Completa 100 % CLI (`gcloud`)

### Preparación de Variables de Entorno
Ajusta `ZONE` según la zona asignada en el panel de tu laboratorio en Qwiklabs:

```bash
export ZONE="us-central1-f"
export PROJECT_ID=$(gcloud config get-value project)
export STUDENT_EMAIL=$(gcloud config get-value account)

echo "Proyecto: $PROJECT_ID | Zona: $ZONE | Estudiante: $STUDENT_EMAIL"
```

---

### Task 1: Crear los Servidores Web (`blue` y `green`) con Startup Scripts

```bash
# 1. Crear servidor 'blue' CON el network tag 'web-server' y startup script de Nginx
gcloud compute instances create blue \
  --zone=$ZONE \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --tags=web-server \
  --metadata=startup-script='#!/bin/bash
apt-get update
apt-get install -y nginx-light
echo "<h1>Welcome to the blue server!</h1>" > /var/www/html/index.nginx-debian.html'

# 2. Crear servidor 'green' SIN network tags (instancia de control) y startup script de Nginx
gcloud compute instances create green \
  --zone=$ZONE \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --metadata=startup-script='#!/bin/bash
apt-get update
apt-get install -y nginx-light
echo "<h1>Welcome to the green server!</h1>" > /var/www/html/index.nginx-debian.html'

# 3. Esperar ~45 segundos a que finalicen los startup scripts en segundo plano
sleep 45

# 4. Verificar que ambas instancias están RUNNING y revisar etiquetas asignadas
gcloud compute instances list --format="table(name,zone,networkInterfaces[0].networkIP,networkInterfaces[0].accessConfigs[0].natIP,tags.items)"
```

---

### Task 2: Crear Regla de Firewall Etiquetada y Probar Conectividad HTTP

```bash
# 1. Crear regla de firewall permitiendo tcp:80 e icmp SOLO a instancias con tag 'web-server'
gcloud compute firewall-rules create allow-http-web-server \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:80,icmp \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server

# 2. Crear instancia cliente 'test-vm' dentro de la red default
gcloud compute instances create test-vm \
  --machine-type=e2-micro \
  --subnet=default \
  --zone=$ZONE

# 3. Exportar IPs internas y externas de blue y green
export BLUE_EXTERNAL_IP=$(gcloud compute instances describe blue --zone=$ZONE --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
export GREEN_EXTERNAL_IP=$(gcloud compute instances describe green --zone=$ZONE --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
export BLUE_INTERNAL_IP=$(gcloud compute instances describe blue --zone=$ZONE --format='get(networkInterfaces[0].networkIP)')
export GREEN_INTERNAL_IP=$(gcloud compute instances describe green --zone=$ZONE --format='get(networkInterfaces[0].networkIP)')

# 4. Probar conectividad HTTP EXTERNA desde Cloud Shell
echo "--> Curl externo a BLUE (tiene tag web-server - DEBE FUNCIONAR):"
curl -m 3 http://$BLUE_EXTERNAL_IP

echo "--> Curl externo a GREEN (NO tiene tag - DEBE DAR TIMEOUT):"
curl -m 3 http://$GREEN_EXTERNAL_IP || true

# 5. Probar conectividad HTTP INTERNA desde test-vm (regla default-allow-internal)
echo "--> Curl interno desde test-vm hacia BLUE (DEBE FUNCIONAR):"
gcloud compute ssh test-vm --zone=$ZONE --quiet --command="curl -s http://$BLUE_INTERNAL_IP"

echo "--> Curl interno desde test-vm hacia GREEN (DEBE FUNCIONAR):"
gcloud compute ssh test-vm --zone=$ZONE --quiet --command="curl -s http://$GREEN_INTERNAL_IP"
```

---

### Task 3: Explorar Roles IAM (`Network Admin` vs. `Security Admin`)

```bash
# 1. Definir correo de la Service Account precreada
export SA_EMAIL="network-admin@${PROJECT_ID}.iam.gserviceaccount.com"

# 2. Asignar el rol Compute Network Admin a la Service Account
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/compute.networkAdmin"

# 3. Generar llave JSON local y activar la Service Account como identidad en Cloud Shell
gcloud iam service-accounts keys create $HOME/credentials.json \
  --iam-account=$SA_EMAIL

gcloud auth activate-service-account --key-file=$HOME/credentials.json

# 4. Comprobar permisos de Network Admin: listar funciona, borrar firewall FALLA
echo "--> Listar reglas de firewall como Network Admin (DEBE FUNCIONAR):"
gcloud compute firewall-rules list

echo "--> Intentar borrar regla de firewall como Network Admin (DEBE FALLAR por IAM):"
gcloud compute firewall-rules delete allow-http-web-server --quiet || true

# 5. Cambiar el rol de la Service Account a Compute Security Admin
# (Volvemos temporalmente a tu cuenta de estudiante para modificar la política IAM del proyecto)
gcloud config set account $STUDENT_EMAIL

gcloud projects remove-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/compute.networkAdmin"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/compute.securityAdmin"

# 6. Reactivar la Service Account y repetir el borrado de la regla de firewall
gcloud auth activate-service-account --key-file=$HOME/credentials.json

echo "--> Borrar regla de firewall como Security Admin (DEBE FUNCIONAR):"
gcloud compute firewall-rules delete allow-http-web-server --quiet

# 7. Restaurar tu cuenta de estudiante y verificar que el acceso externo a 'blue' quedó bloqueado
gcloud config set account $STUDENT_EMAIL

echo "--> Curl externo a BLUE tras borrar la regla (DEBE DAR TIMEOUT):"
curl -m 3 http://$BLUE_EXTERNAL_IP || true
```

---

## 4. Resumen de Recursos y Matriz de Conectividad

| Instancia / Recurso | Network Tag | IP Interna | IP Externa | Acceso HTTP Externo (`curl` Cloud Shell) | Acceso HTTP Interno (`curl` desde `test-vm`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`blue`** | `web-server` | `10.128.0.2` | Dinámica | **Permitido** mientras exista `allow-http-web-server` | **Permitido** vía `default-allow-internal` |
| **`green`** | *(Ninguno)* | `10.128.0.3` | Dinámica | **Bloqueado** (*Timeout*) en todo momento | **Permitido** vía `default-allow-internal` |
| **`test-vm`** | *(Ninguno)* | `10.128.0.4` | Dinámica | N/A (Cliente de pruebas) | Origen autorizado (`10.128.0.0/9`) |

---

## 5. Conceptos Clave y Reglas de Oro para el Examen ACE

1. **Encapsulación HTTP dentro de TCP (`tcp:80`):**
   - El firewall de VPC en GCP opera en **Capa 3 y Capa 4** (IP, TCP, UDP, ICMP). No inspecciona protocolos de Capa 7 como HTTP directamente; como el tráfico HTTP viaja encapsulado dentro de segmentos TCP dirigidos al puerto `80`, las reglas web siempre se definen como `tcp:80` (y `tcp:443` para HTTPS).
2. **Evaluación Acumulativa (Lógica OR) y Stateful del Firewall:**
   - Las reglas `INGRESS` son permisivas y acumulativas: si un paquete coincide con **al menos una** regla `ALLOW` (por ejemplo, `default-allow-internal` para tráfico interno desde `10.128.0.0/9`), el tráfico pasa aunque otra regla (`allow-http-web-server`) no aplique a esa VM.
   - El firewall es **stateful**: al permitir la entrada de peticiones a `tcp:80`, las respuestas de Nginx hacia el cliente quedan autorizadas automáticamente sin requerir reglas `EGRESS`.
3. **Network Tags vs. Service Accounts en Reglas de Firewall:**
   - Los **Network Tags** (`--target-tags=web-server`) son cadenas de texto simples útiles para agrupar VMs en reglas de firewall y rutas, pero **cualquier usuario con permisos de edición de instancias (`compute.instances.setTags`) puede modificarlos**.
   - En entornos de producción de alta seguridad, Google recomienda filtrar reglas de firewall por **Target Service Account** (`--target-service-accounts`), ya que cambiar la identidad de una VM requiere permisos IAM mucho más estrictos.
4. **Segregación de Roles de Red y Seguridad en IAM:**
   - **`roles/compute.networkAdmin`:** Administra VPCs, subredes, rutas, peering e IPs externas. Tiene permisos de solo lectura sobre firewalls (`compute.firewalls.list` / `get`), pero **no puede crear, editar ni eliminar reglas de firewall**.
   - **`roles/compute.securityAdmin`:** Administra exclusivamente **reglas de firewall y certificados SSL**, sin permisos para alterar la topología de redes ni crear VMs.
5. **Gestión Segura de Credenciales de Service Accounts:**
   - Descargar llaves JSON (`gcloud iam service-accounts keys create`) crea credenciales estáticas de larga duración que representan un riesgo si se filtran. En producción dentro de GCP se debe adjuntar la Service Account directamente a la VM, o usar **Service Account Impersonation** (`--impersonate-service-account`) y **Workload Identity Federation** desde entornos externos.

---

## 6. Resolución de Errores Comunes (Troubleshooting)

| Error o Síntoma | Causa Raíz | Solución |
| :--- | :--- | :--- |
| `curl http://$BLUE_EXTERNAL_IP` da *Connection timed out* justo tras crear `blue` | Faltan ~30–60 s para que termine `apt-get install -y nginx-light` o aún no se crea la regla de firewall `allow-http-web-server`. | Esperar 1 minuto, verificar el script con `sudo journalctl -u google-startup-scripts.service` y crear la regla de firewall en Task 2. |
| `Cloud Logging Client Error: Permission 'logging.logEntries.create' denied` en logs de arranque | La cuenta de servicio de la VM no tiene permisos para escribir logs de startup en Cloud Logging. | Error benigno; confirmar que al final del log aparece `Finished google-startup-scripts.service`. |
| `gcloud compute ssh` pide `Enter passphrase` (`ssh-keygen`) | Es la primera conexión SSH desde Cloud Shell en el proyecto y aún no existe el par de llaves `~/.ssh/google_compute_engine`. | Presionar `Enter` dos veces (frase de paso vacía) para generar las llaves automáticamente. |
| `Required 'compute.firewall.delete' permission` al intentar borrar la regla | La CLI está autenticada con la Service Account `network-admin` teniendo únicamente el rol `roles/compute.networkAdmin`. | Comportamiento esperado en Task 3; reemplazar el rol por `roles/compute.securityAdmin` para habilitar el borrado. |