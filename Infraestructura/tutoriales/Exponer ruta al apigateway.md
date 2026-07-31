# Exponer una nueva ruta en el API Gateway

## ¿Dónde se agregan las rutas?

El archivo clave es `routes.v1.tf`, ubicado en:

```
app/stacks/api-gateway-http-routes/routes.v1.tf
```

> La mayoría de rutas están en `routes.v1.tf`. También existen `routes.v2.tf` y `routes.partners.tf` para casos específicos.

## ¿Qué hay que hacer?

Agregar un objeto a la lista `api_gateway_routes_all` con esta estructura:

```hcl
{
  "key"         : "v1-99"               # identificador único (correlativo)
  "method"      : "POST"                # GET, POST, PUT, DELETE, etc.
  "path"        : "/mi-servicio/algo"   # la ruta HTTP
  "integration" : "customer-id-header"  # tipo de integración
  "authorizer"  : "lambda"              # tipo de autorización
  "scope"       : ""                    # scope OAuth (opcional, casi siempre vacío)
}
```

Eso es todo lo que necesitas para exponer un endpoint.

## Ejemplo real

```hcl
{
    "key" : "v1-404",
    "method" : "GET"
    "path" : "/laas/offers/{id}"
    "integration" : "customer-id-header"
    "authorizer" : "lambda"
    "scope" : ""
},
```

## Notas importantes

- **key**: El número al final es un correlativo. Usa el siguiente al último existente en el archivo, o el que te indiquen.
- **path params**: Cuando hay parámetros de tipo path (no query), se agregan entre llaves `{}`. Ejemplo: `/laas/offers/{id}`.
- **Valores más comunes**: La mayoría de rutas usan `integration: "customer-id-header"` y `authorizer: "lambda"`.
- **integration**: Define cómo se transforma el request antes de llegar al backend. Las opciones más usadas son:
  - `customer-id-header` — agrega el `customer-id` y `external-id` como headers (la más común).
  - `generic-integration` — pasa el request tal cual, sin modificar.
  - `get-by-customer-id` — agrega el `customerId` del authorizer al path.
- **authorizer**: Define cómo se autentica la petición. Los más comunes son:
  - `lambda` — authorizer custom (OAuth0), el estándar para rutas de la app.
  - `jwt` — validación JWT directa (machine-to-machine).
  - `NONE` — sin autenticación (solo para test-automation o endpoints públicos).
