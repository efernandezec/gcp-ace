https://www.skills.google/course_templates/637/labs/592544

# Guía Completa y Unificada: Cloud Monitoring y Cloud Logging en Compute Engine (GSP089 - 100% CLI + Consola)

Esta guía consolida los conceptos fundamentales de **Google Cloud Observability (Cloud Monitoring + Cloud Logging)**, el flujo completo del laboratorio **GSP089** (*Cloud Monitoring: Qwik Start*) tanto por **Consola Web** como por **Línea de Comandos (`gcloud`)**, y la solución de errores comunes para la certificación **Associate Cloud Engineer (ACE)**.

---

## 1. Fundamentos Conceptuales de Cloud Monitoring y Cloud Logging

- **Metrics Scope (Ámbito de Métricas):** Contenedor lógico que define qué proyectos monitoriza un espacio de trabajo. Al abrir *Monitoring* por primera vez en un proyecto, se inicializa automáticamente un *Metrics Scope* gratuito vinculado a ese proyecto anfitrión (*scoping project*).
- **Google Cloud Ops Agent:** Agente unificado y recomendado por Google para instancias de Compute Engine. Reemplaza a los antiguos agentes separados (*Monitoring Agent* y *Logging Agent*), recolectando tanto telemetría de sistema/aplicaciones (CPU, memoria, red, disco) hacia **Cloud Monitoring** como registros del sistema (`syslog`) hacia **Cloud Logging**.
- **Métricas Nativas vs. Métricas del Agente:**
  - `compute.googleapis.com/...`: Métricas visibles desde el hipervisor externo (CPU física, paquetes recibidos en red) sin instalar nada en el SO.
  - `agent.googleapis.com/...`: Métricas internas del sistema operativo (memoria real utilizada, tráfico detallado por interfaz) que requieren el **Ops Agent** activo.
- **Uptime Checks vs. Alerting Policies:**
  - **Uptime Checks:** Pruebas sintéticas periódicas desde múltiples ubicaciones globales para verificar disponibilidad externa mediante HTTP, HTTPS o TCP.
  - **Alerting Policies:** Reglas evaluadas sobre series temporales de métricas (*Threshold*, *Absence*, *Forecast*) que disparan incidentes y envían notificaciones a **Notification Channels** (Email, Slack, Pub/Sub, SMS, Webhook).

---

## 2. Arquitectura de Observabilidad en Compute Engine

| Componente | Servicio GCP | Prefijo de Métrica / Recurso | Propósito Principal |
| :--- | :--- | :--- | :--- |
| **Hipervisor VM** | Cloud Monitoring | `compute.googleapis.com/instance/...` | Métricas de infraestructura externa (CPU load, paquetes de red). |
| **Ops Agent** | Monitoring + Logging | `agent.googleapis.com/...` | Métricas internas del SO y envío automático de logs (`syslog`). |
| **Uptime Check** | Cloud Monitoring | `monitoring.googleapis.com/uptime_check/...` | Sondeo externo HTTP/HTTPS/TCP para validar disponibilidad de endpoint. |
| **Audit / System Logs** | Cloud Logging | `gce_instance` (`resource.type`) | Registro de eventos del ciclo de vida de la VM (`stop`, `start`) y logs del SO. |

---

## 3. Flujo Completo del Laboratorio por CLI (`gcloud`)

### Configuración Inicial (Variables de Entorno)
```bash
# Verificar autenticación y proyecto activo
gcloud auth list

# Exportar variables del laboratorio (ajustar ZONE y EMAIL según corresponda)
export PROJECT_ID=$(gcloud config get-value project)
export ZONE="us-central1-a"          # Reemplazar por <ZONE> asignada en el lab
export REGION="${ZONE%-*}"
export VM_NAME="lamp-1-vm"
export PERSONAL_EMAIL="tu-correo@ejemplo.com"
```

