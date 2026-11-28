# E-005 — MiCV Opportunity Scout: prueba HTTP real (2026-11-28)

## Alcance
Se comprobó la integración **cliente local Python → WordPress REST → registro privado** con una oportunidad *sintética*, supervisada por el titular. La prueba no equivale a habilitar producción multiusuario ni a un motor de búsqueda autónomo.

## Resultados acreditados por capturas del responsable
| Paso | Resultado | Evidencia |
|---|---|---|
| Dry-run 5 propuestas | PASS | count=5; scores 87, 88, 91, 77, 75 |
| Dry-run sintético | PASS | count=1; score=84 |
| Autenticación usuario técnico | PASS | GET `/wp-json/wp/v2/users/me`; ID 2, slug `micv_scout` |
| Primera inserción | PASS | POST `/wp-json/micv/v1/opportunities`, HTTP 201, `created`, ID 534 |
| Reenvío idéntico | PASS | HTTP 200, `duplicate`, mismo ID 534 |
| Comprobación de bandeja | PASS | WordPress «Oportunidades MiCV»: Todo (1), Privada (1), autor BIZB, confirmado tras recarga |

Identificador externo del caso ficticio: `micv-e2e-synthetic-test-20261124-001`. Puntuación provisional: **84/100**.

## Incidencia y resolución
La primera contraseña de aplicación devolvió HTTP 401 `incorrect_password`. El responsable creó una **segunda credencial de aplicación** (v2), almacenada en su Vault privada. Se verificó la autenticación con PowerShell 5.1 y el usuario técnico antes de repetir el POST. **Ningún secreto se registra en este archivo.**

## Qué NO se ha validado
- Estado interno `detected` inspeccionado en la ficha de la oportunidad.
- Aislamiento HTTP entre dos titulares/candidatos.
- Rechazo de aprobaciones o conversiones desde `micv_scout`.
- Concurrencia y deduplicación transaccional.
- Auditoría completa de seguridad, recuperación y backups.
- Oportunidades reales vigentes ni automatización programada.
- Publicación de la página del portal (WordPress ID 525 sigue en borrador).

## Siguiente hito
**E-006 — permisos y circuito de validación humana.** Verificar en la ficha el estado de la oportunidad 534; comprobar que el agente no puede aprobar ni convertir; probar dos cuentas ficticias y revisar el límite de nueve candidaturas. Tras completar QA, revalidar las cinco propuestas iniciales antes de su inserción.

## Referencias
- [Especificación API v0.3.0](opportunity-scout-intake-v030.md)
- [E-004: conectividad pendiente antes de las credenciales](opportunity-scout-e004-connectivity.md)
- [Catálogo de iniciativas BIZB](bizb-agentica-estado-iniciativas-20261128.md)
