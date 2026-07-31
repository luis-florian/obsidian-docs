# Conectar un Bucket S3 con un Trigger a Lambda

## ¿Para qué sirve?

Cuando necesitas que al subir un archivo a un bucket S3, se dispare automáticamente una Lambda que lo procese.

## ¿Dónde se configura?

El archivo clave es:

```
app/stacks/s3_lambda/main.tf
```

## Prerrequisitos

- El bucket S3 ya debe existir (ver tutorial "Crear un nuevo Bucket S3").
- La Lambda ya debe estar desplegada (se despliega desde el repo del microservicio, no desde este repo de infra).

---

## Paso 1: Agregar el módulo de trigger

En `app/stacks/s3_lambda/main.tf`, agregar al final:

```hcl
module "s3_lambda_mi_proceso" {
  source = "../../modules/s3_lambda"

  bucket_id = var.mi_bucket_id
  filter = [
    {
      lambda_name = "${var.mi_lambda_name}-${var.environment}"
      prefix      = "uploads/"
      suffix      = ".csv"
    },
  ]
}
```

Esto significa: cuando se suba un archivo con prefijo `uploads/` y sufijo `.csv` al bucket, se invoca la lambda.

## Paso 2: Declarar las variables

En `app/stacks/s3_lambda/variables.tf`, agregar:

```hcl
variable "mi_bucket_id" {
  type        = string
  description = "El ID del bucket que dispara la lambda"
}

variable "mi_lambda_name" {
  type        = string
  description = "Nombre de la lambda que procesa los archivos"
  default     = "mi-lambda-processor"
}
```

> El `default` del nombre de la lambda debe coincidir con el nombre real de la función Lambda en AWS (sin el sufijo del environment, ese se agrega automáticamente).

## Paso 3: Conectar el output del bucket con el tfvars

En `app/stacks/s3_lambda/tfvars/base.tfvars`, agregar:

```ruby
mi_bucket_id = <%= output('statics.mi_bucket_name') %>
```

> Usa el output del bucket que creaste en el stack `statics`.

---

## Ejemplo real (LaaS)

```hcl
module "s3_lambda_eagle_laas_flows" {
  source = "../../modules/s3_lambda"

  bucket_id = var.eagle_laas_flows_bucket_id
  filter = [
    {
      lambda_name = "${var.laas_create_alliances_lambda_name}-${var.environment}"
      prefix      = "alliances/"
      suffix      = ".csv"
    },
  ]
}
```

Con variables:

```hcl
variable "eagle_laas_flows_bucket_id" {
  type        = string
  description = "The name of the bucket where files will be uploaded for the mass creation of alliances and branches"
}

variable "laas_create_alliances_lambda_name" {
  type        = string
  description = "The name of the lambda that will process the mass creation of alliances and branches"
  default     = "laas-alliance-batch-processor"
}
```

---

## Notas importantes

- **prefix**: Es la carpeta dentro del bucket que activa el trigger. Solo archivos subidos a esa carpeta disparan la lambda.
- **suffix**: Filtra por extensión. Normalmente `.csv` o `.json`.
- **Múltiples triggers**: Puedes tener varios objetos dentro de `filter` si un mismo bucket necesita disparar diferentes lambdas según la carpeta o extensión.
- **La lambda debe existir**: Si la lambda no está desplegada en AWS, el `terraform apply` va a fallar. Asegurate de que ya esté creada antes de hacer el deploy de infra.
- **Nombre de la lambda**: El formato es `{nombre}-{environment}`. El `default` de la variable solo lleva la parte sin environment.

## Flujo resultante

```
Alguien/Algo sube archivo.csv a s3://mi-bucket-dev/uploads/archivo.csv
    ↓
S3 detecta el evento ObjectCreated
    ↓
S3 invoca la Lambda "mi-lambda-processor-dev"
    ↓
La Lambda recibe el evento con la info del archivo y lo procesa
```
