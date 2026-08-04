# HLD - laas-service: originación, simulación y ciclo de vida de créditos de Zigi Cuotas

**Fecha:** 2026-08-03
**Estado:** [Propuesto]
**Versión:** 0.1
**Repositorio/PR:** pendiente

## 1. Contexto y Problema a Resolver

El flujo de **originación y ciclo de vida de créditos** de Zigi Cuotas depende hoy de servicios de Digital Lending (DL):

- La **simulación de planes de pago** vive en `loan-simulation-service` (DL), que atiende también a DL y LOC.
- El **desembolso y ciclo de vida del crédito** vive en `loan-service` (DL), compartiendo código con LOC.
- El **desembolso por alianzas** vive en `loan-alliance-service` (DL) y depende de `loan-service`.

Problemas:

- **Acoplamiento operativo:** deploys e incidentes en DL afectan a cuotas y viceversa.
- **Código compartido con LOC:** lógica de Línea de Crédito convive con lógica de cuotas sin razón.
- **Latencia:** la simulación requiere un servicio HTTP separado que podría ser un módulo interno.
- **Ownership difuso:** el equipo de cuotas no puede modificar el flujo sin coordinar con DL.
- **Configuraciones cruzadas:** product ID de Vault/TM, flags y colas se comparten entre productos distintos.

**Métricas actuales:**
- Simulación requiere un salto HTTP adicional a `loan-simulation-service`.
- Desembolso depende de `loan-service` de DL para el ciclo completo del crédito.
- Un incidente en `loan-service` afecta tanto a DL como a cuotas simultáneamente.

## 2. Objetivos y KPI (con metas)

| Objetivo | KPI / Meta | Fecha objetivo |
|---|---|---|
| Independencia operativa de DL | 0 dependencias runtime entre LaaS y `loan-service`/`loan-simulation-service` de DL | Post-corte de tráfico |
| Servicio unificado | Simulación y desembolso en un solo servicio (0 saltos HTTP internos entre módulos) | Desde el primer release |
| Ciclo de vida completo | 100% de créditos nuevos de cuotas gestionados por `laas-service` (PENDING → OPEN → CLOSED) | Post-corte |
| No afectar DL | 0 cambios en `loan-service`, `loan-simulation-service` y schemas de DL | Siempre |
| Eliminación de LOC | 0 código de Línea de Crédito en el servicio | Desde el primer release |
| Observabilidad completa | Dashboard operativo en Datadog con métricas por endpoint y ciclo de vida | Desde staging |
| Rollback seguro | Corte reversible por feature flag en < 5 min | Desde producción |

## 3. Alcance / Fuera de Alcance

### In scope

- Crear `laas-service` combinando módulo `laas` (originación/ciclo de vida) + módulo `simulation` (planes de pago y schedules).
- **Módulo laas:** endpoints `POST /laas/disbursement`, `GET /laas/active-credit`, `GET /laas`, `GET /laas/installments`.
- **Módulo simulation:** endpoints `GET /laas/accounts/repayment-plans`, `GET /laas/accounts/repayment-schedules`.
- **Flujo de alianzas:** endpoint `POST /laas/disbursement` con soporte para canales de alianza (comercios, QR, Link).
- Consumers: `Lending.AccountUpdate`, `Loan.RepaymentSchedule`, `LOAN.Closure`.
- Persistencia en schema propio `e_laas` (tablas `loan`, `installment`, `customer_cache`).
- Integración con Vault/TM para simulación (`POST /v1/contracts:simulate`) y cierre de cuenta.
- Integración con `transfer-service` para desembolso (L2P) y reversal (L2P-REVERSAL).
- Validación biométrica via `kyc-service` (Facephi + RENAP).
- Feature flags propios con prefijo `laas-` (kill switch, facephi, timeout, reversal, config por canal).
- Idempotencia vía DynamoDB para consumers y transacciones de desembolso.
- Publicación de eventos: `Loan.TMAccountActivation`, `Loan.DeactivateLead`, `Loan.GeneratePromissoryNote`, `Loan.GenerateFeic`, SMS.

### Out of scope

