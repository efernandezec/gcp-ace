https://www.skills.google/course_templates/637/labs/592543

# Guía Completa y Unificada: Cloud IAM en Google Cloud (GSP064 - 100% CLI + Consola)

Esta guía consolida los conceptos fundamentales de **Google Cloud Identity and Access Management (IAM)**, el flujo completo del laboratorio GSP064 tanto por **Consola Web** como por **Línea de Comandos (`gcloud`)**, y la solución de errores comunes.

---

## 1. Fundamentos Conceptuales de Cloud IAM

* **El Modelo de IAM (Quién + Qué + Dónde):** Toda política IAM (*Policy Binding*) se compone de:
  1. **Principal (Quién):** Cuenta de usuario (`user@dominio.com`), Service Account, Google Group o `allUsers`.
  2. **Role (Qué):** Colección de permisos atómicos agrupados (ej. `roles/storage.objectViewer`).
  3. **Resource (Dónde):** Nivel de la jerarquía (Organización $\rightarrow$ Carpeta $\rightarrow$ Proyecto $\rightarrow$ Recurso específico). Las políticas se **heredan** hacia abajo.
* **Tipos de Roles:**
  * **Basic Roles (antes *Primitive*):** Roles amplios a nivel de proyecto (`Browser`, `Viewer`, `Editor`, `Owner`). No siguen el principio de mínimo privilegio (*Least Privilege*).
  * **Predefined Roles:** Roles granulares por servicio mantenidos por Google (ej. `roles/storage.objectViewer`).
  * **Custom Roles:** Roles creados a medida combinando permisos específicos.
* **Plano de Control (UI) vs. Plano de Datos (API/CLI):** Sin el rol `roles/viewer` en el proyecto, un usuario no puede navegar el proyecto ni listar buckets en la Consola Web (`resourcemanager.projects.get`). Sin embargo, si tiene un rol granular de servicio (como `roles/storage.objectViewer`), puede acceder directamente a los objetos por **CLI (`gcloud`)** usando la URI exacta (`gs://<bucket>`).
* **Consistencia Eventual:** Los cambios IAM tardan hasta **80 segundos** en propagarse globalmente.

---

## 2. Jerarquía de Roles Básicos (Basic Roles)

| Rol | ID Técnico | Alcance y Permisos Principales |
| :--- | :--- | :--- |
| **Browser** | `roles/browser` | Solo lectura de la jerarquía del proyecto. **No** permite ver recursos internos (buckets, VMs). |
| **Viewer** | `roles/viewer` | Permisos de Browser + lectura de estado/datos de todos los recursos existentes sin modificarlos. |
| **Editor** | `roles/editor` | Permisos de Viewer + crear, modificar y eliminar recursos dentro del proyecto (sin gestionar IAM ni facturación). |
| **Owner** | `roles/owner` | Permisos de Editor + gestionar roles/permisos IAM (`resourcemanager.projects.setIamPolicy`) y facturación (*Billing*). |

---

## 3. Flujo Completo del Laboratorio por CLI (`gcloud`)

### Configuración Inicial (Ejecutar como `Username 1` - Owner)
```bash
# Verificar que estás autenticado como Username 1 (Owner)
gcloud auth list

# Exportar variables del proyecto, bucket único y correo del segundo usuario
export PROJECT_ID=$(gcloud config get-value project)
export BUCKET_NAME="${PROJECT_ID}-iam-test"
export USER_2="student-xx@qwiklabs.net"   # Reemplazar con el email de Username 2
```

### Task 1: Inspeccionar Políticas IAM Iniciales
```bash
# Ver los roles asignados actualmente a Username 1 (owner) y Username 2 (viewer)
gcloud projects get-iam-policy $PROJECT_ID

# Inspeccionar los permisos atómicos que incluye el rol Viewer
gcloud iam roles describe roles/viewer
```

