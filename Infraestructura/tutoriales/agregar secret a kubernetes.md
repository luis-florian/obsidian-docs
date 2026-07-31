# Agregar un nuevo Secret a Kubernetes

## ¿Qué se necesita?

Para que un microservicio consuma un secret, hay que hacer 3 cosas:

1. Crear el secret en AWS Secrets Manager (Terraform).
2. Crear el ExternalSecret que lo sincroniza a K8s (YAML).
3. Registrarlo en el ArgoCD ApplicationSet para que se despliegue.

---

## Paso 1: Crear el secret en AWS Secrets Manager

El archivo clave es:

```
app/stacks/secrets_manager/main.tf
```

Agregar un bloque de módulo al final del archivo:

```hcl
module "pagos-express" {
  source         = "../../modules/secrets_manager"
  name           = "pagos-express/creds"
  description    = "Secrets Manager for Pagos Express credentials"
  include_values = false

  multi_region_enabled = local.has_contingency
  replication_enabled  = true

  providers = {
    aws.service     = aws.service
    aws.contingency = aws.contingency
  }

  tags = {
    project = "tc"
  }
}
```

> Esto solo crea el contenedor vacío en AWS. Los valores reales se cargan después en la consola de AWS Secrets Manager.

## Paso 2: Crear el ExternalSecret para K8s

Crear un archivo YAML en:

```
app/stacks/k8s_manifests/ns_eagle/secrets/
```

El nombre sigue el patrón: `XX-nombre-del-secret.yaml` (el número es correlativo).

Ejemplo: `34-pagos-express-creds.yaml`

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: pagos-express-creds
  namespace: ${ namespace }
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: general-store
    kind: SecretStore
  target:
    name: pagos-express-creds
  data:
    - secretKey: apiKey
      remoteRef:
        key: "pagos-express/creds"
        property: apiKey
    - secretKey: apiSecret
      remoteRef:
        key: "pagos-express/creds"
        property: apiSecret
    - secretKey: urlBase
      remoteRef:
        key: "pagos-express/creds"
        property: urlBase
```

> `remoteRef.key` debe coincidir exactamente con el `name` que definiste en el módulo de Terraform (paso 1).

> Cada `property` corresponde a una key dentro del JSON del secret en AWS.

## Paso 3: Registrar en ArgoCD ApplicationSet

El archivo es:

```
app/modules/k8s-components/argocd/applications-set/infra-k8s.yaml
```

Agregar una entrada en la lista `elements`:

```yaml
- name: ${prefix}pagos-express-creds
  valueFile: helm/infra-k8s/${ environment }/pagos-express-creds.yaml
  syncWave: '1'
  namespace: ${ namespace }
```

> Colocarlo en orden alfabético o junto a secrets similares.

---

## Notas importantes

- **name del módulo Terraform**: Usa el formato `servicio/creds` o `servicio/params`. Este nombre es la key en AWS Secrets Manager.
- **include_values**: Casi siempre es `false`. Los valores se cargan manualmente en AWS.
- **multi_region_enabled + replication_enabled**: Siempre en `true` para que el secret se replique a la región de contingencia.
- **refreshInterval**: El ExternalSecret sincroniza cada 1h por defecto. Si el secret cambia en AWS, K8s lo refleja en máximo 1 hora.
- **secretStoreRef**: Siempre es `general-store` — ya está configurado para conectarse a AWS Secrets Manager.
- **El microservicio** consume el secret como variables de entorno o volumen montado, referenciando el nombre del `target.name` del ExternalSecret.

## Flujo resumido

```
Terraform crea el contenedor vacío en AWS Secrets Manager
    ↓
Se cargan los valores reales en la consola de AWS
    ↓
ExternalSecret (YAML) le dice a K8s: "sincronizá este secret desde AWS"
    ↓
ArgoCD despliega el ExternalSecret al cluster
    ↓
El microservicio consume el Secret de K8s normalmente
```
