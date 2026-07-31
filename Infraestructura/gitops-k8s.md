## Qué es este repositorio

Es un **repositorio GitOps** que centraliza toda la configuración de despliegue en Kubernetes de los microservicios de **ZIGI** (una plataforma fintech/neobank). Usa **Helm charts** + **ArgoCD** para gestionar de forma declarativa los deployments en un clúster EKS de AWS.

## Estructura principal
- **`charts/`** — Contiene 3 Helm charts reutilizables:
    
    - `zigi-apps` (v0.2.20): el chart principal para desplegar cualquier microservicio (deployment, service, ingress, HPA, KEDA, Jobs de DB migration, App Mesh virtual nodes, etc.)
    - `external-secrets`: gestiona ExternalSecrets y SecretStores (para jalar secrets de AWS Secrets Manager)
    - `infra-k8s`: agrupa componentes de infraestructura (namespace, mesh, configmaps de logging) y depende de `external-secrets`
- **`helm/`** — Values files por entorno y por servicio. Tienen carpetas para: `development`, `qa`, `qa01`, `regresion`, `staging`, `prod`, `temp`. Cada archivo (ej. `account-service.yaml`, `bot-service.yaml`) sobreescribe los defaults del chart `zigi-apps` con la config específica de ese servicio (variables de entorno, secrets, ingress, réplicas, etc.)
    
- **`Dockerfiles/`** — Dockerfiles base para los servicios (Node.js multi-stage build, db-migration, Kogito, Strapi, mock-server)
    
- **`.github/workflows/`** — CI/CD:
    
    - `pr-validations.yml`: validaciones en PRs
    - `release.yml`: workflow manual para publicar charts a AWS ECR como OCI artifacts

## Stack tecnológico

| Componente     | Tecnología                      |
| -------------- | ------------------------------- |
| Orquestador    | Kubernetes (EKS)                |
| GitOps / CD    | ArgoCD                          |
| Packaging      | Helm (OCI → ECR)                |
| Service mesh   | AWS App Mesh                    |
| Observabilidad | Datadog (APM, logs, tracing)    |
| Secrets        | External Secrets Operator + AWS |
| Autoscaling    | HPA + KEDA (SQS-based)          |
| Feature flags  | LaunchDarkly                    |
| Runtime        | Node.js                         |

## Flujo de trabajo

1. Cada microservicio tiene su archivo de values en `helm/<entorno>/`.
2. El chart genérico `zigi-apps` renderiza los manifests (Deployment, Service, Ingress, VirtualNode, etc.) a partir de esos values.
3. ArgoCD detecta cambios en este repo y sincroniza al cluster.
4. Cuando hay cambios en los templates del chart, se actualiza la versión en `Chart.yaml`, se hace PR, y se publica a ECR con el workflow de Release.

En resumen: **un solo chart flexible + values por servicio/entorno = ~113 microservicios desplegados de forma consistente y declarativa**.