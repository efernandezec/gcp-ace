https://www.skills.google/course_templates/654/labs/592552

# Guía Unificada de Laboratorio: Create and Configure Multiple VPC Networks (GSP211)

---

## 1. Resumen del Objetivo del Laboratorio

El propósito de **GSP211** es demostrar de forma práctica cómo Google Cloud Platform (GCP) aísla e interconecta entornos de red mediante **Virtual Private Clouds (VPC)**, **subredes regionales** e instancias con **múltiples interfaces de red (Multi-NIC)**.

En términos prácticos, el laboratorio se estructura en cuatro etapas progresivas:
1. **Segmentación y control en modo Custom:** Crear dos redes VPC personalizadas (`managementnet` y `privatenet`) desde cero con rangos CIDR propios y reglas de firewall explícitas para habilitar el acceso entrante por `ICMP` (`ping`), `SSH` (`22`) y `RDP` (`3389`).
2. **Despliegue de cargas de trabajo por subred:** Asignar máquinas virtuales (`managementnet-vm-1` y `privatenet-vm-1`) a subredes específicas dentro de cada VPC aislada, coexistiendo con la red automática precreada `mynetwork` (`mynet-vm-1` y `mynet-vm-2`).
3. **Comprobación de aislamiento vs. alcance global:** Verificar que las instancias dentro de una **misma VPC** se comunican por IP interna sin importar la región o continente donde estén, mientras que las instancias ubicadas en **VPCs distintas** están totalmente aisladas internamente (aunque sean alcanzables por su IP externa).
4. **Interconexión mediante instancia puente Multi-NIC (`vm-appliance`):** Desplegar una instancia de 4 vCPUs (`e2-standard-4`) conectada simultáneamente a las tres redes (`privatenet`, `managementnet` y `mynetwork`) para analizar cómo el sistema operativo gestiona múltiples tarjetas de red, el servicio de DNS interno y la tabla de enrutamiento (`ip route`) vinculada a la interfaz primaria (`nic0` / `eth0`).

---

## 2. Diagramas de Arquitectura y Enrutamiento

### 2.1 Topología Multi-VPC y Aislamiento de Redes

```mermaid
flowchart TB
    subgraph Internet["🌐 Internet Público (IPs Externas)"]
        ExtTraffic["Tráfico Entrante ICMP / SSH (22) / RDP (3389)<br/>Origen permitido: 0.0.0.0/0"]
    end

    subgraph VPC_Auto["🔵 VPC 1: mynetwork (Auto Mode - Precreada)"]
        SubAuto1["Subred Region_1<br/>10.128.0.0/20 (o 10.138.0.0/20)"]
        SubAuto2["Subred Region_2<br/>10.132.0.0/20 (o 10.164.0.0/20)"]
        VM_My1["🖥️ mynet-vm-1 (e2-micro)<br/>Int: 10.128.0.2"]
        VM_My2["🖥️ mynet-vm-2 (e2-micro)<br/>Int: 10.132.0.2"]
        SubAuto1 --- VM_My1
        SubAuto2 --- VM_My2
    end

    subgraph VPC_Mgmt["🟢 VPC 2: managementnet (Custom Mode)"]
        SubMgmt["managementsubnet-1 (Region_1)<br/>10.130.0.0/20"]
        VM_Mgmt["🖥️ managementnet-vm-1 (e2-micro)<br/>Int: 10.130.0.2"]
        SubMgmt --- VM_Mgmt
    end

    subgraph VPC_Priv["🟠 VPC 3: privatenet (Custom Mode)"]
        SubPriv1["privatesubnet-1 (Region_1)<br/>172.16.0.0/24"]
        SubPriv2["privatesubnet-2 (Region_2)<br/>172.20.0.0/20 (Sin VMs)"]
        VM_Priv["🖥️ privatenet-vm-1 (e2-micro)<br/>Int: 172.16.0.2"]
        SubPriv1 --- VM_Priv
        SubPriv2
    end

    VM_My1 <-- "✅ Ping IP Interna<br/>(Misma VPC global, distinta región)" --> VM_My2
    VM_My1 x-- "❌ Ping IP Interna Bloqueado<br/>(VPCs aisladas)" --x VM_Mgmt
    VM_My1 x-- "❌ Ping IP Interna Bloqueado<br/>(VPCs aisladas)" --x VM_Priv
    ExtTraffic <-- "✅ Ping / SSH / RDP por IP Externa" --> VPC_Auto
    ExtTraffic <-- "✅ Ping / SSH / RDP por IP Externa" --> VPC_Mgmt
    ExtTraffic <-- "✅ Ping / SSH / RDP por IP Externa" --> VPC_Priv
```

### 2.2 Flujo de Enrutamiento de la Instancia Multi-NIC (`vm-appliance`)

