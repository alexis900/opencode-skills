# Informe de auditoría de seguridad

> Plantilla. Sustituir los campos entre `<>`. Eliminar las notas de ayuda al entregar.
> Los informes se redactan en español; los identificadores, rutas y vectores CVSS no se traducen.

## 1. Identificación

| Campo | Valor |
|---|---|
| Proyecto / servicio | `<nombre>` |
| Repositorio | `<url o ruta>` |
| Commit revisado | `<SHA completo>` |
| Rama | `<rama>` |
| Entorno evaluado | `<código local / staging / producción — solo lectura>` |
| Fecha de inicio y fin | `<AAAA-MM-DD>` |
| Modo | `<Auditoría / Revisión de código / Modelado de amenazas / Verificación>` |
| Auditor | `<rol o agente>` |
| Autorización | `<referencia escrita al alcance; si no existe, indicar "revisión estática únicamente">` |

## 2. Alcance

- **Incluido:** `<componentes, rutas, módulos, infraestructura>`.
- **Excluido:** `<y el motivo>`.
- **Acciones permitidas:** `<solo lectura / compilación y pruebas locales / pruebas dinámicas autorizadas>`.
- **Datos tratados:** `<ninguno / datos de prueba / datos reales con redacción>`.

## 3. Arquitectura y superficie de ataque

- Componentes y despliegue: `<breve descripción o diagrama>`.
- Puntos de entrada: `<HTTP, gRPC, jobs, webhooks, CLI, admin>`.
- Límites de confianza: `<enumerar>`.
- Activos principales: `<credenciales, sesiones, datos de tenant, claves, artefactos>`.
- Actores considerados: `<anónimo, usuario, admin de tenant, admin de plataforma, servicio, insider>`.
- Modelo de amenazas: `<enlace a references/threat-model.md o al documento generado>`.

## 4. Metodología

- Fases ejecutadas: `<mapa, revisión, evidencia, clasificación, revisión adversarial>`.
- Referencias usadas: `<ASVS v5.0.0, CWE, CVSS 4.0, OWASP Top 10:2025...>`.
- Agentes y roles: `<lista de roles utilizados y su cometido; indicar los no aplicables>`.
- Herramientas ejecutadas: `<comando exacto, versión y commit>`.
- Qué **no** se hizo: `<sin pentest, sin DAST, sin acceso a producción, sin ejecución de la app...>`.

## 5. Resumen de hallazgos

| ID | Título | Severidad | Confianza | Componente | Estado |
|---|---|---|---|---|---|
| SE-001 | `<título>` | `<CRITICAL/HIGH/MEDIUM/LOW/INFO>` | `<Confirmado/Probable/Potencial>` | `<módulo>` | `<abierto/mitigado/aceptado>` |

Conteo: `<n>` críticos, `<n>` altos, `<n>` medios, `<n>` bajos, `<n>` informativos.
Hallazgos investigados y descartados: `<n>` (ver anexo).

## 6. Hallazgos detallados

Para cada hallazgo, incluir el informe completo según `templates/finding-report.md`, o el bloque
resumido con enlace al fichero individual si se entrega por separado.

### SE-001 — `<título>`

- Severidad / CVSS 4.0: `<banda>` / `<puntuación y vector>`
- Confianza: `<nivel>`
- CWE / ASVS: `<CWE-nnn>` / `<ASVS vX.Y.Z-a.b.c>`
- Componente y ubicación: `<ruta:líneas>`
- Evidencia: `<extracto redactado y traza origen→sumidero>`
- Escenario de explotación: `<actor, precondiciones, pasos, resultado>`
- Impacto: `<técnico y de negocio>`
- Recomendación: `<cambio mínimo correcto>`
- Pruebas realizadas: `<comando y resultado, o "solo análisis estático">`
- Estado: `<abierto>`

## 7. Pruebas ejecutadas

| Prueba | Comando | Commit | Resultado | Evidencia |
|---|---|---|---|---|
| `<nombre>` | `<comando exacto>` | `<SHA>` | `<pass/fail/no ejecutada>` | `<resumen de salida>` |

Indicar expresamente las pruebas que **no** se pudieron ejecutar y por qué.

## 8. Limitaciones

- Accesos no disponibles: `<infraestructura, base de datos, staging>`.
- Configuración no verificable: `<variables de entorno, secretos, políticas del proveedor>`.
- Código no revisado: `<módulos, generados, dependencias de terceros>`.
- Cobertura de pruebas existente: `<qué demuestra y qué no>`.
- Sesgos conocidos: `<revisión estática, tiempo limitado, un solo revisor>`.

## 9. Riesgos residuales

| Riesgo | Por qué permanece | Aceptado por |
|---|---|---|
| `<riesgo>` | `<falta de evidencia, coste, decisión de producto>` | `<responsable>` |

## 10. Recomendaciones

1. `<prioridad inmediata>`
2. `<siguiente iteración>`
3. `<mejora estructural>`

## 11. Veredicto

**`<PASS / PASS WITH FINDINGS / FAIL / INCONCLUSIVE>`**

`<Dos o tres frases que justifiquen el veredicto, incluyendo qué impediría subir de nivel la
conclusión.>`

---

Anexo A — Hallazgos descartados: `<ID, motivo de descarte, evidencia que lo refuta>`.
Anexo B — Inventario de dependencias y versiones: `<referencia al SBOM o tabla>`.
