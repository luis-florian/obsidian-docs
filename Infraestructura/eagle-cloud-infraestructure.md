Este repositorio es la **infraestructura como código (IaC)** del producto **Eagle**, una aplicación móvil bancaria de transacciones financieras desarrollada por ZIGI. Gestiona toda la infraestructura en AWS usando **Terraform** orquestado con **Terraspace** (un framework que facilita manejar múltiples stacks y estados de forma independiente).

---
### Producto

Eagle es una app de banca móvil responsable de transacciones financieras entre clientes de un banco. Los esquemas de base de datos revelan dominios como: customer, account, loans (créditos), KYC, merchant, balance, group payments, etc.

---
### Organización del código

|Carpeta|Propósito|
|---|---|
|`app/stacks/`|~59 stacks independientes de Terraform (cada uno desplegable por separado)|
|`app/modules/`|~63 módulos reutilizables que los stacks consumen|
|`config/`|Configuración global: providers, backend (S3 + DynamoDB locks), variables comunes, y tfvars por ambiente|
|`.github/workflows/`|CI/CD con GitHub Actions|

---

### Infraestructura principal (stacks destacados)

- **Networking**: VPC spoke, Transit Gateway attachment, subnets (public/private/database/EKS)
- **Compute**: EKS (Kubernetes 1.32), Karpenter (autoscaling), ECS, EC2, Fargate
- **Base de datos**: Aurora PostgreSQL con réplicas de lectura, contingencia multi-región (us-west-2), RDS Proxy
- **API/Backend**: API Gateway HTTP, AppSync (GraphQL), Lambda, Step Functions, Event-driven (EventBridge/SQS/SNS)
- **Seguridad**: WAF, Security Hub, SecurityLake, CloudTrail, IAM, Cognito, Auth0, Secrets Manager
- **Data/Analytics**: Athena, Glue, DMS (replicación), Datalake ingestion, AppFlow, Bedrock (IA)
- **DevOps/Platform**: ArgoCD, Backstage, Datadog (monitoreo), GitHub (OIDC), Bastion
- **Otros**: ACM (certificados), S3, DynamoDB, SES (email), SFTP, Amplify, FIS (chaos engineering)

---

### Multi-cuenta y multi-ambiente

- **Ambientes**: dev, qa, qa01, regresion, staging, prod
- **Cuentas AWS separadas**: dev, qa, production, analytics, management, security, networking, backup, master
- **Multi-región**: primaria en `us-east-1`, contingencia en `us-west-2`
- Backend de estado en S3 con locking en DynamoDB, cada ambiente tiene su propio bucket

---

### CI/CD (GitHub Actions)

- **pull-request.yml**: detecta stacks modificados, corre `terraspace plan` automáticamente en PRs
- **apply-terraspace.yml**: despliegue manual (workflow_dispatch), seleccionas ambiente + stack → plan + apply
- **turn-on / turn-off**: workflows para encender/apagar ambientes no-productivos (escalan EKS, encienden/apagan RDS, DMS, etc.) → ahorro de costos
- **switch-database-type / switch-authorizer-type**: toggles para cambiar entre tipos de DB o autorizadores

---

### En pocas palabras

Es el repo central donde el equipo de cloud de ZIGI gestiona **toda** la infraestructura AWS de su producto bancario Eagle — desde la red base hasta Kubernetes, bases de datos, APIs, seguridad y observabilidad — organizado en stacks independientes que se despliegan por ambiente mediante Terraspace y GitHub Actions.

---
---
---
## Servicios AWS en Eagle/ZIGI

### Compute (donde corren tus servicios)

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**EKS (Elastic Kubernetes Service)**|Kubernetes gestionado|Cluster principal donde corren TODOS los microservicios backend (account, transfer, loan, kyc, notification, etc.). Versión 1.32, endpoint privado.|Tu código corre aquí. Cada microservicio tiene su propio pod, IAM role (IRSA), security group y schema de BD asignado.|
|**Karpenter**|Autoscaler de nodos K8s|Escala automáticamente los nodos del cluster según demanda. Nodepools separados (default, no-bank).|Transparente para ti, pero impacta costos y tiempos de scale-up.|
|**ECS (Elastic Container Service)**|Contenedores gestionados|Workloads auxiliares fuera de EKS (procesamiento batch, backoffice legacy). Usa instancias EC2 con ASG.|Algunos servicios secundarios corren acá en vez de EKS.|
|**Lambda**|Funciones serverless|Múltiples funciones: autorizadores de API Gateway, procesadores SQS→S3, triggers de DynamoDB Streams, enrichment de EventBridge Pipes, webhooks SmartCore. Runtimes: Python 3.9, Node.js 18.x.|Interactúas con Lambdas como consumidores de eventos o como autorizadores que protegen tus endpoints.|
|**EC2**|Máquinas virtuales|Bastion host (acceso SSH al cluster), instancias Check-Point WAF (firewall de red), nodos ECS.|El bastion es tu puerta de entrada al cluster y a la base de datos en ambientes privados.|
|**Fargate**|Contenedores serverless|Profiles de Fargate en EKS para workloads específicas (loan services, e2e automation, platform tools).|Algunos pods de tu equipo pueden correr en Fargate (sin nodo dedicado).|

