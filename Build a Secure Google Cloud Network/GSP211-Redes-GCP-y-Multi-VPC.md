# Guía Conceptual: Arquitectura y Fundamentos de Redes en Google Cloud Platform (GCP)

Este documento consolida los **10 pilares fundamentales de redes en Google Cloud**, incluyendo modelos de conectividad, cálculo de direccionamiento CIDR, tablas de decisión y diagramas visuales de arquitectura para consulta rápida y preparación del examen **Associate Cloud Engineer (ACE)**.

---

## 1. Arquitectura Global de VPC y Subredes Regionales

- **VPC Global:** A diferencia de otros proveedores donde una red está atada a una sola región, en GCP una red **Virtual Private Cloud (VPC)** es un recurso global que abarca **todas las regiones del mundo** sobre la red troncal privada definida por software (Andromeda SDN) de Google. Dos instancias en continentes distintos dentro de la misma VPC se comunican directamente por IP privada sin túneles ni gateways adicionales.
- **Subredes Regionales (*Subnets*):** Cada subred vive dentro de una única región, pero abarca **todas sus zonas (*Zones*)**. Una instancia en `us-central1-a` y otra en `us-central1-b` comparten la misma subred y rango CIDR.
- **Aislamiento por defecto:** Dos VPCs distintas dentro de un mismo proyecto están completamente aisladas a nivel de red privada; sus instancias no pueden comunicarse por IP interna a menos que se configure explícitamente un mecanismo de interconexión (Peering, VPN o Multi-NIC).

### Comparativa: Modo Auto vs. Modo Custom

| Característica | Auto Mode (`AUTO`) | Custom Mode (`CUSTOM`) |
| :--- | :--- | :--- |
| **Creación de subredes** | Google crea **1 subred automáticamente en cada región** del mundo al crear la VPC. | La VPC nace **totalmente vacía** (0 subredes). El arquitecto define regiones y subredes manualmente. |
| **Rangos IP (CIDR)** | Predefinidos dentro del bloque fijo **`10.128.0.0/9`** con máscara `/20` por región. | Cualquier rango privado **RFC 1918** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) y máscara flexible (`/8` a `/29`). |
| **Conversión posterior** | **Se puede convertir** a `CUSTOM` (operación **irreversible**). | **No se puede convertir** a `AUTO`. |
| **Riesgo de solapamiento** | Alto (todas las redes Auto usan exactamente los mismos rangos por región). | Nulo si se planifican bloques CIDR disjuntos. |
| **Uso recomendado** | Pruebas rápidas y prototipos aislados. | **Entornos de producción**, arquitecturas multi-VPC, Peering y redes híbridas. |

---

## 2. Reglas de Firewall (Stateful, Prioridad y Objetivos)

- **Con estado (*Stateful*):** Al permitir el tráfico en una dirección (`Ingress` o `Egress`), el tráfico de respuesta asociado se permite automáticamente sin necesidad de crear una regla inversa.
- **Reglas implícitas por defecto (Prioridad `65535`):** Toda VPC incluye dos reglas invisibles en la base de su evaluación:
  - **Implied Deny All Ingress:** Bloquea todo el tráfico entrante hacia las instancias.
  - **Implied Allow All Egress:** Permite todo el tráfico saliente desde las instancias.
- **Prioridad:** Se evalúa por número entero de `0` a `65535`, donde **el número más bajo tiene mayor prioridad** (ej. `100` vence a `1000`). A igual prioridad, **Deny vence a Allow**.
- **Objetivos (*Targets*):**
  1. Todas las instancias de la VPC.
  2. Instancias filtradas por **Network Tags** (ej. `http-server`).
  3. Instancias asociadas a una **Service Account** (práctica recomendada en producción porque los permisos IAM controlan quién puede asignar una Service Account, mientras que cualquiera con acceso de edición a la VM puede cambiar un *tag*).
- **Firewall Rule vs. Firewall Policy:** Una *VPC Firewall Rule* aplica a una sola VPC; una *Firewall Policy* agrupa múltiples reglas de forma jerárquica a nivel de Organización, Carpetas o múltiples VPCs.

---

## 3. Direccionamiento IP, Cálculo CIDR y Protocolo ICMP

### Cálculo de Rangos CIDR y Reservas de Google
Una dirección IPv4 consta de **32 bits** (4 octetos de 8 bits). El prefijo `/N` fija los primeros $N$ bits para identificar la red y deja $32 - N$ bits libres para asignar hosts ($2^{32-N}$ direcciones totales).