### Task 1 y 2: Crear VM `lamp-1-vm`, Instalar Apache2 + PHP y Ops Agent
```bash
# Crear la instancia e2-medium con etiqueta http-server (permite tráfico HTTP en puerto 80)
gcloud compute instances create $VM_NAME \
  --zone=$ZONE \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --tags=http-server

# Asegurar regla de firewall para tráfico HTTP entrante (equivalente al checkbox Allow HTTP traffic)
gcloud compute firewall-rules create default-allow-http \
  --allow=tcp:80 \
  --target-tags=http-server \
  --source-ranges=0.0.0.0/0 2>/dev/null || true

# Obtener la IP externa de la VM
export VM_EXTERNAL_IP=$(gcloud compute instances describe $VM_NAME \
  --zone=$ZONE \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
echo "External IP: $VM_EXTERNAL_IP"

# Instalar Apache2, PHP y el Google Cloud Ops Agent vía SSH remoto
gcloud compute ssh $VM_NAME --zone=$ZONE --command="
  sudo apt-get update && \
  sudo apt-get install -y apache2 php && \
  sudo service apache2 restart && \
  curl -sSO [https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh](https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh) && \
  sudo bash add-google-cloud-ops-agent-repo.sh --also-install && \
  sudo systemctl status google-cloud-ops-agent'*' --no-pager
"

# Verificar respuesta HTTP 200 de Apache2 desde Cloud Shell
curl -I http://$VM_EXTERNAL_IP
```

### Task 3: Crear Uptime Check HTTP (`Lamp Uptime Check`)
```bash
# Crear el Uptime Check apuntando a la IP externa de lamp-1-vm cada 1 minuto
gcloud monitoring uptime create "Lamp Uptime Check" \
  --resource-type=uptime-url \
  --hostname=$VM_EXTERNAL_IP \
  --protocol=http \
  --path="/" \
  --period=1 \
  --timeout=10

# Listar Uptime Checks para obtener su ID y confirmar creación
gcloud monitoring uptime list-configs
```

### Task 4: Crear Canal de Notificación (Email) y Política de Alerta (`Inbound Traffic Alert`)
```bash
# 1. Crear el canal de notificación por correo electrónico y capturar su ID
export CHANNEL_ID=$(gcloud beta monitoring channels create \
  --display-name="Alerta Email Personal" \
  --type=email \
  --channel-labels=email_address=$PERSONAL_EMAIL \
  --format="value(name)")
echo "Channel ID: $CHANNEL_ID"

# 2. Definir la política de alerta en JSON (métrica [agent.googleapis.com/interface/traffic](https://agent.googleapis.com/interface/traffic) > 500)
cat << EOF > alert-policy.json
{
  "displayName": "Inbound Traffic Alert",
  "documentation": {
    "content": "El tráfico de red en la interfaz de lamp-1-vm superó el umbral de 500.",
    "mimeType": "text/markdown"
  },
  "conditions": [
    {
      "displayName": "VM Instance - Network traffic",
      "conditionThreshold": {
        "filter": "resource.type = \"gce_instance\" AND metric.type = \"[agent.googleapis.com/interface/traffic](https://agent.googleapis.com/interface/traffic)\"",
        "aggregations": [
          {
            "alignmentPeriod": "60s",
            "perSeriesAligner": "ALIGN_RATE"
          }
        ],
        "comparison": "COMPARISON_GT",
        "thresholdValue": 500,
        "duration": "60s",
        "trigger": {
          "count": 1
        }
      }
    }
  ],
  "combiner": "OR",
  "enabled": true,
  "notificationChannels": [
    "$CHANNEL_ID"
  ]
}
EOF

# 3. Crear la política de alerta en Cloud Monitoring
gcloud alpha monitoring policies create --policy-from-file=alert-policy.json
rm alert-policy.json
```

### Task 5: Crear Dashboard Personalizado con Gráficos (`CPU Load` y `Received Packets`)
```bash
# Definir el Dashboard en JSON con los dos widgets de línea solicitados
cat << 'EOF' > dashboard.json
{
  "displayName": "Cloud Monitoring LAMP Qwik Start Dashboard",
  "gridLayout": {
    "columns": "2",
    "widgets": [
      {
        "title": "CPU Load",
        "xyChart": {
          "dataSets": [
            {
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "resource.type = \"gce_instance\" AND metric.type = \"[compute.googleapis.com/instance/cpu/utilization](https://compute.googleapis.com/instance/cpu/utilization)\"",
                  "aggregation": {
                    "alignmentPeriod": "60s",
                    "perSeriesAligner": "ALIGN_MEAN"
                  }
                }
              },
              "plotType": "LINE"
            }
          ]
        }
      },
      {
        "title": "Received Packets",
        "xyChart": {
          "dataSets": [
            {
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "resource.type = \"gce_instance\" AND metric.type = \"[compute.googleapis.com/instance/network/received_packets_count](https://compute.googleapis.com/instance/network/received_packets_count)\"",
                  "aggregation": {
                    "alignmentPeriod": "60s",
                    "perSeriesAligner": "ALIGN_RATE"
                  }
                }
              },
              "plotType": "LINE"
            }
          ]
        }
      }
    ]
  }
}
EOF

# Crear el Dashboard en Cloud Monitoring
gcloud monitoring dashboards create --config-from-file=dashboard.json
rm dashboard.json
```

