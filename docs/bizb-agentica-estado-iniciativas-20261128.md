# BIZB agéntica — estado de iniciativas técnicas (2026-11-28)

Esta nota es una síntesis técnica **sin datos privados de candidatos**. El catálogo completo, hipótesis de negocio y checkpoint de continuidad están en la bóveda interna BIZB.

## Objetivo actual (P0)
**IN-01 — MiCV Opportunity Scout → Portal:** el agente propone una oportunidad a una bandeja privada y el titular decide. El agente NO puede priorizar, convertir a candidatura ni contactar por su cuenta.

## Estado verificado
- WordPress: plugin MiCV Portal v0.3.0 activo.
- Página WordPress ID 525: `draft`, shortcode `[micv_portal]`.
- Identidad técnica `micv_scout`, rol específico, existe en WordPress; titular y secreto fueron configurados por el responsable mediante interfaz privada (el ajuste del destinatario no se ha leído desde el conector).
- API definida: `POST /wp-json/micv/v1/opportunities`.
- No consta prueba HTTP autenticada 201/200 ni oportunidad insertada por un agente; las pruebas de backend anteriores fueron mocks y dry-runs.
- El conector WordPress no ejecuta endpoints REST personalizados.
- El código fuente completo de las versiones desplegadas aún requiere versionado canónico y pruebas CI.

## Estado de las líneas de trabajo
| ID | Iniciativa técnica | Estado | Prueba de aceptación siguiente |
|---|---|---|---|
| IN-01 | Ingesta Opportunity Scout | endpoint activo; conexión E2E pendiente | POST sintético 201 y replay 200, visibilidad privada |
| IN-02 | Embudo Oportunidad → Candidatura | probado localmente | permisos HTTP multiusuario y máximo 9 activos |
| IN-03 | Descubrimiento y ranking | cinco ejemplos preliminares sin vigencia revalidada | verificar ofertas, fuentes y puntuaciones |
| IN-04 | SK-001 candidatura-sync | prototipo E-001 PASS sin publicar | procedencia de afirmaciones y QA |
| IN-05 | SK-002 context-curation | candidato | esquema neutral y trazabilidad de WIKI |
| IN-06 | SK-003 evidence-audit | candidato | fuente por afirmación y decisión |
| IN-07 | SK-004 multiformat-release | candidato | publicación supervisada con diff |
| IN-08 | SK-005 session-checkpoint | protocolo / manual | registro automático por run |
| IN-09 | Harness general | diseño | integrar capacidades probadas, no adelantarse a producto |

## Riesgos y controles
- Credenciales de aplicación nunca en chat, repo ni notas; ejecutar cliente en entorno controlado.
- Propuestas sintéticas de prueba deben ser inequívocamente ficticias.
- Scoring = estimación; vigencia de oportunidades reales requiere revisión de fuente.
- No publicar portal ni invitar candidatos reales hasta pruebas de separación de datos, CSRF y reglas de aprobación.
- El control de límite de nueve candidaturas y deduplicación requiere endurecimiento para concurrencia.
- No confundir instalación del plugin y usuario técnico existente con circuito operativo confirmado.

## Próximo checkpoint E-005
1. Cliente con contraseña de aplicación local del usuario: propuesta sintética, HTTP 201; repetición, HTTP 200 duplicate.
2. Verificar oportunidad en bandeja privada del titular y rechazos de aprobación/conversión por agente.
3. Registrar solo códigos HTTP, identificadores anonimizados y resultados, nunca secretos.
4. Revalidar vigencia antes de insertar propuestas reales.
5. Tras pasar QA, decidir apertura del portal y generación recurrente de oportunidades.

## Fuentes técnicas
- [API v0.3.0](opportunity-scout-intake-v030.md)
- [Bloqueo de conexión anterior](opportunity-scout-e004-connectivity.md) — superado para creación manual de identidad; la prueba HTTP sigue pendiente
- [Embudo v0.2.0](portal-embudo-oportunidades-v020.md)
- [Gestión de candidaturas](portal-gestion-candidaturas.md)
- Experimento SK-001 en rama `experiment/sk-001-micv-dry-run`