Por ejemplo, en **`10.130.0.0/20`**:
- Bits fijos: `20` | Bits libres: $32 - 20 = 12$ → $2^{12} = 4,096$ direcciones IP.
- En el tercer octeto quedan $24 - 20 = 4$ bits libres ($2^4 = 16$ valores, de `0` a `15`), abarcando desde `10.130.0.0` hasta `10.130.15.255`.
- **Las 4 IPs reservadas por Google en cada subred:**
  1. **Primera IP (`.0`):** Dirección de red (*Network address*).
  2. **Segunda IP (`.1`):** Puerta de enlace predeterminada (*Default gateway*).
  3. **Penúltima IP:** Reservada por Google Cloud para infraestructura/mantenimiento.
  4. **Última IP:** Dirección de difusión (*Broadcast*).

### Tipos de Direcciones IP y Protocolos Base
- **IP Interna:** Asignada por DHCP desde la subred (efímera o estática regional). Es la única dirección visible dentro del sistema operativo (`ip a` / `ifconfig`).
- **IP Externa:** Opcional. Google realiza NAT 1:1 en el borde de red. Puede ser efímera o estática (**regional** para VMs y Network Load Balancers; **global** para HTTP(S) Load Balancers).
- **Alias IP Ranges:** Rangos secundarios de IPs internas asignados a una misma NIC, utilizados para otorgar IPs nativas a Pods y Services en **Google Kubernetes Engine (GKE)**.
- **Protocolo ICMP (*Internet Control Message Protocol*):** Protocolo de Capa 3 sin puertos que utiliza mensajes de control (*Echo Request* y *Echo Reply*) para diagnósticos de conectividad (`ping`, `traceroute`).

---

## 4. Rutas, Enrutamiento y Multi-NIC

- **Rutas generadas por el sistema:**
  - **Ruta por defecto (`0.0.0.0/0`):** Dirige el tráfico externo hacia el *Default Internet Gateway*.
  - **Rutas de subred:** Crean conectividad directa entre todas las subredes dentro de la misma VPC.
- **Rutas personalizadas (*Custom Routes*):** Estáticas (definidas manualmente hacia un siguiente salto) o dinámicas (intercambiadas vía **BGP** mediante **Cloud Router**).
- **Dynamic Routing Mode:** **Regional** (Cloud Router solo anuncia rutas de su propia región) o **Global** (anuncia rutas de todas las regiones de la VPC).
- **Instancias Multi-NIC (*Multiple Network Interfaces*):**
  - Una VM puede conectarse simultáneamente a varias VPCs (hasta 8 NICs según la cantidad de vCPUs) siempre que **los rangos CIDR de las subredes no se solapen**.
  - Solo la interfaz primaria (**`nic0` / `eth0`**) recibe la **ruta por defecto (`0.0.0.0/0`)** y la resolución del **DNS interno**. Las interfaces secundarias (`nic1`, `nic2`) únicamente enrutan tráfico hacia el rango CIDR directo de su propia subred; cualquier destino fuera de esas subredes sale por `eth0` salvo que se configure *Policy-Based Routing* en el SO.

---

## 5. Acceso Privado sin IP Externa

```mermaid
flowchart LR
    VM["🔒 VM Privada<br/>(External IP: None)"]

    PGA["☁️ Private Google Access (PGA)<br/>• Activo a nivel de subred<br/>• Acceso interno a APIs de Google<br/>(Cloud Storage, BigQuery, Pub/Sub)"]
    NAT["🌐 Cloud NAT<br/>• Servicio regional administrado<br/>• Solo tráfico saliente a Internet<br/>• Bloquea conexiones entrantes"]
    IAP["🛡️ Identity-Aware Proxy (IAP)<br/>• Túnel SSH (22) / RDP (3389) vía HTTPS<br/>• Rol: roles/iap.tunnelResourceAccessor<br/>• Firewall desde: 35.235.240.0/20"]

    VM -- "Consumo de APIs GCP" --> PGA
    VM -- "Salida controlada (apt / updates)" --> NAT
    IAP -- "Administración remota Zero Trust" --> VM
```

---

## 6. Interconexión entre VPCs y Redes Híbridas