```mermaid
flowchart LR
    subgraph Appliance["🛠️ vm-appliance (e2-standard-4 | 4 vCPUs = hasta 4 NICs)"]
        NIC0["eth0 (nic0 - Primaria)<br/>Red: privatenet (172.16.0.3)<br/>• Ruta directa: 172.16.0.0/24<br/>• Default Route: 0.0.0.0/0 via 172.16.0.1<br/>• DNS Interno activo aquí"]
        NIC1["eth1 (nic1 - Secundaria)<br/>Red: managementnet (10.130.0.3)<br/>• Solo ruta directa: 10.130.0.0/20"]
        NIC2["eth2 (nic2 - Secundaria)<br/>Red: mynetwork (10.128.0.3)<br/>• Solo ruta directa: 10.128.0.0/20"]
    end

    T1["🟠 privatenet-vm-1 (172.16.0.2)<br/>✅ Ping por IP y por Nombre DNS"]
    T2["🟢 managementnet-vm-1 (10.130.0.2)<br/>✅ Ping por IP Interna"]
    T3["🔵 mynet-vm-1 (10.128.0.2)<br/>✅ Ping por IP Interna"]
    T4["🔵 mynet-vm-2 (10.132.0.2 / Region_2)<br/>❌ 100% Packet Loss: subred no está en eth2;<br/>paquete sale por Default Route (eth0) a privatenet"]

    NIC0 --> T1
    NIC1 --> T2
    NIC2 --> T3
    NIC0 -. "Fuga por Default Gateway (0.0.0.0/0)" .-> T4
```

---

## 3. Solución Completa 100 % CLI (`gcloud`)

### Preparación de Variables de Entorno
Ajusta `REGION_1`, `ZONE_1`, `REGION_2` y `ZONE_2` según los valores asignados en el panel de Qwiklabs antes de ejecutar los bloques:

```bash
export REGION_1="us-west1"
export ZONE_1="us-west1-b"
export REGION_2="europe-west1"
export ZONE_2="europe-west1-c"

gcloud auth list
gcloud config list project
```

### Task 1: Crear Redes VPC en Modo Custom y Reglas de Firewall

```bash
# 1. Crear red managementnet (Custom Mode) y su subred managementsubnet-1
gcloud compute networks create managementnet --subnet-mode=custom

gcloud compute networks subnets create managementsubnet-1 \
  --network=managementnet \
  --region=$REGION_1 \
  --range=10.130.0.0/20

# 2. Crear red privatenet (Custom Mode) y sus dos subredes regionales
gcloud compute networks create privatenet --subnet-mode=custom

gcloud compute networks subnets create privatesubnet-1 \
  --network=privatenet \
  --region=$REGION_1 \
  --range=172.16.0.0/24

gcloud compute networks subnets create privatesubnet-2 \
  --network=privatenet \
  --region=$REGION_2 \
  --range=172.20.0.0/20

# 3. Verificar redes y subredes creadas
gcloud compute networks list
gcloud compute networks subnets list --sort-by=NETWORK

# 4. Crear reglas de firewall permitiendo ICMP (ping), SSH (tcp:22) y RDP (tcp:3389)
gcloud compute firewall-rules create managementnet-allow-icmp-ssh-rdp \
  --direction=INGRESS \
  --priority=1000 \
  --network=managementnet \
  --action=ALLOW \
  --rules=icmp,tcp:22,tcp:3389 \
  --source-ranges=0.0.0.0/0

gcloud compute firewall-rules create privatenet-allow-icmp-ssh-rdp \
  --direction=INGRESS \
  --priority=1000 \
  --network=privatenet \
  --action=ALLOW \
  --rules=icmp,tcp:22,tcp:3389 \
  --source-ranges=0.0.0.0/0

# 5. Listar y verificar todas las reglas de firewall por VPC
gcloud compute firewall-rules list --sort-by=NETWORK
```

### Task 2: Crear Instancias Virtuales en Cada Subred

```bash
# 1. Crear managementnet-vm-1 en managementsubnet-1
gcloud compute instances create managementnet-vm-1 \
  --zone=$ZONE_1 \
  --machine-type=e2-micro \
  --subnet=managementsubnet-1

# 2. Crear privatenet-vm-1 en privatesubnet-1
gcloud compute instances create privatenet-vm-1 \
  --zone=$ZONE_1 \
  --machine-type=e2-micro \
  --subnet=privatesubnet-1

# 3. Listar todas las instancias con sus IPs internas y externas
gcloud compute instances list --sort-by=ZONE
```

### Task 3: Verificar Conectividad Externa vs. Interna entre VPCs