### Task 6 y 7: Inspeccionar Logs, Reiniciar VM y Verificar Incidentes
```bash
# Consultar los logs recientes de la instancia lamp-1-vm en Cloud Logging
gcloud logging read "resource.type=\"gce_instance\"" \
  --limit=10 \
  --format="table(timestamp, logName, protoPayload.methodName, textPayload)"

# Detener y volver a iniciar la VM para generar eventos de auditoría y disparar el Uptime Check
gcloud compute instances stop $VM_NAME --zone=$ZONE
gcloud compute instances start $VM_NAME --zone=$ZONE

# Limpieza recomendada al finalizar el lab: eliminar canal de email para evitar correos residuales
gcloud beta monitoring channels delete $CHANNEL_ID --quiet
```

---

## 4. Equivalencia Rápida: Consola Web vs. CLI

| Operación | Consola Web (UI) | Comando CLI (`gcloud`) |
| :--- | :--- | :--- |
| **Crear VM con HTTP** | *Compute Engine > Create instance > Allow HTTP traffic* | `gcloud compute instances create lamp-1-vm --tags=http-server` |
| **Instalar Ops Agent** | *SSH en VM > Ejecutar script `add-google-cloud-ops-agent-repo.sh`* | `gcloud compute ssh lamp-1-vm --command="sudo bash add-google-cloud-ops-agent-repo.sh --also-install"` |
| **Crear Uptime Check** | *Monitoring > Uptime checks > Create Uptime Check* | `gcloud monitoring uptime create "Lamp Uptime Check" --hostname=$VM_EXTERNAL_IP` |
| **Crear Canal Email** | *Monitoring > Alerting > Edit notification channels* | `gcloud beta monitoring channels create --type=email --channel-labels=email_address=...` |
| **Crear Alerta** | *Monitoring > Alerting > +Create Policy* | `gcloud alpha monitoring policies create --policy-from-file=alert-policy.json` |
| **Crear Dashboard** | *Monitoring > Dashboards > +Create Custom Dashboard* | `gcloud monitoring dashboards create --config-from-file=dashboard.json` |
| **Ver Logs de VM** | *Logging > Logs Explorer > Resource: VM Instance* | `gcloud logging read 'resource.type="gce_instance"' --limit=10` |

---

## 5. Solución de Errores Comunes (Troubleshooting)

1. **La métrica `Network traffic (agent.googleapis.com/interface/traffic)` no aparece en el selector**
   - **Causa:** El **Ops Agent** aún no ha enviado su primer lote de métricas hacia Cloud Monitoring, o la opción **Active** sigue marcada en el filtro de métricas.
   - **Solución:** Desmarca la casilla **Active** en el desplegable *Select a metric*, espera 1–2 minutos tras instalar el Ops Agent y verifica en la VM que los subservicios `google-cloud-ops-agent-fluent-bit` y `google-cloud-ops-agent-opentelemetry-collector` estén `active (running)` mediante `sudo systemctl status google-cloud-ops-agent"*"`.

2. **La IP externa de `lamp-1-vm` abre `https://` por error o muestra `ERR_CONNECTION_REFUSED`**
   - **Causa:** Los navegadores modernos intentan forzar `HTTPS` (puerto 443), mientras que Apache2 y la regla de firewall del laboratorio solo escuchan en `HTTP` (puerto 80).
   - **Solución:** Asegúrate de escribir explícitamente `http://<EXTERNAL_IP>` en la barra de direcciones (sin la `s` en `http`) y verifica que la instancia tenga el tag `http-server` asociado.

3. **El `Uptime Check` aparece en rojo tras reiniciar la VM en el Task 6**
   - **Causa:** Al detener e iniciar `lamp-1-vm`, los nodos globales de sondeo de Google detectaron la caída y tardan entre 3 y 5 minutos en volver a marcar las regiones en verde.
   - **Solución:** Espera unos minutos y recarga la vista de *Uptime checks* en la consola; el estado cambiará automáticamente a *Active* sin necesidad de recrear la comprobación.