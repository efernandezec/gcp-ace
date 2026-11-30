# Guía Completa y Unificada: Identity-Aware Proxy (IAP) y Chrome Enterprise Premium (Consola + CLI)

Este documento consolida los fundamentos teóricos, la arquitectura de red y permisos, y el flujo de ejecución completo para el laboratorio **GSP1036: Securing Virtual Machines using Chrome Enterprise Premium**. El objetivo técnico es habilitar el acceso administrativo remoto (SSH y RDP) hacia instancias de Compute Engine aisladas (sin dirección IP externa) utilizando túneles cifrados mediante **IAP TCP Forwarding**, eliminando la necesidad de servidores bastión (*Jump Hosts*) o VPN tradicionales.

---

## 1. Fundamentos Conceptuales de Identity-Aware Proxy (IAP)

### Modelo Zero Trust y Proxy Inverso
- **Problema tradicional vs. Zero Trust:** Exponer los puertos `22` (SSH) o `3389` (RDP) a internet mediante IPs públicas expone las máquinas virtuales (VMs) a ataques de fuerza bruta. **Chrome Enterprise Premium** (anteriormente *BeyondCorp Enterprise* o *BCE*) implementa el modelo **Zero Trust**, donde el acceso se concede verificando estrictamente la identidad y el contexto del usuario antes de establecer conectividad de red.
- **Proxy Directo vs. Proxy Inverso:**
  - **Proxy Directo (*Forward Proxy*):** Trabaja del lado del cliente; oculta la identidad/IP del usuario frente a internet y filtra tráfico saliente (ej. proxies corporativos o escolares).
  - **Proxy Inverso (*Reverse Proxy*):** Trabaja del lado del servidor; oculta la infraestructura interna frente a internet e intercepta peticiones entrantes antes de tocar las VMs (ej. **IAP**, Cloud Load Balancing, Cloud Armor). IAP recibe tráfico HTTPS desde internet, autentica el token de Google Cloud, valida roles en IAM y reenvía el tráfico internamente.

### Arquitectura de Red SDN y el Rango `35.235.240.0/20`
- **Enrutamiento sin IP Externa (Andromeda SDN):** Al crear una VM sin IP pública, únicamente se omite su interfaz hacia internet público, pero mantiene su tarjeta de red virtual conectada a la red privada definida por software (SDN) de Google mediante su IP interna (ej. `10.128.0.2`). Los proxies de IAP operan dentro de la misma red troncal privada de Google; cuando el túnel se autoriza, IAP inyecta los paquetes directamente en la VPC aislada del proyecto sin salir al internet público.
- **Unicidad del bloque `35.235.240.0/20`:** Este bloque CIDR (4,096 direcciones IP) pertenece exclusivamente a la infraestructura global de proxies de IAP. Todos los proyectos de Google Cloud utilizan este mismo rango como origen en sus reglas de firewall sin colisionar entre sí porque cada VPC está lógicamente aislada y el hipervisor de red de Google enruta los paquetes basándose en los metadatos internos de proyecto, zona e instancia autenticados en la sesión HTTPS.
- **Diferencia entre Firewall Rule y Firewall Policy:**
  - **VPC Firewall Rule:** Regla individual aplicada exclusivamente dentro de una única red VPC.
  - **Firewall Policy:** Contenedor jerárquico que agrupa múltiples reglas y se aplica a nivel de Organización, Carpetas (*Folders*) o múltiples VPCs simultáneamente (soporta delegación mediante `goto_next`).
- **Protocolos Base de Administración:**
  - **SSH (Secure Shell, TCP 22):** Interfaz de línea de comandos (CLI) cifrada y ligera, estándar en Linux/Unix. Utiliza llaves criptográficas o credenciales de OS Login.
  - **RDP (Remote Desktop Protocol, TCP/UDP 3389):** Protocolo de interfaz gráfica (GUI) que transmite escritorio, ventanas y periféricos, estándar en Windows Server.
  - **Clientes y Reenvío Local (*Local Port Forwarding*):** Herramientas como `gcloud`, *IAP Desktop* o PuTTY encapsulan tráfico SSH/RDP dentro de HTTPS. Al ejecutar `start-iap-tunnel`, `gcloud` abre un puerto aleatorio en la máquina local (`localhost:PUERTO`) que redirige todo el tráfico hacia el puerto remoto de la VM privada a través del túnel cifrado.