```bash
# 1. Capturar IPs internas y externas en variables de entorno
export MYNET_VM2_EXT=$(gcloud compute instances describe mynet-vm-2 --zone=$ZONE_2 --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
export MGMT_VM1_EXT=$(gcloud compute instances describe managementnet-vm-1 --zone=$ZONE_1 --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
export PRIV_VM1_EXT=$(gcloud compute instances describe privatenet-vm-1 --zone=$ZONE_1 --format='get(networkInterfaces[0].accessConfigs[0].natIP)')

export MYNET_VM2_INT=$(gcloud compute instances describe mynet-vm-2 --zone=$ZONE_2 --format='get(networkInterfaces[0].networkIP)')
export MGMT_VM1_INT=$(gcloud compute instances describe managementnet-vm-1 --zone=$ZONE_1 --format='get(networkInterfaces[0].networkIP)')
export PRIV_VM1_INT=$(gcloud compute instances describe privatenet-vm-1 --zone=$ZONE_1 --format='get(networkInterfaces[0].networkIP)')

# 2. Ejecutar pruebas de ping desde mynet-vm-1 vía SSH
gcloud compute ssh mynet-vm-1 --zone=$ZONE_1 --command="
  echo '=== 1. PING A IPs EXTERNAS (Todas deben responder) ==='
  ping -c 3 $MYNET_VM2_EXT
  ping -c 3 $MGMT_VM1_EXT
  ping -c 3 $PRIV_VM1_EXT

  echo '=== 2. PING A IPs INTERNAS ==='
  echo '--> Hacia mynet-vm-2 (Misma VPC, distinta región - ÉXITO):'
  ping -c 3 $MYNET_VM2_INT

  echo '--> Hacia managementnet-vm-1 (VPC aislada - FALLA 100% packet loss):'
  ping -c 3 $MGMT_VM1_INT || true

  echo '--> Hacia privatenet-vm-1 (VPC aislada - FALLA 100% packet loss):'
  ping -c 3 $PRIV_VM1_INT || true
"
```

### Task 4: Crear Instancia Multi-NIC (`vm-appliance`) y Analizar Rutas

```bash
# 1. Crear vm-appliance (e2-standard-4 = 4 vCPUs -> hasta 4 NICs) conectada a las 3 subredes
gcloud compute instances create vm-appliance \
  --zone=$ZONE_1 \
  --machine-type=e2-standard-4 \
  --network-interface=subnet=privatesubnet-1 \
  --network-interface=subnet=managementsubnet-1 \
  --network-interface=subnet=mynetwork

# 2. Inspeccionar interfaces, tabla de enrutamiento y conectividad interna desde vm-appliance
gcloud compute ssh vm-appliance --zone=$ZONE_1 --command="
  echo '=== INTERFACES DE RED (eth0, eth1, eth2) ==='
  sudo ifconfig

  echo '=== TABLA DE RUTAS DEL SISTEMA OPERATIVO ==='
  ip route

  echo '=== PRUEBAS DE PING INTERNO ==='
  echo '--> 1. Hacia privatenet-vm-1 por IP (eth0 - ÉXITO):'
  ping -c 3 $PRIV_VM1_INT

  echo '--> 2. Hacia privatenet-vm-1 por Nombre DNS (DNS interno en nic0 - ÉXITO):'
  ping -c 3 privatenet-vm-1

  echo '--> 3. Hacia managementnet-vm-1 por IP (eth1 - ÉXITO):'
  ping -c 3 $MGMT_VM1_INT

  echo '--> 4. Hacia mynet-vm-1 por IP (eth2 - subred directa - ÉXITO):'
  ping -c 3 \$(hostname -I | awk '{print \$3}' | sed 's/\.[0-9]*$/\.2/')

  echo '--> 5. Hacia mynet-vm-2 por IP (Otra subred regional de mynetwork - FALLA):'
  ping -c 3 $MYNET_VM2_INT || true
"
```

---

## 4. Mapa de Recursos y Direccionamiento del Lab

| Recurso / VM | Red VPC | Modo VPC | Subred | Región | Rango CIDR / IP Interna |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`mynet-vm-1`** | `mynetwork` | `AUTO` | `mynetwork` | `Region_1` | `10.128.0.0/20` (o `10.138.0.0/20`) |
| **`mynet-vm-2`** | `mynetwork` | `AUTO` | `mynetwork` | `Region_2` | `10.132.0.0/20` (o `10.164.0.0/20`) |
| **`managementnet-vm-1`** | `managementnet` | `CUSTOM` | `managementsubnet-1` | `Region_1` | `10.130.0.0/20` (`10.130.0.2`) |
| **`privatenet-vm-1`** | `privatenet` | `CUSTOM` | `privatesubnet-1` | `Region_1` | `172.16.0.0/24` (`172.16.0.2`) |
| *(Sin VMs)* | `privatenet` | `CUSTOM` | `privatesubnet-2` | `Region_2` | `172.20.0.0/20` |
| **`vm-appliance`** | • `privatenet` (`nic0`)<br>• `managementnet` (`nic1`)<br>• `mynetwork` (`nic2`) | Multi-NIC | • `privatesubnet-1`<br>• `managementsubnet-1`<br>• `mynetwork` | `Region_1` | • `172.16.0.3`<br>• `10.130.0.3`<br>• `10.128.0.3` |