- Módulos/tablas/endpoints de LOC (Línea de Crédito) — no se trasladan.
- Endpoints de DL (`/loan/disbursement` v2, `/loan/offers`, `/loan/market`) — quedan en DL.
- Migración de datos: créditos existentes siguen en DL; nuevos nacen en LaaS.
- Servicios downstream: `laas-balance-service`, `laas-repayment-service`, `laas-account-service` (propuestas separadas).
- Cambios en Vault/TM Smart Contract (se consume tal cual, product ID propio ya configurado).
- Cambios en `transfer-service`, `customer-service`, `kyc-service` (se consumen tal cual).

## 4. Requerimientos Funcionales

1. El sistema debe exponer `POST /laas/disbursement` para ejecutar el desembolso completo del crédito de cuotas.
2. Antes del desembolso, el sistema debe validar: flag habilitado, identidad biométrica (Facephi), blacklist, crédito activo existente, timeout de 5 min entre intentos.
3. El sistema debe ejecutar la transferencia L2P via `transfer-service` y persistir el crédito con status `PENDING`.
4. Si la transferencia es exitosa, el crédito debe pasar a `OPEN` y publicar eventos de activación, desactivación de lead, documentos y SMS.
5. Si la transferencia falla pero el saldo del cliente cambió, el sistema debe ejecutar reversal (L2P-REVERSAL) y marcar el crédito como `REVERSED`.
6. Si la transferencia falla sin cambio de saldo, el crédito debe marcarse como `CANCELLED`.
7. El sistema debe garantizar idempotencia en el desembolso vía DynamoDB.
8. El sistema debe soportar desembolso por alianzas: validar canal, obtener comercio, buscar sucursal activa, desembolsar, pagar al comercio, notificar (SMS + email).
9. El sistema debe exponer `GET /laas/active-credit` para consultar el crédito activo del cliente.
10. El sistema debe exponer `GET /laas` para búsqueda de créditos por parámetros.
11. El sistema debe exponer `GET /laas/installments` para consultar cuotas del crédito.
12. El sistema debe consumir `Lending.AccountUpdate` para recibir el `tmAccountId` tras la creación de cuenta en TM.
13. El sistema debe consumir `Loan.RepaymentSchedule` para crear las cuotas (installments) a partir del schedule de TM.
14. El sistema debe consumir `LOAN.Closure` para ejecutar el cierre definitivo del crédito en Vault y marcar `CLOSED`.
15. Solo debe existir un crédito activo por cliente (índice único parcial en `dpi_hash` donde `is_active = true`).
16. El sistema debe exponer `GET /laas/accounts/repayment-plans` para planes de pago por frecuencia con desglose de cuotas (1, 2, 4, 6, 8).
17. El sistema debe exponer `GET /laas/accounts/repayment-schedules` para schedule detallado con fechas y montos.
18. La simulación debe consultar ofertas de `laas-lead-service` y simular contra Vault/TM sin persistir nada (stateless).
19. El sistema no debe contener ningún componente de LOC ni de Digital Lending que no aplique a cuotas.
20. El sistema debe operar con interes cero (`fixed_interest_rate = 0`); el negocio es por comisión (upfront fee).

## 5. Diagrama de Casos de Uso

Identifica los actores del sistema y los casos de uso principales de `laas-service`.

**Actores:**

- **Canal Digital / App:** actor primario. Solicita simulación de cuotas y desembolso.
- **Canal Alianza / Comercio:** actor primario. Solicita desembolso por alianza (QR/Link).
- **Thought Machine (Vault):** actor de sistema. Publica eventos de schedule y closure.
- **laas-lead-service:** actor de soporte. Provee ofertas del cliente.
- **transfer-service:** actor de soporte. Ejecuta transferencias L2P y reversals.
- **laas-account-service:** actor de sistema. Crea la cuenta del crédito en TM.

