# Componentes — laas-service

Vista detallada de componentes internos del servicio.

## Arquitectura modular

```mermaid
flowchart LR
    subgraph API["laas-service"]
        subgraph LaasModule["Módulo laas (stateful)"]
            LaasCtrl["Laas Controller<br/>POST /laas/disbursement<br/>GET /laas/active-credit<br/>GET /laas<br/>GET /laas/installments"]
            DisbHandler["GenerateDisbursementHandler"]
            ScheduleHandler["CreateRepaymentScheduleHandler"]
            ClosureHandler["ClosureLoanHandler"]
            ActivationHandler["UpdateLoanActivationDetailsHandler"]
            QueryHandlers["GetActiveLoan / GetLoan / GetInstallments"]
        end
        subgraph SimModule["Módulo simulation (stateless)"]
            SimCtrl["Simulation Controller<br/>GET /laas/accounts/repayment-plans<br/>GET /laas/accounts/repayment-schedules"]
            PlansHandler["GetLaasRepaymentPlansHandler"]
            SchedulesHandler["GetLaasRepaymentScheduleHandler"]
            OfferService["LaasOfferBaseService"]
            Calculator["GetLaasContractConfigUtils"]
            Parser["MapSimulateLaasContractData"]
        end
        subgraph Shared["shared/lending"]
            LendingSvc["LendingService<br/>(cliente, KYC, blacklist, balance, eventos, cache)"]
            Crypto["CryptoUtility"]
        end
        subgraph Consumers["Event Consumers"]
            AccountUpdateConsumer["Lending.AccountUpdate"]
            ScheduleConsumer["Loan.RepaymentSchedule"]
            ClosureConsumer["LOAN.Closure"]
        end
        Repos["Repositories<br/>(loan, installment, customer_cache)"]
        DB[("PostgreSQL<br/>e_laas")]
    end

    LaasCtrl --> DisbHandler
    LaasCtrl --> QueryHandlers
    DisbHandler --> LendingSvc
    DisbHandler --> Repos
    ScheduleHandler --> Repos
    ClosureHandler --> Repos
    ActivationHandler --> Repos
    QueryHandlers --> Repos
    Repos --> DB

    SimCtrl --> PlansHandler
    SimCtrl --> SchedulesHandler
    PlansHandler --> OfferService
    SchedulesHandler --> OfferService
    OfferService --> Calculator
    OfferService --> Parser

    AccountUpdateConsumer --> ActivationHandler
    ScheduleConsumer --> ScheduleHandler
    ClosureConsumer --> ClosureHandler
```

## Módulos y responsabilidades

| Módulo | Responsabilidad | Stateful |
|---|---|---|
| `laas` | Originación/desembolso + ciclo de vida del crédito + consultas | Sí (PostgreSQL) |
| `simulation` | Simulación de planes de pago y schedules contra Vault/TM | No (stateless) |
| `shared/lending` | Resolución de cliente, KYC, blacklist, balance, cache RENAP, eventos | Compartido |

## Endpoints HTTP

| Método | Endpoint | Módulo | Descripción |
|---|---|---|---|
| `POST` | `/laas/disbursement` | `laas` | Desembolso completo (estándar + alianzas) |
| `GET` | `/laas/active-credit` | `laas` | Crédito activo del cliente |
| `GET` | `/laas` | `laas` | Búsqueda de créditos por parámetros |
| `GET` | `/laas/installments` | `laas` | Cuotas del crédito |
| `GET` | `/laas/accounts/repayment-plans` | `simulation` | Planes de pago por frecuencia |
| `GET` | `/laas/accounts/repayment-schedules` | `simulation` | Schedule detallado con fechas |
| `GET` | `/healthz` | `app` | Health check |

## Event consumers

| Evento | Cola SQS | Módulo | Resultado |
|---|---|---|---|
| `Lending.AccountUpdate` | `lending-account-update` | `laas` | Actualiza loan con tmAccountId |
| `Loan.RepaymentSchedule` | `loan-repayment-schedule` | `laas` | Crea installments |
| `LOAN.Closure` | `loan-closure` | `laas` | Marca CLOSED, cierra en Vault, cierra lead |

## Event producers

| Evento | Trigger | Destino |
|---|---|---|
| `Loan.TMAccountActivation` | Desembolso exitoso | laas-account-service |
| `Loan.DeactivateLead` | Desembolso exitoso | laas-lead-service |
| `Loan.GeneratePromissoryNote` | Desembolso exitoso | loan-documentation-service |
| `Loan.GenerateFeic` | Desembolso exitoso | loan-documentation-service |
| `Loan.GenerateUserIdentification` | Desembolso exitoso | loan-documentation-service |
| `NotificationEvent.NotificationEventMade` | Desembolso exitoso | notification-service (SMS) |

## Feature flags

| Flag | Módulo | Descripción |
|---|---|---|
| `laas-enable-disbursement` | `laas` | Kill switch principal del desembolso |
| `laas-enable-facephi` | `laas` | Habilita validación biométrica |
| `laas-disbursement-timeout` | `laas` | Protección contra duplicados en 5 min |
| `laas-enable-disbursement-reversal` | `laas` | Habilita reversal automático |
| `laas-channels-configurations` | `simulation` + `laas` | Config dinámica por canal |

## Dependencias externas

| Dependencia | Módulo | Tipo | Uso |
|---|---|---|---|
| `transfer-service` | `laas` | HTTP | Transferencias L2P y L2P-REVERSAL |
| `customer-service` | `laas` | HTTP | Datos del cliente |
| `kyc-service` | `laas` | HTTP | Facephi + RENAP |
| `authz-service` | `laas` | HTTP | Blacklist |
| `bank-balance-service` | `laas` | HTTP | Saldo bancario (detección reversal) |
| `laas-lead-service` | `laas` + `simulation` | HTTP | Ofertas del cliente |
| Vault / TM | `laas` + `simulation` | HTTP | Simulación y cierre de cuenta |
| LaunchDarkly | ambos | SDK | Feature flags |
| PostgreSQL | `laas` | TypeORM | Persistencia |
| SQS / EventBridge | `laas` | AWS SDK | Consumers + producers |
| DynamoDB | `laas` | AWS SDK | Idempotencia |
| `merchant-service` | `laas` (alianzas) | HTTP | Info comercio y links |
| `payment-manager-service` | `laas` (alianzas) | HTTP | Pago al comercio |
| `loan-reporting-service` | `laas` (alianzas) | HTTP | Email de pago |
