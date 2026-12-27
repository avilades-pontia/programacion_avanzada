# Guía para la Entrega: CI/CD con GitHub Actions

---

## 🧪 **Parte 1: Integración Continua (CI)**

### ✅ **Preparación del Repositorio**

1. **Clonar el repositorio de ejemplo**
   - Clona el repo: https://github.com/joseagcv/pontia-mlops-tutorial
   - Copia **todos los archivos **EXCEPTO** el directorio `.git`** a tu repositorio vacío.
   - Sube los archivos al repositorio nuevo en la rama `main`.

2. **Configurar `.gitignore`**
   - Añade las siguientes líneas al archivo `.gitignore`:
     ```
     /model/
     /data/
     /venv/
     ```

3. **Instalar dependencias**
   - Asegúrate de tener un `requirements.txt` en el repositorio.
   - Si usas un entorno virtual, ignóralo en `.gitignore`.

4. **Configurar variables de entorno**
   - Modifica el código para usar `os.environ.get("MLFLOW_URL")` en lugar de valores hardcodeados.

5. **Ejecutar servidor local de MLflow**
   ```bash
   docker run -d --name mlflow -p 5000:5000 ghcr.io/mlflow/mlflow:v3.7.0 mlflow server --host 0.0.0.0 --port 5000
   ```
   - Verifica que el servidor esté funcionando en `http://localhost:5000`.

6. **Prueba el código localmente**
   - Ejecuta el script principal y asegúrate de que no haya errores.

---

### 📦 **Workflow de Build**

1. **Crear la carpeta de workflows**
   - En la raíz del repositorio, crea la carpeta:
     ```
     .github/workflows/
     ```

2. **Copiar y configurar `build.yml`**
   - Copia el archivo `build.yml` a la carpeta `.github/workflows/`.
   - Modifica la versión de Python a **3.12**.
   - Asegúrate de que `pip install` esté actualizado.
   - Añade un **task para descargar datos** (ejemplo basado en `download-data.yml`):
     ```yaml
     - name: Descargar datos
       run: |
         curl -o data/adult.csv https://example.com/data/adult.csv
     ```

3. **Subir artefactos a GitHub Artifactory**
   - Añade el paso:
     ```yaml
     - name: Subir artefactos
       uses: actions/upload-artifact@v4
       with:
         name: modelo
         path: model/
     ```

---

### 🔐 **Configurar Entorno en GitHub**

1. **Crear el entorno "Staging"**
   - Ve a **Settings > Secrets and variables > Environments**.
   - Crea un entorno llamado **Staging** con:
     - **Secrets**:
       - `AZURE_TENANT_ID`
       - `AZURE_CLIENT_ID`
       - `AZURE_CLIENT_SECRET`
     - **Variables de entorno**:
       - `MLFLOW_URL` (ejemplo: `http://localhost:5000`)
       - `EXPERIMENT_NAME`: `vuestronombre-adult-income`

2. **Copiar `integration.yml`**
   - Copia el archivo `integration.yml` a la carpeta `.github/workflows/`.
   - Cambia la versión de Python a **3.12**.
   - Añade `if: always()` al último paso para evitar que falle si no hay modelos entrenados.

---

### 🛡️ **Configurar Reglas del Repositorio**

1. **Añadir reglas a la rama `main`**
   - Ve a **Settings > Branches > Add rule**.
   - Añade:
     - **Restrict deletions** (bloquear eliminaciones)
     - **Block force pushes** (bloquear push forzados)
     - **Require status checks to pass** (requerir que las pipelines pasen)
     - **Require branches to be up to date before merging** (requerir actualización de ramas)

2. **Probar las reglas**
   - Elimina `if: always()` en `integration.yml` y intenta hacer un merge.
   - Verifica que el merge está bloqueado.
   - Reintroduce `if: always()` y confirma que el workflow funciona.

---

## 🚀 **Parte 2: Despliegue Continuo (CD)**

### 📦 **Preparación para Despliegue**

1. **Copiar la carpeta `deployment`**
   - Copia la carpeta `deployment` del repo de recursos a tu repositorio.

2. **Limpiar la imagen de Docker**
   - Edita el `Dockerfile` para optimizar la imagen (ejemplo):
     ```Dockerfile
     FROM python:3.12-slim
     RUN apt-get update && apt-get install -y --no-install-recommends \
         build-essential \
         && rm -rf /var/lib/apt/lists/*
     ```

3. **Crear un repo privado en Docker Hub**
   - Ve a [Docker Hub](https://hub.docker.com) y crea un repo privado.
   - Asegúrate de tener permisos de escritura.

---

### 🔑 **Configurar Secrets y Variables en GitHub**

1. **Crear secrets y variables en GitHub**
   - Ve a **Settings > Secrets and variables > Secrets**.
   - Añade:
     - **Secrets**:
       - `DOCKERHUB_TOKEN` (token de acceso a Docker Hub)
       - `DOCKERHUB_USERNAME`
       - `AZURE_SUBSCRIPTION_ID`
     - **Variables**:
       - `DOCKERHUB_REPO` (nombre del repo en Docker Hub)
       - `CONTAINER_APP` (nombre de la app en Azure)
       - `AZURE_RESOURCE_GROUP`
       - `IMAGE_NAME` (nombre de la imagen Docker)

---

### 🛠️ **Configurar el Workflow de Despliegue**

1. **Copiar `deploy.yml`**
   - Copia el archivo `deploy.yml` a la carpeta `.github/workflows/`.
   - Asegúrate de que:
     - La imagen se construya con `docker build`.
     - Se suba a Docker Hub:
       ```yaml
       - name: Push to Docker Hub
         uses: docker/hub@v2
         with:
           username: ${{ secrets.DOCKERHUB_USERNAME }}
           password: ${{ secrets.DOCKERHUB_TOKEN }}
           repository: ${{ secrets.DOCKERHUB_REPO }}
           image: ${{ secrets.IMAGE_NAME }}
       ```

2. **Crear un pull request**
   - Realiza un PR para activar el workflow.
   - Verifica que:
     - La imagen se construya.
     - Se suba a Docker Hub.
     - El despliegue en Azure funcione (si está configurado).

---

## ✅ **Entrega Final**

- Asegúrate de que:
  - Todos los workflows (build, integration, deploy) se ejecuten correctamente.
  - Las reglas del repositorio estén activas.
  - La imagen de Docker se suba a Docker Hub.
  - El repo esté configurado con variables de entorno y secrets.

---

**Nota:** Si tienes dudas sobre algún paso, revisa los recursos de CI/CD en el repo original. ¡Buena suerte! 🚀