# 20260803-laas-service-originacion-simulacion

## Resumen

Creación de `laas-service`, el servicio core de Zigi Cuotas (Lending as a Service) que combina la originación/desembolso de créditos (hoy en `loan-service` de DL), la simulación de planes de pago (hoy en `loan-simulation-service` de DL) y el desembolso por alianzas comerciales en un solo servicio propio de LaaS. El servicio opera con persistencia propia (schema `e_laas`), integra simulación contra Vault/TM, y administra el ciclo de vida completo del crédito de cuotas.

## Archivos incluidos

- `HLD-20260803-laas-service-originacion-simulacion.md` — Documento de diseño de alto nivel
- `ADR-20260803-laas-service-originacion-simulacion.md` — Registro de decisión arquitectónica
- `checklist-apendice-A.md` — Checklist de atributos de calidad respondido
- `sequence.md` — Diagramas de secuencia detallados de los flujos principales
- `components.md` — Vista C4 detallada de componentes internos

## Cómo reproducir

- Editar los archivos `.md` directamente
- Los diagramas están embebidos como bloques Mermaid en los documentos
- Para generar PDFs: `../../tools/generate-pdf.sh HLD-20260803-laas-service-originacion-simulacion.md` (igual para ADR)

## Decisión

- HLD: [Propuesto]
- ADR: [Propuesto]

## Referencias externas

- Diseño de separación: `laas-service/diseno-separacion-zigi-cuotas-laas.md`
- Diseño técnico: `laas-service/diseno-tecnico-laas-service.md`
- Plan de sprint: `laas-service/plan-sprint-laas-service.md`
- Endpoint alianzas: `laas-service/otros/endpoint-disbursement-alliance.md`