### Modelo de Permisos en Dos Capas (Túnel vs. Sistema Operativo)
El acceso administrativo mediante IAP separa estrictamente el transporte de red de la autenticación en el sistema operativo:
1. **Capa 1 — Permiso del Túnel (`roles/iap.tunnelResourceAccessor`):** Rol *IAP-Secured Tunnel User*. Autoriza al usuario o *Service Account* a establecer el túnel TCP a través de IAP hasta la interfaz de red de la VM. Puede asignarse a nivel de proyecto o de forma granular sobre instancias específicas. Sin este rol, la conexión se rechaza antes de llegar al puerto de la VM.
2. **Capa 2 — Autenticación en el Sistema Operativo:** Una vez que el túnel llega al puerto `22` o `3389`, el SO exige credenciales:
   - Si el usuario ya posee una llave privada SSH registrada o la contraseña local de Windows, el rol del túnel es suficiente para alcanzar el login e ingresar.
   - Si se requiere que Google Cloud genere/inyecte llaves SSH automáticamente o restablezca contraseñas de Windows, se requieren permisos adicionales de Compute Engine (como `roles/compute.instanceAdmin.v1` o `roles/compute.osLogin`).

---

## 2. Diagramas de Configuración y Arquitectura en GCP

### 2.1 Secuencia de Configuración en GCP (Orden de Aprovisionamiento)

```mermaid
flowchart TD
    S1["1️⃣ Plano de Control (API)<br/>• Habilitar iap.googleapis.com<br/>• Aprovisiona endpoints de túnel en el proyecto"]
    S2["2️⃣ Red VPC Base<br/>• Contar con red VPC y subred (ej. default)<br/>• Comunicación interna habilitada por SDN"]
    S3["3️⃣ Despliegue de VMs (Compute Engine)<br/>• VMs privadas (linux-iap, windows-iap): External IP = None<br/>• VM puente (windows-connectivity): External IP = Ephemeral + Scope cloud-platform"]
    S4["4️⃣ Regla de Firewall (VPC Network)<br/>• Dirección: Ingress | Acción: Allow<br/>• Rango Origen: 35.235.240.0/20 (Google IAP)<br/>• Puertos: tcp:22 (SSH), tcp:3389 (RDP)"]
    S5["5️⃣ Permisos IAM (Security > IAP)<br/>• Rol: roles/iap.tunnelResourceAccessor (IAP-Secured Tunnel User)<br/>• Asignar a: Usuario + Service Account de VM puente"]
    S6["6️⃣ Conexión y Autenticación OS<br/>• Túnel HTTPS cifrado (443) hacia la VM privada<br/>• Auth OS: Llaves SSH (Linux) o User/Pass (Windows)"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

### 2.2 Arquitectura de Tráfico y Ejecución del Flujo

```mermaid
flowchart LR
    subgraph Local["💻 1. Tu Equipo (Ubuntu)"]
        U["Remmina (Cliente RDP)"]
    end

    subgraph GCP_Public["🌐 2. Borde Público de GCP"]
        Jump["🖥️ windows-connectivity<br/>(VM Puente / Jump Host)<br/>• IP Externa: Ephemeral<br/>• Scope: cloud-platform (All APIs)<br/>• SA: ...-compute@developer..."]
        IAP["🛡️ Identity-Aware Proxy (IAP)<br/>• API: iap.googleapis.com<br/>• Encapsula TCP en HTTPS (443)<br/>• Valida IAM: roles/iap.tunnelResourceAccessor"]
    end

    subgraph VPC["🔒 3. Red VPC Privada (Sin IP Externa)"]
        FW["🧱 VPC Firewall Rule<br/>• Origen: 35.235.240.0/20<br/>• Puertos: tcp:22, tcp:3389"]
        Linux["🐧 linux-iap<br/>• External IP: None<br/>• Auth OS: Llaves SSH"]
        Win["🪟 windows-iap<br/>• External IP: None<br/>• Auth OS: User/Pass Windows"]
    end

    U -- "1. RDP directo (Puerto 3389)" --> Jump
    Jump -- "2a. gcloud ssh --tunnel-through-iap<br/>(PuTTY)" --> IAP
    Jump -- "2b. IAP Desktop o<br/>start-iap-tunnel (localhost:puerto)" --> IAP
    IAP -- "3. Tráfico interno autorizado" --> FW
    FW -- "Puerto 22" --> Linux
    FW -- "Puerto 3389" --> Win