---

### Networking & Conectividad

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**VPC**|Red virtual privada|Red aislada por ambiente con subnets públicas, privadas, de BD y de EKS. Multi-AZ.|Define dónde puede comunicarse tu servicio. Las BD están en subnets aisladas.|
|**Transit Gateway**|Hub de conectividad entre VPCs|Conecta VPCs entre cuentas (networking ↔ service accounts).|Permite comunicación cross-account (ej: desde tu servicio hacia shared services).|
|**VPN (Site-to-Site)**|Túnel VPN IPsec|Conexiones a partners bancarios externos: 5B (red interbancaria Guatemala), NeoNet.|Tus servicios de transferencias/remesas llegan a estos partners vía VPN.|
|**API Gateway HTTP**|Gateway HTTP gestionado|Punto de entrada principal para la app móvil y partners. Rutas con autorizadores JWT (Auth0) y Lambda authorizers. VPC Link al ALB de EKS.|Todas tus APIs REST pasan por aquí. Define rutas, throttling y autenticación.|
|**CloudFront**|CDN global|Distribución de contenido estático (backoffice web, gamification web app).|Si tu servicio genera assets estáticos, se sirven desde aquí.|
|**Route 53**|DNS gestionado|Resolución de dominios para APIs, SFTP, CloudFront, backoffice.|Tus endpoints tienen dominios custom (api.zigi._, sftp.zigi._).|
|**Elastic Load Balancing (ALB/NLB)**|Balanceadores de carga|ALB como ingress del cluster EKS; NLB para VPC Links de API Gateway. WAF asociado al ALB.|Las requests llegan a tu pod a través del ALB interno del cluster.|
|**AWS Transfer Family (SFTP)**|Servidor SFTP gestionado|Servidores SFTP para intercambio de archivos con partners: ZIX y NeoNet. Lambda authorizer para autenticación custom.|Si manejas flujos de archivos batch con el banco (conciliaciones, lotes), pasan por SFTP.|

---

### Base de Datos & Storage

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**Aurora PostgreSQL**|PostgreSQL compatible, alta disponibilidad|Base de datos principal de Eagle. Cluster con réplicas de lectura, RDS Proxy, global database (contingencia us-west-2). Esquemas: e_customer, e_account, e_loan, e_kyc, e_balance, e_merchant, etc.|Tu microservicio tiene un schema dedicado. Conectas vía RDS Proxy para connection pooling. Reader endpoint para queries pesadas.|
|**DynamoDB**|NoSQL key-value serverless|Tablas auxiliares: priority_users, lead_evaluation_variables, account_customer_ids, test_otp, coverage_history. Streams habilitados, replicación multi-región.|Usas DynamoDB para datos de acceso rápido (cache de leads, OTPs, flags de usuarios prioritarios). Los Streams disparan Lambdas.|
|**S3**|Object storage|30+ buckets: QR codes, documentos de cuenta, archivos SFTP, logs, serverless artifacts, transfers, backups, datalake landing zone, email archiving. Lifecycle policies (→ IA → Glacier).|Almacenas y lees archivos (comprobantes, QRs, documentos KYC, reportes). Cada squad tiene sus buckets.|
|**ElastiCache / OpenSearch Serverless**|Cache/Search|OpenSearch Serverless como vector store para Bedrock Knowledge Base (búsqueda semántica de documentos).|Si tu servicio usa el agente de IA (MarIA/Zigi), las consultas van contra este vector store.|

---