```mermaid
flowchart LR
    Canal(["👤 Canal Digital / App"])
    Alianza(["👤 Canal Alianza / Comercio"])
    TM(["🖥️ Thought Machine (Vault)"])

    subgraph SB["laas-service"]
        direction TB
        UC1(("UC-1<br/>Simular planes<br/>de pago"))
        UC2(("UC-2<br/>Simular schedule<br/>detallado"))
        UC3(("UC-3<br/>Desembolsar<br/>crédito"))
        UC4(("UC-4<br/>Desembolsar<br/>por alianza"))
        UC5(("UC-5<br/>Consultar crédito<br/>activo"))
        UC6(("UC-6<br/>Crear cuotas<br/>desde schedule"))
        UC7(("UC-7<br/>Cerrar crédito"))
        UC8(("UC-8<br/>Activar cuenta<br/>TM"))
    end

    Canal --> UC1
    Canal --> UC2
    Canal --> UC3
    Canal --> UC5
    Alianza --> UC4
    TM -->|Loan.RepaymentSchedule| UC6
    TM -->|LOAN.Closure| UC7
    TM -->|Lending.AccountUpdate| UC8

    UC3 -.->|include| Validar(("Validar identidad<br/>blacklist, timeout"))
    UC4 -.->|include| UC3
    UC4 -.->|include| Pagar(("Pagar al comercio"))
```

**Descripción de casos de uso:**

| ID | Nombre | Actor primario | Precondición | Postcondición (éxito) |
|---|---|---|---|---|
| UC-1 | Simular planes de pago | Canal Digital | Cliente con oferta disponible | Planes por frecuencia con desglose de cuotas retornados |
| UC-2 | Simular schedule detallado | Canal Digital | Cliente con oferta; parámetros válidos | Schedule con fechas y montos retornado |
| UC-3 | Desembolsar crédito | Canal Digital | Flag habilitado; identidad validada; sin crédito activo; sin timeout | Crédito creado en `OPEN`; transferencia ejecutada; eventos publicados |
| UC-4 | Desembolsar por alianza | Canal Alianza | Canal válido; sucursal activa; comercio válido | Crédito desembolsado + pago al comercio + notificaciones |
| UC-5 | Consultar crédito activo | Canal Digital | Cliente con crédito activo | Datos del crédito retornados |
| UC-6 | Crear cuotas desde schedule | Thought Machine | Cuenta creada; schedule publicado | Installments creados en DB |
| UC-7 | Cerrar crédito | Thought Machine | Todas las cuotas pagadas; evento LOAN.Closure | Crédito marcado CLOSED; cuenta cerrada en Vault; lead cerrado |
| UC-8 | Activar cuenta TM | Thought Machine | Desembolso exitoso; cuenta creada | Loan actualizado con tmAccountId |

## 6. Requerimientos No Funcionales

- **Performance:**
  - Latencia p95 `POST /laas/disbursement`: < 3s (incluye Facephi, transfer, persistencia, eventos).
  - Latencia p95 `GET /laas/accounts/repayment-plans`: < 2s (incluye consulta a ofertas + simulación Vault).
  - Throughput: absorber volumen actual de desembolsos y simulaciones sin degradación.
  - Cuello de botella: llamada HTTP a `transfer-service` (desembolso) y a Vault/TM (simulación).

- **Disponibilidad:**
  - Si `transfer-service` falla → crédito queda en `CANCELLED` o `REVERSED` (protección de fondos).
  - Si Vault/TM de simulación falla → retornar error claro sin persistir.
  - **RTO:** alineado al RTO operativo estándar del cluster.
  - **RPO:** backup estándar del cluster PostgreSQL.
  - **Rollback:** feature flag `laas-enable-disbursement` como kill switch; corte de tráfico reversible.
  - **DR:** mecanismos estándar AWS/RDS/SQS.

- **Seguridad:**
  - Validación biométrica obligatoria en producción (Facephi via `kyc-service`).
  - Hash SHA1 del DPI antes de persistir (patrón actual conservado).
  - Comunicación interna en red del cluster.
  - Cifrado en tránsito (TLS) y en reposo (RDS, SQS con KMS).
  - Token de Vault/TM en secrets; nunca en logs.
  - Blacklist validada vía `authz-service` antes de desembolsar.

