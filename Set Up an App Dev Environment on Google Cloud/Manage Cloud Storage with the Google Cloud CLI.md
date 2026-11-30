https://www.skills.google/course_templates/637/labs/592542

# Guía Completa y Unificada: Cloud Storage en Google Cloud (Consola + CLI)

Esta guía consolida los conceptos fundamentales de arquitectura de **Google Cloud Storage**, los flujos operativos tanto en la **Consola Web (GSP073)** como en la **Línea de Comandos (GSP074)**, y la resolución de errores comunes encontrados durante la práctica.

---

## 1. Fundamentos Conceptuales de Cloud Storage

* **Modelo Key-Value Store (KVS) para Blobs:** Un bucket funciona como un almacén distribuido clave-valor optimizado para objetos inmutables de hasta 5 TB (en lugar de registros pequeños de sub-milisegundo como Redis).
  * **Namespace:** El bucket (`gs://nombre-bucket`).
  * **Key:** El nombre completo del objeto, incluyendo prefijos que simulan carpetas (`image-folder/ada.jpg`).
  * **Value:** Los bytes del archivo más sus metadatos (`Content-Type`, tamaño, hashes).
* **Espacio de nombres global vs. local:** Los nombres de los **buckets** son únicos a nivel mundial en todo Google Cloud (`storage.googleapis.com/<bucket>`). Los nombres de los **objetos** solo deben ser únicos dentro de su propio buckdet.
* **La ilusión de las carpetas:** Cloud Storage tiene una estructura **plana** (*flat namespace*). Las carpetas no existen físicamente; cuando creas `folder1/folder2/archivo.png`, el sistema guarda un único objeto cuya clave es esa cadena completa, y la consola usa `/` como delimitador visual.
* **Control de acceso (Uniform vs. Fine-grained):**
  * **Uniform (IAM):** Centraliza permisos a nivel de bucket mediante roles IAM (ej. `roles/storage.objectViewer` para `allUsers`). Requiere desactivar *Enforce public access prevention*.
  * **Fine-grained (ACLs):** Permite permisos granulares por objeto individual mediante listas de control de acceso (ej. `--add-acl-grant=entity=allUsers,role=READER`).
* **Esquema `gs://`:** URI estándar de Google Cloud Storage para referenciar buckets y objetos desde `gcloud` y los SDKs.

---

## 2. Reglas de Nomenclatura de Buckets

* Longitud de **3 a 63 caracteres** (hasta 222 si contiene puntos, máximo 63 por segmento).
* Solo letras minúsculas, números, guiones (`-`), guiones bajos (`_`) y puntos (`.`).
* Debe empezar y terminar con letra o número.
* No puede tener formato de dirección IP (ej. `192.168.5.4`).
* No puede iniciar con `goog` ni contener `google` o variaciones similares.
* No incluir información sensible (el namespace es globalmente visible).

---

## 3. Flujo Completo en Cloud Shell / CLI (Lab GSP074)

### Configuración Inicial
```bash
# Verificar sesión activa y proyecto
gcloud auth list
gcloud config list project

# Configurar región y exportar el Project ID como nombre de bucket
gcloud config set compute/region <REGION>
export BUCKET_NAME=$(gcloud config get-value project)
```

### Task 1: Crear un Bucket
```bash
# Crea el bucket con clase Standard y configuración regional por defecto
gcloud storage buckets create gs://$BUCKET_NAME
```

### Task 2: Descargar y Subir un Objeto
```bash
# Descargar imagen de prueba siguiendo redirecciones (-L)
curl -L "[https://upload.wikimedia.org/wikipedia/commons/thumb/a/a4/Ada_Lovelace_portrait.jpg/800px-Ada_Lovelace_portrait.jpg](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a4/Ada_Lovelace_portrait.jpg/800px-Ada_Lovelace_portrait.jpg)" --output ada.jpg

# Verificar que el archivo descargado sea una imagen real y no un HTML de error
file ada.jpg

# Subir el objeto al bucket
gcloud storage cp ada.jpg gs://$BUCKET_NAME

# Limpiar copia local
rm ada.jpg
```

### Task 3: Descargar un Objeto desde el Bucket
```bash
# Descargar al directorio actual (.)
gcloud storage cp -r gs://$BUCKET_NAME/ada.jpg .
```