```

---

## 3. Flujo Completo en Cloud Shell / CLI (Lab GSP1036)

### Configuración Inicial
Define las variables de entorno del proyecto, zona y cuentas para ejecutar todo el flujo de manera reproducible y sin errores tipográficos.

```bash
# Definir proyecto activo y obtener metadatos básicos
export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format="value(projectNumber)")
export ZONE=$(gcloud compute project-info describe --format="value(commonInstanceMetadata.items[google-compute-default-zone])")

# Si la zona por defecto no está configurada en metadatos, asignarla manualmente (ej. us-central1-a)
export ZONE=${ZONE:-"us-central1-a"}
gcloud config set compute/zone $ZONE

# Identificar la cuenta de estudiante activa y la Service Account por defecto de Compute Engine
export STUDENT_EMAIL=$(gcloud config get-value account)
export DEFAULT_SA="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"

echo "Proyecto: $PROJECT_ID | Zona: $ZONE | SA: $DEFAULT_SA"
```

### Task 1: Habilitar la API de Cloud Identity-Aware Proxy
Habilita el servicio necesario para gestionar túneles TCP y políticas de acceso.

```bash
# Habilitar la API de IAP en el proyecto
gcloud services enable iap.googleapis.com

# Verificar que la API aparezca habilitada
gcloud services list --enabled --filter="name:iap.googleapis.com"
```

### Task 2: Crear las Instancias Virtuales (Linux, Windows Demo y Windows Connectivity)
Despliega dos VMs privadas (`--no-address` elimina la IP externa) y una VM Windows con IP externa y acceso completo a las APIs de Cloud (`cloud-platform`) que actuará como estación de prueba.

```bash
# 1. Crear instancia Linux privada (sin IP externa)
gcloud compute instances create linux-iap \
  --zone=$ZONE \
  --machine-type=e2-medium \
  --network-interface=subnet=default,no-address

# 2. Crear instancia Windows Server 2016 privada (sin IP externa)
gcloud compute instances create windows-iap \
  --zone=$ZONE \
  --machine-type=e2-medium \
  --image-family=windows-2016 \
  --image-project=windows-cloud \
  --network-interface=subnet=default,no-address

# 3. Crear instancia Windows Connectivity (con IP externa e imagen personalizada de Qwiklabs)
gcloud compute instances create windows-connectivity \
  --zone=$ZONE \
  --machine-type=e2-medium \
  --image=iap-desktop-v001 \
  --image-project=qwiklabs-resources \
  --scopes=https://www.googleapis.com/auth/cloud-platform

# Verificar estado e IPs (linux-iap y windows-iap no deben mostrar EXTERNAL_IP)
gcloud compute instances list
```

### Task 3: Verificar el Aislamiento Inicial
Confirma que las instancias privadas no son alcanzables directamente sin la regla de firewall ni los permisos de túnel configurados.

```bash
# Intentar conexión SSH vía túnel IAP antes de configurar firewall/IAM (debe fallar por timeout/permisos)
gcloud compute ssh linux-iap --zone=$ZONE --tunnel-through-iap
```

### Task 4: Configurar la Regla de Firewall para IAP (`35.235.240.0/20`)
Permite el tráfico de entrada (Ingress) hacia los puertos `22` (SSH) y `3389` (RDP) únicamente desde el rango oficial de proxies de IAP.

```bash
# Crear regla de firewall permitiendo tráfico TCP 22 y 3389 exclusivamente desde IAP
gcloud compute firewall-rules create allow-ingress-from-iap \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22,tcp:3389 \
  --source-ranges=35.235.240.0/20