- **Observabilidad:**
  - Logs estructurados en Datadog con `loan_id`, `dl_trace_id`, `customer_id`, `status`, latencia.
  - Métricas por endpoint, por estado del ciclo de vida, por resultado de desembolso (exitoso/cancelado/reversed).
  - Alertas: error rate > 1%, latencia p95 fuera de umbral, DLQ con mensajes, reversals ejecutados.
  - Retención estándar del proyecto.

- **Costos:**
  - Incremento marginal: un servicio en el cluster, un schema en RDS, colas SQS, tabla DynamoDB de idempotencia.
  - Sin costos de licenciamiento adicional.
  - Ahorro operativo al independizar de DL.

- **Mantenibilidad / deuda consciente:**
  - Arquitectura modular: módulo `laas` (stateful) + módulo `simulation` (stateless) + `shared/lending`.
  - Patrón CQRS (CommandBus/QueryBus).
  - Eliminación completa de código LOC.
  - Deuda consciente: nombre de notificación `NANOLOAN_REPAYMENT_SCHEDULE` acoplado al Smart Contract actual; se desacoplará al migrar a product ID propio.

## 7. C4 Nivel 1 (Contexto)

```mermaid
C4Context
    title Contexto - laas-service (Originación y Simulación de Zigi Cuotas)

    Person(canal, "Canal Digital / App", "Solicita simulación y desembolso de crédito de cuotas")
    Person(alianza, "Canal Alianza / Comercio", "Solicita desembolso por alianza")

    System(laasSvc, "laas-service", "Originación, simulación y ciclo de vida del crédito de cuotas")

    System_Ext(transfer, "transfer-service", "Ejecuta transferencias L2P y reversals")
    System_Ext(customer, "customer-service", "Resolución de cliente y DPI")
    System_Ext(kyc, "kyc-service", "Validación biométrica Facephi + datos RENAP")
    System_Ext(authz, "authz-service", "Validación de blacklist")
    System_Ext(bankBalance, "bank-balance-service", "Saldo bancario del cliente")
    System_Ext(laasLead, "laas-lead-service", "Ofertas de cuotas")
    System_Ext(vault, "Vault / Thought Machine", "Core bancario: simulación, cuenta y cierre")
    System_Ext(laasAccount, "laas-account-service", "Creación de cuenta del crédito en TM")
    System_Ext(docs, "loan-documentation-service", "Pagaré, FEIC, documentos")
    System_Ext(ld, "LaunchDarkly", "Feature flags")
    System_Ext(eventBus, "EventBridge / SQS", "Distribución de eventos")
    System_Ext(postgres, "PostgreSQL (e_laas)", "Persistencia")
    System_Ext(datadog, "Datadog", "Observabilidad")

    Rel(canal, laasSvc, "Simulación y desembolso", "HTTP")
    Rel(alianza, laasSvc, "Desembolso alianza", "HTTP")
    Rel(laasSvc, transfer, "L2P / L2P-REVERSAL", "HTTP")
    Rel(laasSvc, customer, "GET /customer/{id}", "HTTP")
    Rel(laasSvc, kyc, "Facephi + RENAP", "HTTP")
    Rel(laasSvc, authz, "Blacklist", "HTTP")
    Rel(laasSvc, bankBalance, "Saldo bancario", "HTTP")
    Rel(laasSvc, laasLead, "GET /lead/laas/offers", "HTTP")
    Rel(laasSvc, vault, "Simular y cerrar cuenta", "HTTP")
    Rel(laasSvc, ld, "Feature flags", "SDK")
    Rel(laasSvc, postgres, "CRUD", "TypeORM")
    Rel(laasSvc, eventBus, "Publica eventos", "SNS/SQS")
    Rel(eventBus, laasSvc, "Consume schedule/closure/activation", "SQS")
    Rel(laasSvc, docs, "Genera documentos", "Evento")
    Rel(laasSvc, datadog, "Logs/métricas", "SDK")
```

## 8. C4 Nivel 2 (Contenedores)