### Mensajería & Eventos (arquitectura event-driven)

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**SNS (Simple Notification Service)**|Pub/Sub topics|Topics principales: transfers, accounts, merchants, notifications, dispatch_notification, loans, remittances, gamification, kyc, leads. Fan-out a múltiples SQS.|Cuando tu servicio produce un evento de negocio (TransferMade, AccountCreated), lo publica en un SNS topic.|
|**SQS (Simple Queue Service)**|Colas de mensajes|60+ colas suscritas a SNS topics con filter policies por tipo de evento. Patrón: SNS→SQS con filtro por MessageAttributes. Contingencia multi-región.|Tu servicio consume mensajes de su cola SQS. El filtro asegura que solo recibas los eventos relevantes (ej: "Transfer.TransferMade").|
|**EventBridge**|Bus de eventos|Dos buses principales: `thought_machine` (eventos de core banking/créditos desde Kafka) y `zigi` (eventos internos). Rules que rutean a SQS/Lambda/Step Functions.|Para el dominio de créditos: eventos de Thought Machine (contratos, pagos, morosidad) llegan vía EventBridge Pipes desde Kafka y se rutean por rules.|
|**EventBridge Pipes**|Conectores source→enrichment→target|Conectan MSK (Kafka de Thought Machine) → Lambda enrichment → EventBridge bus. Topics: contract_notification, posting_accounting, payment_processor, account_status_updated.|Transparente para tu código, pero es el puente entre el core bancario (Thought Machine/Kafka) y tus microservicios.|
|**Kinesis Data Firehose**|Streaming → S3|Captura logs de Auth0 vía EventBridge y los deposita en S3 (landing zone del datalake).|No interactúas directamente, pero los logs de autenticación que generan tus usuarios se archivan aquí.|

---

### Seguridad & Identidad

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**Secrets Manager**|Gestión de secretos|Centraliza TODAS las credenciales: DB (eagledb), Auth0, Datadog, Pinpoint, LaunchDarkly, Credolab, SmartCore, VPN PSKs, event_driven params, S3 params. Replicación multi-región.|Tu pod obtiene secrets inyectados como K8s Secrets (desde Secrets Manager). Para agregar una integración nueva, se crea un secret aquí.|
|**KMS (Key Management Service)**|Llaves de encriptación|Llaves para: EKS secrets encryption, EBS volumes, SQS/SNS, S3 buckets, Aurora, RDS Proxy, SES. Cada servicio tiene su llave dedicada.|Encriptación at-rest es transparente para tu código. Pero si creas recursos nuevos (buckets, colas), necesitan una KMS key.|
|**IAM**|Identity & Access Management|Roles IRSA por microservicio (cada pod tiene permisos mínimos), roles para GitHub OIDC (CI/CD), service-linked roles.|Tu pod tiene un IAM role específico que define qué puede hacer (acceder a SQS X, S3 Y, etc.). Si necesitas un permiso nuevo, se agrega al role del pod.|
|**Cognito**|Autenticación de usuarios|User Pool para backoffice (grupos: admin, ops). Clients para bot y gamification backoffice.|Autenticación del backoffice web. La app móvil usa Auth0 (externo), no Cognito.|
|**WAFv2**|Firewall de aplicación web|Protege el ALB de EKS. Reglas: IP reputation, anonymous IP, geo-blocking por país, rate limiting, reglas custom por servicio (QR, partners 5B).|Tu API está protegida por WAF. Si un partner necesita acceso especial, se crea una regla. Geo-blocking aplica a nivel de request.|
|**Security Hub**|Centro de seguridad|Agregación de findings de seguridad (unused credentials, vulnerabilidades).|No interactúas directamente, pero findings pueden resultar en tickets para tu equipo.|
|**CloudTrail**|Auditoría de API calls|Log de todas las llamadas a AWS API por cuenta.|Para auditoría y compliance bancario.|
|**Security Lake**|Data lake de seguridad|Centraliza logs de seguridad (CloudTrail, VPC Flow Logs, etc.) en formato OCSF.|No interactúas, pero es parte del compliance regulatorio.|
|**AWS Config**|Compliance de recursos|Evalúa configuraciones contra reglas de compliance.|Te avisan si un recurso que creaste no cumple policies.|

---

### Observabilidad & Monitoreo

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**CloudWatch**|Logs, métricas, alarmas|Log groups de EKS (/aws/eks/cluster), Lambda, VPN, FIS. Métricas de todos los servicios.|Tus logs de aplicación van a CloudWatch (vía Datadog o directamente). Alarmas notifican al equipo.|
|**Datadog** (externo, integrado)|APM, monitoreo, dashboards|Agente desplegado en cada nodo EKS. Recolecta métricas, traces y logs. API key en Secrets Manager.|Tu herramienta principal de observabilidad. Traces, dashboards, alertas operativas.|
|**AWS Chatbot**|Notificaciones a Slack|Envía alertas de Budget/Cost Anomaly a un canal de Slack.|Recibes alertas de costos anómalos en Slack.|

---

### Data & Analytics

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**DMS (Database Migration Service)**|Replicación de datos|CDC (Change Data Capture) de Aurora PostgreSQL → S3 (ODS). Task: "full-load-and-cdc-aurora". Replica esquemas seleccionados al datalake.|Tus tablas se replican continuamente al datalake para analytics. No impacta tu servicio, pero los datos que escribes alimentan BI.|
|**Glue**|ETL serverless|Crawlers que catalogan datos del ODS (por schema), conexión JDBC a Aurora (reader endpoint) para jobs de reportes.|El equipo de data usa Glue para generar reportes desde tus tablas (vía reader endpoint, sin impactar producción).|
|**Athena**|Queries SQL sobre S3|Consultas ad-hoc sobre el datalake (datos replicados por DMS).|Herramienta de analytics para consultar datos históricos de tu dominio.|
|**AppFlow**|Integración SaaS|Sincroniza tickets de Zendesk → S3 (backup y análisis de soporte al cliente).|No interactúas directamente. Datos de soporte al cliente se centralizan para análisis.|

