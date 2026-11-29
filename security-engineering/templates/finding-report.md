# Informe de hallazgo

> Un fichero por hallazgo para todo lo que supere LOW. Sustituir `<...>`. Redactar en español.
> No incluir secretos, tokens, datos personales ni payloads armados: describirlos.

## Identificador

`SE-<nnn>` — `<título corto en una línea, en términos de impacto, no de patrón>`

## Clasificación

| Campo | Valor |
|---|---|
| Severidad | `<CRITICAL / HIGH / MEDIUM / LOW / INFO>` |
| CVSS 4.0 | `<puntuación> — <vector completo, o "no aplicable" con motivo>` |
| Justificación de la severidad | `<impacto de negocio y técnica que sostiene la banda>` |
| Confianza | `<Confirmado / Probable / Potencial / Descartado>` |
| Base de la confianza | `<reproducido / traza completa sin control mitigante / patrón sin verificar>` |
| CWE | `<CWE-nnn>` |
| ASVS | `<ASVS vX.Y.Z-a.b.c>` |
| Override de severidad | `<ninguno, o el motivo explícito>` |

## Componente afectado

- Repositorio y commit: `<url>@<SHA>`
- Componente / módulo: `<nombre>`
- Archivo y líneas: `<ruta:inicio-fin>`
- Versiones o despliegues afectados: `<si se conoce>`

## Evidencia

```<lenguaje>
<extracto mínimo de código, redactado>
```

Traza de datos:

1. **Origen:** `<punto de entrada y dato controlado por el atacante>`
2. **Transformaciones:** `<validaciones, middleware, mapeos>`
3. **Sumidero:** `<consulta, comando, render, escritura>`
4. **Efecto:** `<qué consigue el atacante>`

Controles revisados y ausentes: `<qué se comprobó que no bloquea el camino>`.

## Escenario de explotación

- Actor: `<anónimo / usuario autenticado / admin de tenant / servicio>`
- Precondiciones: `<rol, tenant, configuración, feature flag, versión>`
- Pasos: `<secuencia concreta, sin payload armado>`
- Resultado observado o esperado: `<datos, acción, efecto>`

## Impacto

- Técnico: `<confidencialidad, integridad, disponibilidad, alcance>`
- Negocio: `<datos afectados, obligaciones, reputación, coste>`
- Blast radius: `<un usuario / un tenant / todos los tenants / infraestructura>`

## Recomendación

- Cambio mínimo correcto: `<qué tocar y dónde>`
- Alternativa estructural si el cambio mínimo es un parche: `<diseño>`
- Qué **no** hacer: `<mitigaciones cosméticas o que rompen el control>`
- Esfuerzo estimado: `<bajo / medio / alto>`

## Pruebas realizadas

| Prueba | Comando | Resultado | Evidencia |
|---|---|---|---|
| `<nombre>` | `<comando>` | `<pass/fail/no ejecutada>` | `<resumen>` |

Si no se reprodujo: `<motivo y qué haría falta para confirmarlo>`.

## Estado

- Estado: `<abierto / en remediación / corregido pendiente de verificación / cerrado / aceptado>`
- Referencia al plan de remediación: `<ID o enlace>`
- Verificación: `<cómo se comprobará que ya no es reproducible>`
- Fecha de última actualización: `<AAAA-MM-DD>`
