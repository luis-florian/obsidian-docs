# Crear un nuevo Bucket S3

## ¿Dónde se crean los buckets?

El archivo principal es:

```
app/stacks/statics/main.tf
```

## ¿Qué hay que hacer?

Son 3 pasos: crear el bucket, exponer sus outputs, y declarar la variable.

---

## Paso 1: Agregar el módulo del bucket

En `app/stacks/statics/main.tf`, agregar un bloque al final:

```hcl
module "mi_nuevo_bucket" {
  source      = "../../modules/s3-bucket"
  bucket_name = "eagle-${var.mi_nuevo_bucket_name}-${var.environment}"

  append_random_suffix = false
  tags                 = { role = "storage", squad = local.squad.mi_squad }
  folder_names         = ["uploads", "processed"]
}
```

> `folder_names` son las carpetas que se crean automáticamente dentro del bucket. Pon las que necesite tu caso de uso.

## Paso 2: Exponer los outputs

En `app/stacks/statics/output.tf`, agregar:

```hcl
output "mi_nuevo_bucket_name" {
  value = module.mi_nuevo_bucket.bucket_name
}

output "mi_nuevo_bucket_kms_key" {
  value = module.mi_nuevo_bucket.bucket_kms_key_arn
}
```

> Estos outputs permiten que otros stacks (como `s3_lambda` o `secrets_manager`) referencien tu bucket.

## Paso 3: Declarar la variable

En `app/stacks/statics/variables.tf`, agregar:

```hcl
variable "mi_nuevo_bucket_name" {
  type        = string
  description = "Bucket para [descripción de tu caso de uso]"
  default     = "mi-nuevo-bucket"
}
```

> El nombre final del bucket será: `eagle-mi-nuevo-bucket-{environment}` (ej: `eagle-mi-nuevo-bucket-dev`).

---

## Paso opcional: Registrar el bucket en Secrets Manager

Si un microservicio necesita saber el nombre del bucket para subir o leer archivos, hay que agregarlo al secret `s3`.

En `app/stacks/secrets_manager/main.tf`, dentro del módulo `"s3"`, agregar las propiedades al JSON:

```hcl
miNuevoBucketName    = var.mi_nuevo_bucket_name
miNuevoBucketKmsKey  = var.mi_nuevo_bucket_kms_key
```

Y en `app/stacks/secrets_manager/tfvars/base.tfvars`:

```ruby
mi_nuevo_bucket_name = <%= output('statics.mi_nuevo_bucket_name') %>
mi_nuevo_bucket_kms_key = <%= output('statics.mi_nuevo_bucket_kms_key') %>
```

Y declarar las variables en `app/stacks/secrets_manager/variables.tf`:

```hcl
variable "mi_nuevo_bucket_name" {}
variable "mi_nuevo_bucket_kms_key" {}
```

---

## Notas importantes

- **Convención de nombre**: Siempre usar el formato `eagle-{nombre}-{environment}`.
- **append_random_suffix**: Siempre en `false` (para mantener nombres predecibles).
- **tags**: El tag `squad` es obligatorio. Usa el valor de `local.squad.tu_squad` o el nombre directo como string.
- **folder_names**: Son las carpetas iniciales. Si tu servicio sube a `uploads/`, ponelo acá.
- **KMS**: El módulo crea automáticamente una key KMS para encriptar el bucket. No necesitas configurar nada extra.
- **Outputs mínimos**: `bucket_name` y `bucket_kms_key_arn` son los que siempre se necesitan. Agrega `bucket_arn` solo si algún otro recurso lo requiere explícitamente.