---

## 5. Conceptos Clave y Reglas de Oro para el Examen ACE

1. **VPC Global vs. Subred Regional:**
   - Una VPC es global: instancias en regiones distintas dentro de la **misma VPC** se comunican por IP interna sin configuración adicional (`mynet-vm-1` $\leftrightarrow$ `mynet-vm-2`).
   - Las subredes son regionales y abarcan todas las **zonas** de esa región.
2. **Aislamiento entre VPCs:**
   - Dos VPCs distintas (`mynetwork`, `managementnet`, `privatenet`) están completamente incomunicadas por IP interna por defecto, aunque estén en la misma región y zona. Para unirlas se requiere **VPC Network Peering**, **Cloud VPN** o una instancia **Multi-NIC**.
3. **Firewall en Redes Custom:**
   - Las redes en modo `CUSTOM` nacen sin reglas de entrada (`Ingress`), aplicando únicamente la regla implícita **Deny All Ingress** (prioridad `65535`). Sin reglas explícitas, ni siquiera el tráfico interno dentro de la misma subred puede iniciar conexiones hacia la VM.
   - El firewall de GCP es **stateful**: al permitir tráfico entrante (`tcp:22`, `tcp:3389`, `icmp`), el tráfico de respuesta saliente queda autorizado automáticamente.
4. **Cálculo de IPs Utilizables por Subred:**
   - En cualquier rango CIDR $/N$, el total de direcciones es $2^{32-N}$, pero Google Cloud reserva **4 IPs** en cada subred (`.0` red, `.1` gateway predeterminado, penúltima IP reservada y última IP broadcast).
   - Ejemplo: `172.16.0.0/24` tiene $2^8 = 256$ IPs totales, pero **252 hosts utilizables** ($256 - 4$).
5. **Límite de Interfaces de Red (NICs) según vCPUs:**
   - $< 2$ vCPUs (`e2-micro`, `e2-medium`) o $2$ vCPUs (`e2-standard-2`): máximo **2 NICs**.
   - $4$ vCPUs (`e2-standard-4`): máximo **4 NICs**.
   - $\ge 8$ vCPUs (`e2-standard-8` o superior): máximo **8 NICs** (límite máximo absoluto en GCP).
   - Las NICs **solo pueden configurarse al momento de crear la VM** y exigen que los rangos CIDR de sus subredes **no se solapen**.
6. **Enrutamiento y DNS en Instancias Multi-NIC:**
   - Solo la interfaz primaria (**`nic0` / `eth0`**) recibe la **ruta por defecto (`0.0.0.0/0`)** y el servicio de **DNS interno** (por eso `ping privatenet-vm-1` por nombre funciona, pero hacia otras redes requiere IP).
   - Las interfaces secundarias (`eth1`, `eth2`) únicamente enrutan tráfico hacia el rango CIDR directo de su propia subred regional. Cualquier destino fuera de esas subredes (como `mynet-vm-2` en otra región) sale por `eth0` hacia `privatenet` y se descarta, salvo que se configure **Policy-Based Routing** en Linux.

---

## 6. Resolución de Errores Comunes (Troubleshooting)

| Error o Síntoma | Causa Raíz | Solución |
| :--- | :--- | :--- |
| `Subnetwork CIDR ranges overlap` al crear `vm-appliance` | Intentar conectar dos subredes con rangos IP superpuestos (ej. dos redes en modo `AUTO`). | Asegurar que todas las subredes conectadas a la misma VM Multi-NIC pertenezcan a bloques CIDR disjuntos. |
| `Maximum number of network interfaces exceeded` | Usar un tipo de máquina con menos de 4 vCPUs (ej. `e2-micro` o `e2-standard-2`) para 3 NICs. | Usar `--machine-type=e2-standard-4` (soporta hasta 4 NICs). |
| `Connection timed out` al conectar por SSH o `100% packet loss` en `ping` | Falta la regla de firewall `INGRESS` para `tcp:22` o `icmp` en la VPC destino. | Crear la regla de firewall en la VPC correspondiente permitiendo `icmp,tcp:22,tcp:3389`. |
| `ping mynet-vm-2` falla desde `vm-appliance` | `mynet-vm-2` está en otra subred regional (`Region_2`), no cubierta por la ruta directa de `eth2`; el tráfico fuga por `eth0`. | Comportamiento esperado en GSP211. En producción requiere *Policy-Based Routing* (`ip rule` + tablas en `/etc/iproute2/rt_tables`). |