### Task 2: Crear Bucket Multi-regional y Subir `sample.txt`
```bash
# Crear un bucket Multi-region (ej. US) con prevención de acceso público activa
gcloud storage buckets create gs://$BUCKET_NAME \
  --location=US \
  --public-access-prevention

# Crear el archivo local sample.txt
echo "Prueba de permisos Cloud IAM - GSP064" > sample.txt

# Subir sample.txt al bucket
gcloud storage cp sample.txt gs://$BUCKET_NAME/

# Verificar que el archivo esté en el bucket y limpiar el archivo local
gcloud storage ls gs://$BUCKET_NAME
rm sample.txt
```

### Task 3: Revocar Acceso de Proyecto (`Viewer`) a `Username 2`
```bash
# Quitar el rol roles/viewer a Username 2 a nivel de proyecto
gcloud projects remove-iam-policy-binding $PROJECT_ID \
  --member="user:$USER_2" \
  --role="roles/viewer"

# Esperar ~80 segundos para que se propague la revocación IAM
sleep 80
```
*(Si en este punto cambias a la sesión de **Username 2** e intentas ejecutar `gcloud storage ls gs://$BUCKET_NAME`, recibirás un error `AccessDeniedException` o `403 Caller does not have storage.objects.list access`).*

### Task 4: Otorgar Permiso Granular (`Storage Object Viewer`) y Verificar
```bash
# Desde Username 1: asignar únicamente roles/storage.objectViewer a Username 2
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="user:$USER_2" \
  --role="roles/storage.objectViewer"

# (Opcional) Alternativa aún más restrictiva: asignar el rol SOLO sobre ese bucket específico
# gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME \
#   --member="user:$USER_2" \
#   --role="roles/storage.objectViewer"
```

**Verificación en la sesión de `Username 2` (Cloud Shell de la Ventana Incógnito 2):**
```bash
# Listar el contenido del bucket directamente por URI (funciona sin tener acceso al proyecto en UI)
gcloud storage ls gs://<YOUR_BUCKET_NAME>

# Leer el contenido del objeto para confirmar permisos de lectura
gcloud storage cat gs://<YOUR_BUCKET_NAME>/sample.txt
```

---

## 4. Equivalencia Rápida: Consola Web vs. CLI

| Operación | Consola Web (UI) | Comando CLI (`gcloud`) |
| :--- | :--- | :--- |
| **Ver políticas IAM** | *IAM & Admin > IAM* | `gcloud projects get-iam-policy $PROJECT_ID` |
| **Crear bucket Multi-region** | *Cloud Storage > Buckets > Create* | `gcloud storage buckets create gs://$BUCKET_NAME --location=US` |
| **Subir archivo** | *Upload files > Rename a `sample.txt`* | `gcloud storage cp sample.txt gs://$BUCKET_NAME/` |
| **Revocar rol Viewer** | *IAM > Edit principal (lápiz) > Papelera > Save* | `gcloud projects remove-iam-policy-binding $PROJECT_ID --member="user:$USER_2" --role="roles/viewer"` |
| **Asignar rol granular** | *IAM > Grant access > `Storage Object Viewer`* | `gcloud projects add-iam-policy-binding $PROJECT_ID --member="user:$USER_2" --role="roles/storage.objectViewer"` |
| **Verificar lectura** | *No visible en UI sin rol Viewer de proyecto* | `gcloud storage ls gs://$BUCKET_NAME` |

---

## 5. Solución de Errores Comunes (Troubleshooting)

1. **`Duplicate principals are not allowed` / Etiquetas basura en New principals**
   * **Causa:** Al copiar el correo desde el panel del laboratorio, se arrastró texto adicional o se pegó dos veces el email, generando múltiples etiquetas inválidas.
   * **Solución:** Haz clic en la `x` de todas las etiquetas dentro de **New principals** hasta dejar el campo vacío, pega únicamente el correo una sola vez y presiona `Enter`.

2. **`AccessDeniedException` en Cloud Shell o permisos aún activos tras revocarlos**
   * **Causa:** Latencia de propagación de políticas IAM (hasta 80 segundos) o cruce de sesiones de usuario en pestañas no aisladas.
   * **Solución:** Espera 1–2 minutos, verifica qué cuenta tiene activa Cloud Shell con `gcloud auth list` y vuelve a ejecutar `gcloud storage ls gs://<YOUR_BUCKET_NAME>`.