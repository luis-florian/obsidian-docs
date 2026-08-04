# ADR-20260803-laas-service-originacion-simulacion

**Fecha:** 2026-08-03
**Estado:** [Propuesto]

## 1. Contexto

Zigi Cuotas depende de dos servicios de Digital Lending para su operación core:

- **`loan-service`** (DL): ejecuta el desembolso, administra el ciclo de vida del crédito (activación, schedule, cierre) y persiste en `e_loan`. Comparte código con LOC.
- **`loan-simulation-service`** (DL): simula planes de pago y schedules contra Vault/TM. Atiende a DL, LOC y LaaS en un mismo servicio.

**Problemas:**

- Incidentes en DL afectan cuotas y viceversa.
- Código de LOC (Línea de Crédito) convive sin razón con lógica de cuotas.
- La simulación vive en un servicio separado con configuración de Vault potencialmente inconsistente con la originación.
- El equipo de cuotas no tiene ownership del ciclo completo del crédito.
- Feature flags, product IDs y colas se comparten entre productos distintos.

**Requerimientos:**

- Independencia operativa total de DL para originación y simulación.
- Un solo servicio para todo el ciclo: simular → desembolsar → activar → cerrar.
- Eliminación de todo código de LOC y DL.
- Protección de fondos: reversal automático si la transferencia falla con cambio de saldo.
- Corte reversible por feature flag.

## 2. Decisión

Se crea **`laas-service`**, un servicio NestJS que combina dos módulos internos:

- **Módulo `laas`** (stateful): originación/desembolso, ciclo de vida del crédito (PENDING → OPEN → CLOSED), consumers de TM, consultas. Contribución desde `loan-service`.
- **Módulo `simulation`** (stateless): planes de pago y schedules detallados contra Vault/TM. Contribución desde `loan-simulation-service`.

**Decisiones clave:**

- **Schema propio `e_laas`:** tablas `loan`, `installment`, `customer_cache`. Sin datos migrados de DL.
- **Product ID propio:** Smart Contract de LaaS en TM, no el `nanoloan` de Credit Platform.
- **Feature flags con prefijo `laas-`:** kill switch propio, independiente de DL.
- **Idempotencia DynamoDB:** para consumers y transacción de desembolso.
- **Reversal automático:** si `transfer-service` falla pero el saldo del cliente cambió, se ejecuta L2P-REVERSAL.
- **Desembolso por alianzas:** incluido como flujo del endpoint `/laas/disbursement` con validación de canal, comercio, sucursal y pago al comercio.
- **CQRS:** CommandBus (desembolso, schedule, cierre) + QueryBus (consultas, simulación).
- **Modelo fee-based:** interés cero, negocio por comisión (upfront_fee_percentage).

**Endpoints:**

| Módulo | Endpoint | Descripción |
|---|---|---|
| `laas` | `POST /laas/disbursement` | Desembolso completo (estándar + alianzas) |
| `laas` | `GET /laas/active-credit` | Crédito activo del cliente |
| `laas` | `GET /laas` | Búsqueda por parámetros |
| `laas` | `GET /laas/installments` | Cuotas del crédito |
| `simulation` | `GET /laas/accounts/repayment-plans` | Planes por frecuencia |
| `simulation` | `GET /laas/accounts/repayment-schedules` | Schedule detallado |

## 3. Consecuencias

**Positivas:**

- **Independencia total:** LaaS tiene servicio, schema, flags y product ID propios.
- **Ciclo completo en un equipo:** simular → desembolsar → activar → cobrar → cerrar, todo bajo ownership de cuotas.
- **Menos latencia:** simulación y originación comparten proceso; sin HTTP interno.
- **Configuración consistente:** Vault productId/productVersionId compartido entre módulos (simulación produce lo que originación ejecuta).
- **Sin LOC:** código limpio, solo lógica de cuotas.
- **Protección de fondos:** reversal automático incorporado.
- **DL intacto:** cero cambios en servicios y schemas de Digital Lending.

**Negativas / trade-offs:**

- **Servicio de mayor tamaño:** combina dos responsabilidades (originación + simulación) que antes eran servicios separados.
- **Complejidad del desembolso:** maneja dinero real; requiere idempotencia y reversal robustos.
- **Tabla nueva vacía:** sin acceso a históricos de créditos (viven en DL).
- **Coordinación con plataforma:** colas, IAM, helm charts requieren PRs en repos de infra.
- **Acoplamiento temporal con nombre `NANOLOAN_REPAYMENT_SCHEDULE`:** hasta migrar al Smart Contract propio.

## 4. Alternativas Consideradas

- **Mantener simulación y originación en servicios separados:** genera latencia HTTP; configuración de Vault potencialmente inconsistente; más servicios que operar. **Descartada.**
- **Clonar `loan-service` completo (incluyendo LOC):** trae código innecesario; ownership confuso. **Descartada.**
- **Migrar créditos existentes de DL a LaaS:** alto riesgo; complejidad de migración de datos financieros; créditos viejos se cierran naturalmente. **Descartada.**
- **Usar product ID de Vault compartido con DL:** acoplamiento operativo; cambios en el Smart Contract de DL afectan cuotas. **Descartada.**
- **Compartir feature flags con DL:** un kill switch compartido significa dependencia mutua. **Descartada.**
- **No implementar reversal automático:** riesgo de pérdida de fondos del CSP cuando la transferencia falla pero mueve dinero. **Descartada.**

## 5. Plan de Implementación / Condiciones

**Fase 1 — Fundaciones (1 semana)**
- Repo + config + pipeline CI + esqueleto modular.
- Schema `e_laas` + migraciones + entidades.
- Adapters HTTP + feature flags + idempotencia.

**Fase 2 — Simulación (1.5 semanas)**
- Calculadora de contrato + parser NDJSON + cálculos financieros.
- Handlers de planes y schedules.
- Tests unitarios del módulo.

**Fase 3 — Desembolso y Ciclo de Vida (1.5 semanas)**
- `GenerateDisbursementHandler` completo con reversal.
- Consumers (activation, schedule, closure).
- Handlers de consulta.
- Tests unitarios e integración.

**Fase 4 — Infraestructura y Corte (1.5 semanas)**
- Helm charts, colas SQS, EventBridge, IAM, secrets.
- Despliegue staging + validación E2E.
- Corte de tráfico con rollback por flag.

**Total:** ~83 pts, ~3 semanas de desarrollo.

**Condiciones para corte:**
- E2E exitoso en staging (desembolso + simulación + consumers).
- Reversal validado contra cambio de saldo simulado.
- Dashboard operativo funcional.
- Feature flag de rollback configurado y probado.

## 6. Estado y Seguimiento

- **Estado actual:** [Propuesto]
- **Próximo paso:** revisión técnica formal
- **PR / ticket asociado:** pendiente
- **Criterios de aceptación centrales:** ciclo de vida completo (PENDING → OPEN → CLOSED); reversal funcional; simulación consistente con originación; cero código LOC.