```mermaid
flowchart TB
    subgraph GCP_Inter["Interconexión dentro de GCP"]
        P1["🔗 VPC Network Peering<br/>• Conecta 2 VPCs (mismo o distinto proyecto/org)<br/>• Tráfico 100% interno (sin salida a internet)<br/>• Exige CIDRs sin solapamiento<br/>• NO es transitivo (A-B y B-C ≠ A-C)"]
        S1["🏢 Shared VPC<br/>• Misma Organización<br/>• 1 Host Project comparte subredes con N Service Projects<br/>• Gestión centralizada de red y firewalls"]
    end

    subgraph Hybrid["Conectividad Híbrida (On-Premises ↔ GCP)"]
        VPN["🔐 Cloud VPN (Sobre Internet)<br/>• Túneles cifrados IPsec<br/>• HA VPN: SLA 99.99% (2 interfaces + Cloud Router BGP)<br/>• Classic VPN: Legado / túnel único"]
        IC["⚡ Cloud Interconnect (Enlace Físico Privado)<br/>• Dedicated: Conexión física directa 10/100 Gbps<br/>• Partner: Vía proveedor certificado (50 Mbps - 50 Gbps)"]
    end
```

### Tabla de Decisión de Conectividad

| Escenario | Solución recomendada |
| :--- | :--- |
| Conectar dos VPCs de distintos proyectos o empresas sin solapamiento de IP | **VPC Network Peering** |
| Centralizar administración de red y seguridad en múltiples proyectos de una misma empresa | **Shared VPC** |
| Conectar centro de datos local a GCP de forma rápida y cifrada sobre internet (SLA 99.99 %) | **HA VPN + Cloud Router (BGP)** |
| Conectar centro de datos local a GCP con alto ancho de banda y baja latencia sin pasar por internet | **Dedicated o Partner Interconnect** |
| Permitir que VMs privadas descarguen actualizaciones de internet sin exponer IPs públicas | **Cloud NAT** |
| Permitir que VMs privadas lean/escriban en Cloud Storage o BigQuery sin IP pública | **Private Google Access (PGA)** |
| Administrar por SSH/RDP VMs sin IP pública aplicando controles de identidad Zero Trust | **Identity-Aware Proxy (IAP)** |

---

## 7. Balanceo de Carga (Cloud Load Balancing)

Google Cloud proporciona balanceo de carga definido por software distribuido globalmente mediante una única dirección **IP Anycast**:

- **Capa 7 (Aplicación — HTTP/HTTPS Load Balancer):**
  - Balanceador global o regional para tráfico web.
  - Soporta terminación TLS/SSL, enrutamiento inteligente por ruta URL o dominio (*Host*), integración con **Cloud CDN** (caché en el borde) y protección WAF/DDoS mediante **Cloud Armor**.
- **Capa 4 (Transporte — TCP/UDP):**
  - **Network Load Balancer (Pass-through):** Regional; reenvía paquetes sin terminar la conexión, preservando la IP origen real del cliente y ofreciendo latencia mínima.
  - **Proxy Network Load Balancer:** Global o regional; termina la conexión TCP/SSL en el borde de Google y establece una nueva conexión hacia los backends.
- **Alcance Externo vs. Interno:** Los balanceadores externos reciben tráfico desde internet; los balanceadores internos (*Internal Load Balancers*) distribuyen tráfico privado entre capas internas dentro de una VPC.

---

## 8. DNS, Seguridad Perimetral y Observabilidad

- **DNS Interno de VPC:** Resuelve automáticamente nombres de máquinas virtuales dentro de la misma VPC usando el formato `[NOMBRE_VM].[ZONA].c.[PROJECT_ID].internal` (o mediante nombre corto dentro de la misma zona).
- **Cloud DNS:** Servicio DNS administrado con **100 % de SLA**:
  - **Zonas Públicas:** Resuelven dominios accesibles desde internet.
  - **Zonas Privadas:** Resuelven nombres internos personalizados únicamente dentro de las VPCs autorizadas, permitiendo *DNS Forwarding* hacia servidores on-premises.
- **Cloud Armor:** Firewall de aplicaciones web (WAF) y mitigación DDoS acoplado a los **HTTP(S) Load Balancers** (filtrado geográfico, listas de IPs, reglas OWASP Top 10 y *rate limiting*).
- **VPC Service Controls:** Crea perímetros de seguridad alrededor de servicios administrados (BigQuery, Cloud Storage) para prevenir la exfiltración de datos incluso ante credenciales comprometidas.
- **Observabilidad y Diagnóstico:**
  - **VPC Flow Logs:** Captura muestras de flujos TCP/UDP a nivel de subred y las envía a Cloud Logging para auditoría y análisis de tráfico.
  - **Network Intelligence Center:** Agrupa herramientas de diagnóstico como **Connectivity Tests** (simula rutas de paquetes paso a paso sin enviar tráfico real) y **Firewall Insights** (detecta reglas sin uso o sombreadas).