### Task 4: Simular Carpetas (Prefijos)
```bash
# Copiar el objeto bajo el prefijo image-folder/
gcloud storage cp gs://$BUCKET_NAME/ada.jpg gs://$BUCKET_NAME/image-folder/
```

### Task 5 y 6: Listar Objetos y Metadatos
```bash
# Listar contenido de primer nivel del bucket
gcloud storage ls gs://$BUCKET_NAME

# Listar detalles (tamaño en bytes, fecha de creación y URI)
gcloud storage ls -l gs://$BUCKET_NAME/ada.jpg

# Inspeccionar metadatos completos del objeto
gcloud storage objects describe gs://$BUCKET_NAME/ada.jpg
```

### Task 7: Hacer un Objeto Público y Obtener su URL
```bash
# Otorgar lectura pública mediante ACL a nivel de objeto
gcloud storage objects update gs://$BUCKET_NAME/ada.jpg --add-acl-grant=entity=allUsers,role=READER

# Generar la URL pública estándar
echo "[https://storage.googleapis.com/$BUCKET_NAME/ada.jpg](https://storage.googleapis.com/$BUCKET_NAME/ada.jpg)"

# Listar todas las URLs públicas de los objetos en el bucket
gcloud storage ls gs://$BUCKET_NAME/** | sed 's|gs://|[https://storage.googleapis.com/](https://storage.googleapis.com/)|'
```

### Task 8: Revocar Acceso Público y Eliminar Recursos
```bash
# Revocar permiso público a allUsers
gcloud storage objects update gs://$BUCKET_NAME/ada.jpg --remove-acl-grant=allUsers

# Eliminar el objeto de la raíz (conservará la copia dentro de image-folder/)
gcloud storage rm gs://$BUCKET_NAME/ada.jpg

# Eliminar el bucket completo y todo su contenido recursivamente (opcional)
gcloud storage rm -r gs://$BUCKET_NAME
```

---

## 4. Equivalencia Rápida: Consola Web vs. CLI

| Operación | Consola Web (UI) | Comando CLI (`gcloud storage`) |
| :--- | :--- | :--- |
| **Crear bucket** | *Cloud Storage > Buckets > + Create* | `gcloud storage buckets create gs://$BUCKET_NAME` |
| **Subir archivo** | *Objects > Upload > Upload files* | `gcloud storage cp <archivo> gs://$BUCKET_NAME` |
| **Crear carpeta** | *Objects > Create folder* | `gcloud storage cp <origen> gs://$BUCKET_NAME/<carpeta>/` |
| **Hacer público (IAM)** | *Permissions > Grant access > `allUsers` > Storage Object Viewer* | `gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME --member=allUsers --role=roles/storage.objectViewer` |
| **Hacer público (ACL)** | *Edit access > Add entry > Public / allUsers / Reader* | `gcloud storage objects update gs://$BUCKET_NAME/<obj> --add-acl-grant=entity=allUsers,role=READER` |
| **Eliminar objeto** | Seleccionar objeto > *Delete* | `gcloud storage rm gs://$BUCKET_NAME/<obj>` |

---

## 5. Solución de Errores Comunes (Troubleshooting)

1. **`Principals allUsers and allAuthenticatedUsers cannot be added since public access prevention is enforced`**
   * **Causa:** El bucket tiene activa la protección de prevención de acceso público.
   * **Solución (Consola):** Ve a la pestaña **Permissions** del bucket > haz clic en **Remove public access prevention** > confirma escribiendo `confirm` > vuelve a agregar `allUsers`.
   * **Solución (CLI):**
     ```bash
     gcloud storage buckets update gs://$BUCKET_NAME --no-public-access-prevention
     ```

2. **`The image "..." cannot be displayed because it contains errors`**
   * **Causa:** Los permisos públicos funcionan, pero el archivo subido está vacío o contiene texto/HTML (por ejemplo, cuando `curl` descargó una página de error o redirección HTTP sin `-L`).
   * **Solución:** Verifica localmente con `file ada.jpg`, descarga la imagen usando `curl -L` y vuelve a subirla especificando el MIME type correcto:
     ```bash
     gcloud storage cp ada.jpg gs://$BUCKET_NAME/ada.jpg --content-type="image/jpeg"
     ```
export BUCKET_NAME=$(gcloud config get-value project)

