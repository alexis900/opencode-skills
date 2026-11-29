# Plan de remediación

> Se redacta después de la auditoría y antes de tocar código. Requiere aprobación explícita.
> Una entrada por hallazgo o por grupo de hallazgos con la misma causa raíz.

## Contexto

- Origen: `<informe de auditoría y commit revisado>`
- Alcance del plan: `<IDs incluidos y excluidos>`
- Responsable de la aprobación: `<persona o rol>`
- Ventana propuesta: `<fechas>`

## Resumen

| Orden | ID | Título | Severidad | Confianza | Esfuerzo | Depende de |
|---|---|---|---|---|---|---|
| 1 | `SE-001` | `<título>` | `<banda>` | `<nivel>` | `<bajo/medio/alto>` | `<—>` |

Ordenar por riesgo reducido por unidad de esfuerzo, respetando dependencias técnicas. Un hallazgo
CRITICAL confirmado va primero aunque sea caro.

## Detalle por entrada

### `SE-001` — `<título>`

**Prioridad.** `<inmediata / 7 días / 30 días / mantenimiento>` y el motivo.

**Causa raíz.** `<el defecto estructural, no la manifestación>`.

**Cambios necesarios.**

- `<archivo o módulo>`: `<qué cambia y por qué>`.
- Migración de datos: `<ninguna / expand-contract / pasos>`.
- Configuración o infraestructura: `<ninguna / cambio concreto>`.

**Dependencias.** `<otros hallazgos, despliegues, ventanas, decisiones de producto>`.

**Pruebas.**

| Prueba | Tipo | Criterio de éxito |
|---|---|---|
| `<nombre>` | `<negativa / autorización / concurrencia / regresión>` | `<falla antes, pasa después>` |

**Criterios de aceptación.**

1. `<comportamiento verificable>`
2. `<prueba de regresión en CI>`
3. `<sin cambio de comportamiento para usuarios legítimos>`
4. `<el hallazgo ya no es reproducible con los pasos del informe>`

**Riesgos de regresión.**

- `<compatibilidad, rendimiento, migración, experiencia de usuario>`
- `<control que podría debilitarse al tocar este código>` y cómo se comprueba.

**Rollback.** `<cómo se revierte sin dejar datos inconsistentes>`.

**Verificación posterior.** `<quién, con qué evidencia, en qué commit>`.

## Orden de ejecución

1. `<bloque 1: hallazgos independientes>`
2. `<bloque 2: depende de migración>`
3. `<bloque 3: cambios estructurales con su propia revisión>`

## Fuera de alcance

- `<hallazgos aceptados con su justificación>`
- `<mejoras de hardening no vinculadas a un hallazgo>`

## Aprobación

| Campo | Valor |
|---|---|
| Plan aprobado por | `<nombre>` |
| Fecha | `<AAAA-MM-DD>` |
| Cambios autorizados | `<implementar / solo revisar / pospuesto>` |
| Restricciones | `<sin commits, sin despliegue, rama concreta>` |
