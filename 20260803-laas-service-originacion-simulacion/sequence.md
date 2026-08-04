# Diagramas de Secuencia — laas-service

Diagramas de secuencia detallados para todos los flujos del servicio.

## 1. Desembolso por alianza — `POST /laas/disbursement` (canal alianza)

```mermaid
sequenceDiagram
    autonumber
    participant Alianza as Canal Alianza
    participant API as laas-service
    participant LD as LaunchDarkly
    participant Commerce as merchant-service
    participant DB as PostgreSQL (e_laas)
    participant Link as merchant-service (link)
    participant Disb as GenerateDisbursementHandler
    participant Transfer as transfer-service
    participant Pay as payment-manager-service
    participant Notif as notification-service
    participant Email as loan-reporting-service

    Alianza->>API: POST /laas/disbursement (customer-id, principal, frequency, merchantId, disbursementChannel)
    API->>LD: laas-channels-configurations (validar canal)
    alt Canal no válido
        API-->>Alianza: 400 Bad Request
    else Canal válido
        API->>Commerce: GET /merchant/commerce (merchantId)
        Commerce-->>API: commerceId, customerId, name
        API->>DB: Buscar branch activa por commerceId
        alt Sin sucursal activa
            API-->>Alianza: Error LoanAlliance.BranchNotFound
        else Sucursal encontrada
            alt paymentLinkRef presente (flujo Link)
                API->>Link: GET /merchant/payment-link (validar)
                Link-->>API: linkIsValid, paymentLinkId
            end
            API->>Disb: Ejecutar desembolso completo
            Note over Disb: (Facephi, blacklist, transfer, persistencia, eventos)
            Disb-->>API: loanId, datos del crédito
            API->>DB: INSERT transaction (status=DISBURSED)
            API->>Pay: POST /payment-manager/payment/commerce
            Pay-->>API: authorizationCode, receiptDate
            API->>Notif: SMS al comercio (evento bus)
            API->>Email: POST /loan-reporting/send-payment-notification
            API->>DB: UPDATE transaction (status=PAYMENT_COMPLETED)
            API-->>Alianza: {description, authorizationCode, receiptDate}
        end
    end
```

## 2. Consumer de schedule — `Loan.RepaymentSchedule`

```mermaid
sequenceDiagram
    autonumber
    participant TM as Thought Machine
    participant Queue as SQS loan-repayment-schedule
    participant API as laas-service
    participant DB as PostgreSQL (e_laas)

    TM->>Queue: Publica schedule (tmAccountId, repayments[])
    Queue->>API: Consumir mensaje
    API->>API: Validar lendingProduct = LOAN
    API->>DB: Buscar loan por tmAccountId
    DB-->>API: Loan encontrado
    API->>API: Parsear repayments[] del schedule
    loop Por cada cuota en el schedule
        API->>DB: INSERT installment (loanId, number, amount, fees, paymentDate, status=UPCOMING)
    end
    API-->>Queue: Mensaje procesado (ACK)
```

## 3. Consumer de cierre — `LOAN.Closure`

```mermaid
sequenceDiagram
    autonumber
    participant TM as Thought Machine
    participant Queue as SQS loan-closure
    participant API as laas-service
    participant Vault as Vault / TM
    participant Lead as laas-lead-service
    participant DB as PostgreSQL (e_laas)

    TM->>Queue: Publica accountId + currentStatus
    Queue->>API: Consumir mensaje
    API->>API: Validar currentStatus = ACCOUNT_STATUS_PENDING_CLOSURE
    API->>DB: Buscar loan por tmAccountId (status=PENDING_CLOSURE, isActive=true)
    API->>Vault: PUT /v1/accounts/{tmAccountId} (close)
    Vault-->>API: closingTimestamp
    API->>DB: UPDATE loan (status=CLOSED, isActive=false, closedAt)
    API-)Lead: Cerrar lead por dpiHash (async)
    API-->>Queue: Mensaje procesado (ACK)
```

## 4. Consumer de activación — `Lending.AccountUpdate`

```mermaid
sequenceDiagram
    autonumber
    participant TM as laas-account-service
    participant Queue as SQS lending-account-update
    participant API as laas-service
    participant DB as PostgreSQL (e_laas)

    TM->>Queue: Publica {loanId, tmAccountId, tmProductId, tmProductVersionId}
    Queue->>API: Consumir mensaje
    API->>API: Validar lendingProduct = LOAN
    API->>DB: Buscar loan por loanId
    API->>DB: UPDATE loan (tmAccountId, tmProductId, tmProductVersionId)
    API-->>Queue: Mensaje procesado (ACK)
```

## 5. Schedule detallado — `GET /laas/accounts/repayment-schedules`

```mermaid
sequenceDiagram
    autonumber
    participant Cliente as App / BFF
    participant API as laas-service (simulation)
    participant Lead as laas-lead-service
    participant Vault as Vault / TM

    Cliente->>API: GET /laas/accounts/repayment-schedules (customer-id, principal?, frequency?, installments?)
    API->>Lead: GET /lead/laas/offers (customer-id)
    Lead-->>API: Ofertas disponibles
    alt Sin parámetros (modo default)
        API->>API: Priorizar oferta zigi (fortnightly > monthly > weekly)
        API->>API: installments = min(2, maxInstallments)
    else Con parámetros completos
        API->>API: Buscar oferta que coincida con frequency
        API->>API: Validar principal <= maxAmount, installments <= maxInstallments
    else Parámetros incompletos
        API-->>Cliente: Error InvalidParameterCombination
    end
    API->>API: Construir contractConfig (calculadora)
    API->>Vault: POST /v1/contracts:simulate
    Vault-->>API: NDJSON con NANOLOAN_REPAYMENT_SCHEDULE
    API->>API: Parsear schedule + enriquecer con baseFee/baseTotalDue
    API-->>Cliente: {totalDue, fees, principal, installments, frequency, repaymentSchedule[]}
```
