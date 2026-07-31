# Crear una Cola SQS conectada a EventBridge

## ¿Para qué sirve?

Cuando un microservicio publica un evento al bus de EventBridge y necesitas que otro microservicio lo consuma a través de una cola SQS.

## ¿Dónde se configura?

Todo está en el stack:

```
app/stacks/event_driven/
```

Se tocan 4 archivos:

| Archivo | Qué se agrega |
|---------|---------------|
| `sqs.tf` | La cola SQS |
| `rules.tf` | La regla de EventBridge (filtra el evento) |
| `targets.tf` | El target que conecta la regla con la cola |
| `variables.tf` | La variable con el nombre de la cola |
| `outputs.tf` | Los outputs (nombre y ARN de la cola) |

---

## Paso 1: Declarar la variable

En `app/stacks/event_driven/variables.tf`, agregar:

```hcl
variable "mi_evento_sqs_name" {
  default = "mi-servicio-evento"
}
```

> El nombre de la cola SQS. Usa el formato `{servicio}-{evento}` o `{servicio}-{accion}`.

## Paso 2: Crear la regla de EventBridge

En `app/stacks/event_driven/rules.tf`, agregar:

```hcl
module "mi_evento_rule" {
  source           = "../../modules/eventbridge_rule"
  rule_name        = "mi_evento_rule"
  bus_name         = var.zigi_bus_name
  rule_description = "Rule for mi servicio evento events"
  event_pattern = {
    detail = {
      type = [
        "MiServicio.AlgoPaso",
      ]
    }
  }
  tags       = { squad = local.squad.mi_squad }
  depends_on = [module.zigi_bus]
}
```

> `event_pattern.detail.type` es el tipo de evento que publica el microservicio productor. Debe coincidir exactamente.

## Paso 3: Crear la cola SQS

En `app/stacks/event_driven/sqs.tf`, agregar:

```hcl
module "mi_evento_sqs" {
  source        = "../../modules/sqs"
  sqs_name      = var.mi_evento_sqs_name
  enable_dl_que = true
  consumer_arn  = ["${local.roleArnPrefix}mi-servicio-consumidor"]
  producer_arn = [
    module.mi_evento_rule.arn,
  ]

  enable_contingency = local.has_contingency
  providers = {
    aws.service     = aws.service
    aws.contingency = aws.contingency
  }
}
```

> `consumer_arn`: Es el IAM role del pod en EKS que consume los mensajes. El formato es `eagle-{env}-eks-cluster-{nombre-del-servicio}`. Solo pon la parte final del nombre del servicio.

> `producer_arn`: Es el ARN de la regla de EventBridge (la que creaste en el paso anterior).

## Paso 4: Crear el target

En `app/stacks/event_driven/targets.tf`, agregar:

```hcl
module "mi_evento_target" {
  source      = "../../modules/eventbridge_target"
  bus_name    = var.zigi_bus_name
  rule_name   = module.mi_evento_rule.name
  rule_arn    = module.mi_evento_rule.arn
  target_arn  = module.mi_evento_sqs.sqs_arn
  target_name = var.mi_evento_sqs_name
  input_path  = "$.detail"
  depends_on = [
    module.mi_evento_rule,
    module.mi_evento_sqs
  ]
  providers = {
    aws.service     = aws.service
    aws.contingency = aws.contingency
  }
}
```

> `input_path = "$.detail"` significa que solo el contenido de `detail` llega a la cola, no todo el envelope de EventBridge.

## Paso 5: Exponer los outputs

En `app/stacks/event_driven/outputs.tf`, agregar:

```hcl
output "mi_evento_sqs_name" {
  value = var.mi_evento_sqs_name
}

output "mi_evento_sqs_arn" {
  value = module.mi_evento_sqs.sqs_arn
}
```

---

## Ejemplo real (LaaS Repayment)

```hcl
# variables.tf
variable "laas_repayment_scheduled_payment_sqs_name" {
  default = "laas-repayment-scheduled-payment"
}

# rules.tf
module "laas_repayment_scheduled_payment_rule" {
  source           = "../../modules/eventbridge_rule"
  rule_name        = "laas_repayment_scheduled_payment_rule"
  bus_name         = var.zigi_bus_name
  rule_description = "Rule for laas repayment scheduled payment events"
  event_pattern = {
    detail = {
      type = ["Laas.RepaymentScheduledPayment"]
    }
  }
  tags       = { squad = local.squad.laas }
  depends_on = [module.zigi_bus]
}

# sqs.tf
module "laas_repayment_scheduled_payment_sqs" {
  source        = "../../modules/sqs"
  sqs_name      = var.laas_repayment_scheduled_payment_sqs_name
  enable_dl_que = true
  consumer_arn  = ["${local.roleArnPrefix}laas-repayment"]
  producer_arn  = [module.laas_repayment_scheduled_payment_rule.arn]

  enable_contingency = local.has_contingency
  providers = {
    aws.service     = aws.service
    aws.contingency = aws.contingency
  }
}

# targets.tf
module "laas_repayment_scheduled_payment_target" {
  source      = "../../modules/eventbridge_target"
  bus_name    = var.zigi_bus_name
  rule_name   = module.laas_repayment_scheduled_payment_rule.name
  rule_arn    = module.laas_repayment_scheduled_payment_rule.arn
  target_arn  = module.laas_repayment_scheduled_payment_sqs.sqs_arn
  target_name = var.laas_repayment_scheduled_payment_sqs_name
  input_path  = "$.detail"
  depends_on  = [
    module.laas_repayment_scheduled_payment_rule,
    module.laas_repayment_scheduled_payment_sqs
  ]
  providers = {
    aws.service     = aws.service
    aws.contingency = aws.contingency
  }
}

# outputs.tf
output "laas_repayment_scheduled_payment_sqs_name" {
  value = var.laas_repayment_scheduled_payment_sqs_name
}

output "laas_repayment_scheduled_payment_sqs_arn" {
  value = module.laas_repayment_scheduled_payment_sqs.sqs_arn
}
```

---

## Notas importantes

- **consumer_arn**: Es el nombre del service account del pod que consume la cola. NO es el nombre de la cola. Ejemplo: si tu microservicio se llama `laas-repayment`, el consumer es `laas-repayment`.
- **event_pattern.detail.type**: Debe coincidir exactamente con lo que publica el microservicio productor. Convención: `{Dominio}.{Evento}` en PascalCase.
- **enable_dl_que**: Siempre en `true`. Crea una Dead Letter Queue donde van los mensajes que fallan después de 5 intentos.
- **enable_contingency**: Siempre en `true` (usa `local.has_contingency`). Replica la cola en la región de contingencia.
- **input_path**: Casi siempre es `"$.detail"`. Solo cambiarlo si necesitas el envelope completo de EventBridge.
- **Nombre del módulo del target**: Usar sufijo `_target` para diferenciarlo del módulo de la SQS (ej: `mi_evento_target` no `mi_evento_sqs`).

## Flujo resumido

```
Microservicio publica evento al bus "zigi_bus"
    ↓
EventBridge Rule filtra por detail.type
    ↓
Target envía el contenido de $.detail a la cola SQS
    ↓
Microservicio consumidor lee de la cola SQS
```
