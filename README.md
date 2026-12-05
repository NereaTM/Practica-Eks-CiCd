# Temperaturas · EKS y CI/CD

Práctica de contenedores, Kubernetes y automatización de despliegues en Amazon EKS. Incluye una aplicación web para buscar municipios y consultar temperaturas de AEMET.

## Tecnologías utilizadas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-FF9900?style=for-the-badge&logo=amazoneks&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## Aplicación

- Backend REST con Flask para buscar municipios y consultar temperaturas máximas y mínimas.
- Interfaz web con Flask y plantillas HTML.
- Contenedores independientes para frontend y backend.
- Comunicación entre servicios mediante la variable `TEMP_SERVER`.

## Kubernetes

- Frontend con tres réplicas y exposición mediante un Service LoadBalancer.
- Backend con una réplica y un Service ClusterIP para acceso interno.
- Manifiestos de despliegue y servicios en `k8s/`.

## Automatización

El workflow de GitHub Actions construye la imagen del frontend, la publica en Docker Hub, configura el acceso a AWS y aplica su Deployment en EKS.

Requiere un clúster existente y estos secretos en GitHub:

- `DOCKER_USERNAME` y `DOCKER_PASSWORD`.
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y `AWS_SESSION_TOKEN`.

El nombre del clúster y la región se configuran en el workflow.

## Ejecución local

Requiere Docker con Docker Compose.

```bash
git clone https://github.com/NereaTM/Practica-Eks-CiCd.git
cd Practica-Eks-CiCd
docker compose up -d --build
```

- Aplicación web: `http://localhost:3001`.
- Estado del backend: `http://localhost:5000/status`.

Para detener los contenedores:

```bash
docker compose down
```

## Despliegue en Kubernetes

Con `kubectl` configurado y las imágenes disponibles en Docker Hub:

```bash
kubectl apply -f k8s/
kubectl get deployments,pods,services
```

El repositorio contiene la aplicación y sus manifiestos; la creación del clúster EKS se realiza por separado.