---

### IA & Machine Learning

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**Amazon Bedrock**|IA generativa gestionada|Dos agentes: "MarIA" (generación de Términos y Condiciones) y "Zigi" (consultas de cliente). Modelo: Claude 3.5 Sonnet. Knowledge Base con OpenSearch Serverless como vector store.|Si tu servicio necesita generación de texto o respuestas inteligentes al cliente, invocas estos agentes vía API.|
|**Pinpoint**|Engagement y push notifications|Marketing/push notifications a usuarios de la app. Configurado vía Amplify (CloudFormation).|Tu servicio de notificaciones puede usar Pinpoint para push segmentados. El applicationId está en Secrets Manager.|

---

### Infraestructura auxiliar

|Servicio|Descripción AWS|Propósito en ZIGI|Relevancia Backend|
|---|---|---|---|
|**ACM (Certificate Manager)**|Certificados TLS|Certificados para dominios de API Gateway, CloudFront, ALB. Validación DNS automática.|HTTPS en todos los endpoints. Renovación automática.|
|**SSM Parameter Store**|Parámetros de configuración|Account IDs por ambiente, configuraciones compartidas entre stacks.|Algunos valores de configuración cross-stack se leen de SSM.|
|**AWS Backup**|Backups gestionados|Políticas de backup: RDS clusters y S3 buckets. Retención 90 días, copia a cuenta de backup, point-in-time recovery 35 días.|Si necesitas restaurar data, hay backups diarios con PITR.|
|**AWS Budgets / Cost Explorer**|Control de costos|Presupuestos mensuales con alertas al 50% y 80%. Anomaly detection con notificación inmediata a Slack.|Recibes alertas si el costo de tu servicio se dispara.|
|**FIS (Fault Injection Simulator)**|Chaos engineering|Experimentos: terminación de instancias WAF, disrupción de red.|Se usa para probar resiliencia de la infraestructura. Puede afectar tus servicios durante pruebas programadas.|
|**SES (Simple Email Service)**|Email transaccional|Envío de correos (verificación, notificaciones). Archivado de emails salientes en S3 con KMS.|Tu servicio de emails/notificaciones usa SES para enviar correos transaccionales.|
|**Amplify / CloudFormation**|Despliegue de apps frontend|Stack de Amplify para autenticación (Cognito Identity Pool) y analytics (Pinpoint). Squad de marketing.|No interactúas directamente a menos que trabajes en el stack de notificaciones/marketing.|
|**Step Functions**|Orquestación de workflows|Stack definido pero vacío actualmente (preparado para flujos de orquestación futuros).|Potencialmente para flujos complejos multi-paso (onboarding, loan approval).|

---

### Integraciones externas clave (conectadas vía AWS)

|Partner|Conexión|Propósito|
|---|---|---|
|**Thought Machine**|Kafka (MSK) → EventBridge Pipes|Core banking de créditos (contratos, pagos, morosidad)|
|**Auth0**|JWT Authorizer en API Gateway|Autenticación de usuarios de la app móvil|
|**5B**|VPN Site-to-Site + WAF rules|Red interbancaria de Guatemala (transferencias, QR)|
|**NeoNet**|VPN + SFTP|Procesamiento de remesas|
|**SmartCore**|Webhook Lambda + Secrets|Motor de decisiones crediticias|
|**Zendesk**|AppFlow connector|Soporte al cliente|
|**Datadog**|Agent DaemonSet en EKS|Observabilidad|
|**LaunchDarkly**|Feature flags (Secrets Manager)|Feature toggles|

---

### Resumen de arquitectura para un backend developer

Tu microservicio típicamente:

1. Recibe requests vía **API Gateway HTTP** → **ALB** → **Pod en EKS**
2. Conecta a **Aurora PostgreSQL** (vía **RDS Proxy**) con su schema dedicado
3. Publica eventos de negocio en **SNS topics**
4. Consume eventos de **SQS** (suscrito a SNS con filter policy)
5. Lee/escribe archivos en **S3**
6. Obtiene credenciales de **Secrets Manager** (inyectadas como K8s Secrets)
7. Tiene un **IAM role IRSA** con permisos mínimos
8. Es monitoreado por **Datadog** y logs van a **CloudWatch**
9. Está protegido por **WAFv2** y autenticado con **Auth0** (JWT)