```mermaid
C4Container
    title Contenedores - laas-service

    Person(canal, "Canal Digital / Alianza", "Solicita operaciones")

    System_Ext(transfer, "transfer-service", "Transferencias")
    System_Ext(vault, "Vault / TM", "Core bancario")
    System_Ext(laasLead, "laas-lead-service", "Ofertas")
    System_Ext(kyc, "kyc-service", "KYC / Facephi")
    System_Ext(ld, "LaunchDarkly", "Flags")
    System_Ext(sqsIn, "SQS (consumers)", "Schedule, Closure, Activation")
    System_Ext(sqsOut, "SNS / EventBridge", "Eventos publicados")
    System_Ext(dynamo, "DynamoDB", "Idempotencia")
    System_Ext(datadog, "Datadog", "Observabilidad")

    Container_Boundary(svc, "laas-service") {
        Container(laasCtrl, "Laas Controller", "NestJS", "POST /laas/disbursement, GET /laas/active-credit, GET /laas, GET /laas/installments")
        Container(simCtrl, "Simulation Controller", "NestJS", "GET /laas/accounts/repayment-plans, GET /laas/accounts/repayment-schedules")
        Container(disbHandler, "GenerateDisbursementHandler", "CQRS Command", "Orquesta desembolso completo")
        Container(simService, "LaasOfferBaseService", "Service", "Fetch ofertas, simulación, cálculos")
        Container(consumers, "Event Consumers", "SQS Listeners", "AccountUpdate, Schedule, Closure")
        Container(lending, "LendingService", "Global Service", "Cliente, KYC, blacklist, balance, eventos, cache")
        Container(repo, "Repositories", "TypeORM", "loan, installment, customer_cache")
        ContainerDb(db, "PostgreSQL", "e_laas", "Créditos, cuotas, cache")
    }

    Rel(canal, laasCtrl, "HTTP")
    Rel(canal, simCtrl, "HTTP")
    Rel(laasCtrl, disbHandler, "CommandBus")
    Rel(disbHandler, lending, "Validaciones")
    Rel(disbHandler, transfer, "L2P / Reversal", "HTTP")
    Rel(disbHandler, repo, "Persiste crédito")
    Rel(disbHandler, sqsOut, "Publica eventos")
    Rel(disbHandler, dynamo, "Idempotencia")
    Rel(simCtrl, simService, "Planes y schedules")
    Rel(simService, laasLead, "GET ofertas", "HTTP")
    Rel(simService, vault, "POST simulate", "HTTP")
    Rel(simService, ld, "Config canal", "SDK")
    Rel(consumers, repo, "Actualiza crédito/cuotas")
    Rel(consumers, vault, "Cierre cuenta", "HTTP")
    Rel(sqsIn, consumers, "Mensajes")
    Rel(repo, db, "SQL")
    Rel(lending, kyc, "Facephi/RENAP")
    Rel(lending, datadog, "Logs/métricas")
```

## 9. Diagramas de Secuencia (flujos críticos)

### 9.1 Desembolso de crédito — `POST /laas/disbursement`

```mermaid
sequenceDiagram
    autonumber
    participant Cliente as Canal Digital
    participant API as laas-service
    participant LD as LaunchDarkly
    participant KYC as kyc-service (Facephi)
    participant Authz as authz-service
    participant Lead as laas-lead-service
    participant Transfer as transfer-service
    participant Bank as bank-balance-service
    participant DB as PostgreSQL (e_laas)
    participant Bus as Event bus (SNS)

    Cliente->>API: POST /laas/disbursement (customer-id, principal, frequency, repaymentCount, selfie)
    API->>LD: laas-enable-disbursement
    alt Kill switch apagado
        API-->>Cliente: Error (desembolso deshabilitado)
    else Habilitado
        API->>KYC: Validar identidad (Facephi)
        KYC-->>API: Identidad validada
        API->>Authz: Verificar blacklist (dpiHash)
        Authz-->>API: Cliente no restringido
        API->>DB: Verificar crédito activo existente
        alt Ya tiene crédito activo
            API-->>Cliente: Error (crédito activo existente)
        else Sin crédito activo
            API->>LD: laas-disbursement-timeout (5 min)
            API->>Lead: GET /lead/laas/offers (validar oferta)
            Lead-->>API: Oferta válida
            API->>DB: INSERT loan (status=PENDING)
            API->>Transfer: POST /v2/transfer (L2P)
            alt Transferencia exitosa
                Transfer-->>API: transferId
                API->>DB: UPDATE loan (status=OPEN, disbursement_transfer_id)
                API->>Bus: Loan.TMAccountActivation
                API->>Bus: Loan.DeactivateLead
                API->>Bus: Loan.GeneratePromissoryNote + Feic
                API->>Bus: NotificationEvent (SMS)
                API-->>Cliente: Desembolso exitoso
            else Transferencia fallida
                API->>Bank: GET saldo del cliente
                alt Saldo cambió (fondos movidos)
                    API->>Transfer: POST /v2/transfer (L2P-REVERSAL)
                    API->>DB: UPDATE loan (status=REVERSED)
                else Saldo no cambió
                    API->>DB: UPDATE loan (status=CANCELLED)
                end
                API-->>Cliente: Error de desembolso
            end
        end
    end
```