# Inspeccionar la regla creada
gcloud compute firewall-rules describe allow-ingress-from-iap
```

### Task 5: Otorgar Permisos de Túnel IAP (`roles/iap.tunnelResourceAccessor`)
Asigna el rol `IAP-Secured Tunnel User` de forma granular sobre las instancias `linux-iap` y `windows-iap` tanto para la Service Account de `windows-connectivity` como para la cuenta de usuario.

```bash
# Otorgar acceso al túnel IAP sobre linux-iap para la Service Account y el usuario
gcloud iap web add-iam-policy-binding \
  --resource-type=compute \
  --service=linux-iap \
  --zone=$ZONE \
  --member="serviceAccount:${DEFAULT_SA}" \
  --role="roles/iap.tunnelResourceAccessor"

gcloud iap web add-iam-policy-binding \
  --resource-type=compute \
  --service=linux-iap \
  --zone=$ZONE \
  --member="user:${STUDENT_EMAIL}" \
  --role="roles/iap.tunnelResourceAccessor"

# Otorgar acceso al túnel IAP sobre windows-iap para la Service Account y el usuario
gcloud iap web add-iam-policy-binding \
  --resource-type=compute \
  --service=windows-iap \
  --zone=$ZONE \
  --member="serviceAccount:${DEFAULT_SA}" \
  --role="roles/iap.tunnelResourceAccessor"

gcloud iap web add-iam-policy-binding \
  --resource-type=compute \
  --service=windows-iap \
  --zone=$ZONE \
  --member="user:${STUDENT_EMAIL}" \
  --role="roles/iap.tunnelResourceAccessor"
```

### Task 6 y Task 7: Demostrar Conectividad mediante Túneles SSH y RDP
Valida el acceso remoto a través de IAP generando credenciales de Windows y levantando túneles locales.

```bash
# 1. Probar conexión SSH hacia la VM Linux privada usando el túnel IAP
gcloud compute ssh linux-iap --zone=$ZONE --tunnel-through-iap --command="hostname && hostname -I"

# 2. Generar o restablecer credenciales de Windows para las instancias RDP
gcloud compute reset-windows-password windows-connectivity --zone=$ZONE --user=student --quiet
gcloud compute reset-windows-password windows-iap --zone=$ZONE --user=admin_iap --quiet

# 3. Iniciar un túnel TCP local hacia el puerto RDP (3389) de windows-iap
# El parámetro localhost:0 asigna automáticamente un puerto local libre (ej. localhost:54321)
gcloud compute start-iap-tunnel windows-iap 3389 \
  --local-host-port=localhost:0 \
  --zone=$ZONE
