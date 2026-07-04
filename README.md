# Tienda de Perritos - Frontend App (AWS EKS & CI/CD)

Este repositorio contiene la capa de presentación (Frontend) de la aplicación **Tienda de Perritos** construida para la empresa Innovatech Chile. Se basa en una interfaz estática optimizada y servida a través de **Nginx** dentro de un contenedor Docker, orquestada en **Amazon EKS** y automatizada mediante **GitHub Actions**.

---

## 📋 ¿Qué hace el proyecto?
Representa la interfaz de usuario de la tienda web de mascotas. Permite a los usuarios visualizar los perritos disponibles en stock, agregarlos e interactuar con el sistema de inventario consumiendo de forma asíncrona la API del Backend.

---

## ⚙️ Variables de Entorno Utilizadas
El frontend utiliza una variable de entorno para saber a qué dirección IP/DNS debe enviar las peticiones de la API:

*   `VITE_API_URL` (o variable interna del cliente): Dirección DNS del Application Load Balancer (ALB) de AWS o la IP pública del servicio del backend.
    *   *Ejemplo en producción:* `http://abd56b016907748009469b5a641b5b8b-1810810660.us-east-1.elb.amazonaws.com`

---

## 🔌 Comunicación Frontend ➔ Backend
La comunicación ocurre en el lado del cliente (navegador web del usuario).
1. Cuando el usuario accede a la URL pública del frontend (`LoadBalancer` de Kubernetes), el navegador descarga el código estático (HTML/JS).
2. El código JS realiza llamadas HTTP de tipo `GET`, `POST`, `DELETE` hacia la dirección configurada en la variable de entorno que apunta al backend.
3. El Security Group del clúster de EKS permite el ingreso de peticiones por el puerto `3001` (Backend) provenientes únicamente del balanceador de carga público, garantizando seguridad perimetral.

---

## 🛠️ Cómo se ejecuta localmente
Para levantar el frontend de forma local:

1.  **Construir la imagen de Docker:**
    ```bash
    docker build -t tienda-frontend:local .
    ```
2.  **Correr el contenedor:**
    ```bash
    docker run -d -p 80:80 --name frontend-app tienda-frontend:local
    ```
3.  **Acceder:** Abre [http://localhost](http://localhost) en tu navegador.

---

## 🚀 Cómo se despliega automáticamente (CI/CD)
El despliegue está automatizado con **GitHub Actions** en el archivo `.github/workflows/deploy.yml`.

### Flujo del Pipeline:
1.  **Build:** Al hacer push en la rama `main`, se compila la imagen Docker del frontend.
2.  **Push:** Se inicia sesión en AWS ECR y se sube la imagen etiquetada con el SHA corto del commit de Git.
3.  **Deploy:** Se conecta con el clúster `tienda-eks` en AWS y se ejecuta un rolling update (`kubectl set image`) sobre el deployment `tienda-frontend`, garantizando cero tiempo de inactividad.

---

## 🔐 Configuración de Secrets requeridos en GitHub
Para el correcto despliegue, el repositorio requiere los siguientes Secrets guardados de forma segura:
*   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` (credenciales temporales de AWS Academy).
*   `AWS_REGION`: `us-east-1`.
*   `EKS_CLUSTER_NAME`: `tienda-eks`.
*   `EKS_NAMESPACE`: `tienda`.