### 9.2 Simulación de planes de pago — `GET /laas/accounts/repayment-plans`

```mermaid
sequenceDiagram
    autonumber
    participant Cliente as App / BFF
    participant API as laas-service (simulation)
    participant LD as LaunchDarkly
    participant Lead as laas-lead-service
    participant Vault as Vault / TM

    Cliente->>API: GET /laas/accounts/repayment-plans (customer-id, channel?)
    API->>LD: laas-channels-configurations
    LD-->>API: Config del canal (fee, amount, maxTermArray)
    API->>Lead: GET /lead/laas/offers (customer-id, channel?)
    Lead-->>API: Ofertas [{frequency, minAmount, maxAmount, finalFee, maxInstallments}]
    loop Por cada frecuencia habilitada
        API->>API: Calcular fees y totalDue
        API->>API: Construir contractConfig (calculadora)
        API->>Vault: POST /v1/contracts:simulate
        Vault-->>API: NDJSON con NANOLOAN_REPAYMENT_SCHEDULE
        API->>API: Parsear y generar desglose (1, 2, 4, 6, 8 cuotas)
    end
    API-->>Cliente: Planes de pago por frecuencia
```

## 10. Modelo de Datos (conceptual / ER)

Schema propio: `e_laas`. Contiene las tablas del crédito, cuotas y cache de cliente.

```mermaid
erDiagram
    LOAN {
        int id PK "GENERATED ALWAYS AS IDENTITY"
        varchar loan_id UK "NOT NULL"
        varchar customer_id "NOT NULL"
        varchar external_id
        varchar check_id
        varchar dpi_hash
        varchar tm_product_id
        varchar tm_product_version_id
        varchar tm_account_id
        varchar dl_trace_id
        varchar principal
        int repayment_count "DEFAULT 0"
        enum frequency "NOT NULL (weekly/fortnightly/monthly)"
        varchar upfront_fee_percentage
        varchar upfront_fee_percentage_base
        varchar currency
        varchar disbursement_transfer_id
        timestamptz disbursement_at
        timestamptz closed_at
        enum status "NOT NULL DEFAULT PENDING"
        boolean is_delinquency "DEFAULT false"
        varchar dpd_bucket
        varchar dpd_count
        boolean write_off "DEFAULT false"
        boolean is_active "DEFAULT true"
        varchar disbursement_channel
        varchar source_channel
        varchar description
        timestamptz created_at "DEFAULT now()"
        timestamptz updated_at "DEFAULT now()"
    }

    INSTALLMENT {
        int id PK "GENERATED ALWAYS AS IDENTITY"
        varchar loan_id FK "NOT NULL"
        varchar customer_id "NOT NULL"
        varchar external_id
        varchar tm_account_id "NOT NULL"
        varchar tm_request_id
        int number "NOT NULL"
        varchar amount "NOT NULL"
        varchar upfront_fee_due "NOT NULL"
        varchar upfront_fee_vat_due
        varchar delinquency_fee_due
        varchar delinquency_fee_vat_due
        varchar principal_due "NOT NULL"
        varchar interest_due "NOT NULL"
        timestamp payment_date "NOT NULL"
        timestamp payment_at
        varchar payment_transfer_id
        boolean is_delinquency_pay "DEFAULT false"
        varchar currency "NOT NULL"
        enum status "DEFAULT UPCOMING"
        timestamptz created_at "DEFAULT now()"
        timestamptz updated_at "DEFAULT now()"
    }

    CUSTOMER_CACHE {
        varchar dpi_hash PK
        varchar renap_full_name "NOT NULL"
        timestamptz created_at "DEFAULT now()"
        timestamptz updated_at "DEFAULT now()"
    }

    LOAN ||--o{ INSTALLMENT : "tiene cuotas"
```