```

---

## 4. Equivalencia Rápida: Consola Web vs. CLI

| Operación | Consola Web (UI) | Comando CLI |
| :--- | :--- | :--- |
| **Habilitar API de IAP** | *APIs & Services > Library* > Buscar *Cloud Identity-Aware Proxy API* > **Enable**. | `gcloud services enable iap.googleapis.com` |
| **Crear VM sin IP externa** | *Compute Engine > VM instances > Create instance* > *Networking* > *External IPv4 address*: **None**. | `gcloud compute instances create [NAME] --network-interface=subnet=default,no-address` |
| **Crear VM con Access Scopes completos** | *Compute Engine > Create instance* > *Security > Access scopes*: **Allow full access to all Cloud APIs**. | `gcloud compute instances create [NAME] --scopes=[https://www.googleapis.com/auth/cloud-platform](https://www.googleapis.com/auth/cloud-platform)` |
| **Crear regla de Firewall para IAP** | *VPC Network > Firewall > Create Firewall Rule* > Source: `35.235.240.0/20`, TCP: `22, 3389`. | `gcloud compute firewall-rules create allow-ingress-from-iap --direction=INGRESS --action=ALLOW --rules=tcp:22,tcp:3389 --source-ranges=35.235.240.0/20` |
| **Asignar rol de Túnel IAP por VM** | *Security > Identity-Aware Proxy* > Pestaña *SSH and TCP Resources* > Seleccionar VMs > *Add principal* > `IAP-Secured Tunnel User`. | `gcloud iap web add-iam-policy-binding --resource-type=compute --service=[VM] --zone=[ZONE] --member=[MEMBER] --role=roles/iap.tunnelResourceAccessor` |
| **Conectar por SSH vía IAP** | *Compute Engine > VM instances* > Clic en botón **SSH** junto a la instancia privada. | `gcloud compute ssh [VM] --zone=[ZONE] --tunnel-through-iap` |
| **Generar contraseña Windows** | *Compute Engine > VM instances* > Menú desplegable junto a RDP > **Set Windows password**. | `gcloud compute reset-windows-password [VM] --zone=[ZONE] --user=[USER]` |
| **Abrir túnel local RDP** | Usar aplicación gráfica **IAP Desktop** o ejecutar túnel desde SDK. | `gcloud compute start-iap-tunnel [VM] 3389 --local-host-port=localhost:0 --zone=[ZONE]` |

---

## 5. Solución de Errores y Comportamientos Comunes (Troubleshooting)

1. **Error `Permission denied` o `Server refused to allocate pty` / fallo al iniciar el túnel IAP:**
   - **Causa:** El usuario o la *Service Account* de la máquina origen carece del rol `roles/iap.tunnelResourceAccessor` sobre la VM destino o a nivel de proyecto. También ocurre si la VM desde la que se origina la conexión (`windows-connectivity`) fue creada con *Access Scopes* restringidos que bloquean las llamadas a la API de IAP.
   - **Solución:** Verificar que el principal tenga `roles/iap.tunnelResourceAccessor` en la pestaña *SSH and TCP Resources* de IAP y confirmar que la VM origen tenga el scope `[https://www.googleapis.com/auth/cloud-platform](https://www.googleapis.com/auth/cloud-platform)`.

2. **Timeout de conexión (`Connection timed out` / `Code 4003` en IAP):**
   - **Causa:** IAP validó la identidad del usuario, pero el firewall de la VPC bloqueó el tráfico interno hacia los puertos `22` o `3389` de la VM porque falta la regla de ingreso desde el bloque CIDR de Google.
   - **Solución:** Crear o corregir la regla de firewall `INGRESS` permitiendo `tcp:22,tcp:3389` desde el rango exacto `35.235.240.0/20` aplicable a la instancia destino.

3. **El túnel IAP conecta, pero falla la autenticación SSH o RDP dentro del Sistema Operativo:**
   - **Causa:** Confusión entre capas de permisos. Tener `roles/iap.tunnelResourceAccessor` abre el canal de red hasta el puerto de la VM, pero no otorga privilegios administrativos dentro del sistema operativo para crear usuarios, inyectar llaves SSH o leer contraseñas de Windows.
   - **Solución:** Asignar `roles/compute.osLogin` (o `roles/compute.instanceAdmin.v1`) al usuario en IAM para permitir la gestión de credenciales del SO, o utilizar credenciales locales previamente configuradas en la máquina.

4. **Advertencia de pantalla de consentimiento OAuth (`OAuth Consent Screen error`) en la consola de IAP:**
   - **Causa:** La consola web de IAP muestra por defecto la pestaña *HTTPS Resources* (utilizada para proteger aplicaciones web en App Engine, Cloud Run o Load Balancers), la cual exige configurar una pantalla de consentimiento OAuth.
   - **Solución:** Ignorar el aviso y cambiar a la pestaña **SSH and TCP Resources**, ya que el reenvío de túneles TCP para VMs no requiere configuración de pantalla de consentimiento OAuth.