### Índices

- `UNIQUE (dpi_hash, is_active) WHERE (is_active = true)` en `loan` — solo un crédito activo por cliente.
- `INDEX (tm_account_id)` en `loan` — búsqueda por cuenta TM.
- `loan_id` en `loan` — UNIQUE, clave primaria de negocio.

### Ciclo de vida del crédito (estados)

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /laas/disbursement
    PENDING --> OPEN: Transferencia exitosa
    PENDING --> CANCELLED: Error sin cambio de saldo
    PENDING --> REVERSED: Error con reversal ejecutado
    OPEN --> PENDING_CLOSURE: TM notifica pre-cierre
    PENDING_CLOSURE --> CLOSED: LOAN.Closure
    OPEN --> OPEN: Loan.RepaymentSchedule (crea cuotas)
    CANCELLED --> [*]
    REVERSED --> [*]
    CLOSED --> [*]
```

## 11. Decisiones y Alternativas Descartadas

### Decisión principal

Crear un solo servicio `laas-service` que combina originación/desembolso (de `loan-service`) y simulación (de `loan-simulation-service`) en un único proceso con módulos internos, eliminando toda la lógica de LOC y DL.

### Alternativas descartadas

| Alternativa | Motivo de descarte |
|---|---|
| Mantener simulación como servicio separado (`laas-simulation-service`) | Genera latencia HTTP innecesaria; config de Vault duplicada; más servicios que operar para un módulo stateless. |
| Clonar `loan-service` completo | Incluiría código de LOC y DL que no aplica; complejidad innecesaria. |
| Migrar datos de créditos existentes | Alto riesgo de inconsistencia; créditos viejos se cierran naturalmente en DL. |
| Usar el mismo product ID de Vault que DL | Acoplamiento con el Smart Contract de DL; se usa product ID propio de LaaS. |
| Compartir feature flags con DL | Un kill switch compartido significa que apagar DL apaga cuotas. Flags propios con prefijo `laas-`. |

## 12. Riesgos y Mitigaciones

| Riesgo | Impacto | Probabilidad | Mitigación |
|---|---|---|---|
| Fallo en transfer-service durante desembolso | Pérdida de fondos del cliente | Media | Lógica de reversal: detectar cambio de saldo y ejecutar L2P-REVERSAL automáticamente. |
| Duplicidad de desembolso por retry del cliente | Crédito doble para el mismo cliente | Media | Idempotencia DynamoDB + timeout de 5 min + índice único parcial. |
| Fallo de Vault/TM en simulación | Simulación no disponible | Baja | Error claro al cliente; no afecta desembolsos existentes (módulos independientes). |
| Consumers pierden mensajes | Cuotas no creadas o crédito no cerrado | Baja | DLQ configurada; idempotencia por consumer; alertas en DLQ > 0. |
| Coordinación con plataforma para infra | Retrasos en colas/IAM/despliegue | Media | Abrir PRs de infra desde día 1; feature flag permite operar sin corte. |
| Facephi no disponible | No se puede desembolsar | Baja | Flag `laas-enable-facephi` para deshabilitar temporalmente (solo en emergencia). |

## 13. Plan de Implementación y Rollout

### Fase 1 — Configuraciones y DB (~8 pts)
- Repo, config base, pipeline CI, esqueleto de módulos.
- Schema `e_laas` + migraciones + entidades TypeORM.
- Variables de entorno, EventProducer/Consumer, SDK LaunchDarkly.

### Fase 2 — Infraestructura de adapters (~6 pts)
- Adapters HTTP: customer, KYC, authz, bank-balance, lead, transfer, vault.
- CryptoUtility + publicación de eventos genérica.

### Fase 3 — Feature Flags (~3 pts)
- Flags `laas-enable-disbursement`, `laas-enable-facephi`, `laas-disbursement-timeout`, `laas-enable-disbursement-reversal`, `laas-channels-configurations`.

### Fase 4 — Módulo Simulation (~19 pts)
- Controller + adapters (Vault simulate, lead offers).
- Calculadora de contrato + parser NDJSON + cálculos financieros.
- Handlers de planes y schedules.

### Fase 5 — Módulo Laas Core (~12 pts)
- Controller + `GenerateDisbursementHandler` completo.
- Handlers de consulta (active-credit, query, installments).
- Publicación de eventos post-desembolso.

### Fase 6 — Consumers (~6 pts)
- Consumer AccountUpdate + Schedule + Closure.
- Idempotencia DynamoDB + filtro `lendingProduct`.

### Fase 7 — Pruebas (~13 pts)
- Unit tests: desembolso, reversal, flags, consumers, simulación.
- Integración: flujo completo con mocks + testcontainers.

### Fase 8 — Infraestructura y Corte (~16 pts)
- Helm charts, colas SQS, EventBridge, DynamoDB, IAM, secrets.
- Despliegue a staging + validación E2E contra Vault real.
- Corte de tráfico con rollback por flag.

**Total estimado:** ~83 story points (~90h, 3 semanas).

## 14. Observabilidad y Métricas de Éxito

### Métricas de negocio

| Métrica | Descripción |
|---|---|
| `laas.disbursements.total` | Desembolsos intentados |
| `laas.disbursements.success` | Desembolsos exitosos (status=OPEN) |
| `laas.disbursements.cancelled` | Desembolsos cancelados |
| `laas.disbursements.reversed` | Reversals ejecutados |
| `laas.credits.closed` | Créditos cerrados |
| `laas.simulation.requests` | Simulaciones solicitadas |

### Métricas técnicas

| Métrica | Umbral sugerido |
|---|---|
| `laas.disbursement.latency_ms` | p95 < 3000ms |
| `laas.simulation.latency_ms` | p95 < 2000ms |
| `laas.transfer.error_rate` | Alerta > 2% |
| `laas.consumer.processing_time_ms` | p95 < 5000ms |
| `laas.dlq_messages` | Alerta si > 0 |
| `laas.reversal.count` | Alerta si crece sostenidamente |

### Alertas mínimas

- Error rate por endpoint > 1% durante 5 minutos.
- DLQ con mensajes > 0.
- Reversals > umbral configurado.
- Latencia p95 fuera de umbral.
- Kill switch activado (evento operativo).

## 15. Costeo (resumen)

| Rubro | Impacto esperado | Supuestos |
|---|---|---|
| Compute (pods) | Bajo/medio | 2-3 réplicas por ambiente; sizing equivalente al actual |
| PostgreSQL (schema `e_laas`) | Bajo | Solo créditos nuevos; sin migración |
| SQS (3 colas + DLQ) | Bajo | Volumen equivalente al actual |
| DynamoDB (idempotencia) | Bajo | 2 tablas pequeñas |
| Vault/TM (simulación) | Sin costo adicional | API ya existente; mismo cluster |
| Datadog | Bajo/medio | Proporcional al volumen |
| Ahorro operativo | Alto | Independencia de DL |

## 16. Checklist de Atributos de Calidad

Ver [`checklist-apendice-A.md`](checklist-apendice-A.md) para las respuestas completas.

## 17. Referencias

- ADR asociado: [`ADR-20260803-laas-service-originacion-simulacion.md`](ADR-20260803-laas-service-originacion-simulacion.md)
- Checklist: [`checklist-apendice-A.md`](checklist-apendice-A.md)
- Diseño de separación: `laas-service/diseno-separacion-zigi-cuotas-laas.md`
- Diseño técnico: `laas-service/diseno-tecnico-laas-service.md`
- Plan de sprint: `laas-service/plan-sprint-laas-service.md`
- Endpoint alianzas: `laas-service/otros/endpoint-disbursement-alliance.md`
