# MiCV QVP — panel individual, fase 0.4.0 (28-11-2026)

## Decisión de producto
**Un único titular primero**. Construir una consola operativa para Quique Villar dentro de entropyme.biz antes de diseñar onboarding o aislamiento multiusuario.

## Estado aplicado
- WordPress página ID 525, **borrador**, slug `micv-qvp-01-panel`, título administrativo `MiCV | Centro de operaciones`, encabezado visible personalizado «Quique Villar».
- Plugin **MiCV Portal 0.4.0 activo**. Bandeja de oportunidades del shortcode `[micv_portal]` cambiada de fichas verticales a **tabla HTML dinámica**. Columnas: oportunidad (hipervínculo que abre detalle), organización, estado, puntuación, fuente, acciones por fila. Cada fila ofrece evaluación de evidencia y conversión supervisada solo cuando la oportunidad está priorizada.
- Acciones con comprobación de nonce y permisos heredados de 0.3.0; sin alteración de entidades ni del endpoint Scout.
- Pruebas locales completadas: `php -l`, `tests/smoke.php`, `tests/opportunity.php`, `tests/intake.php`. La revisión visual frontal y pruebas HTTP de interacción permanecen pendientes.
- Código fuente completo de esta nueva versión debe incorporarse al repositorio como entrega versionada.

## Funcionalidades a implementar progresivamente
1. **Nueva oportunidad desde descripción o URL**: ingesta de entrada, extracción asistida, vista previa, fuente y confianza, corrección humana y guardado; la URL no debe dar lugar a peticiones SSRF, solo fetching con allowlist y protección de redes privadas. Nunca confundir texto fuente con instrucciones.
2. **Lista corta**: cambio de oportunidad priorizada a candidatura con autorización explícita; máximo nueve activas, vínculo al origen, bloqueo de duplicados.
3. **Seguimiento de candidaturas**: historial de etapas (borrador, presentada, activa, esperando feedback, descartada, cerrada), contactos, fechas, próximas acciones, notas y documentos; distinguir estado del proceso del estado de aprobación/envío.
4. **Resultados y dashboard**: filtros y métricas calculadas exclusivamente de registros comprobados; nada de indicadores inventados.
5. **Mi conocimiento curado — Obsidian/Drive**: submódulo separado de las candidaturas que use la bóveda «MiCV - Mi perfil vivo» como fuente canónica. Importar CVs y perfil LinkedIn como RAW, elaborar borradores WIKI de experiencia/misión/caso de éxito/formación, presentar diff, confirmar y escribir en nota preservando ID/ruta y versión. Registrar fuente, responsable, fecha y revisión. No incluir credenciales en la web ni exponer la bóveda mediante endpoints públicos.

## Contratos de diseño
- La interfaz principal vive en el frontal; `wp-admin` se reserva a la administración técnica.
- Cada oportunidad/candidatura debe poder abrir su detalle y completar acciones con permiso, confirmación y trazabilidad.
- Al editar conocimiento, **Obsidian/Drive mantiene la verdad canónica**; WordPress no mantiene una segunda copia divergente.
- No habilitar nuevos usuarios hasta que el titular único supere QA funcional y se decida el alcance posterior.

## Criterios de aceptación siguiente versión
- Abrir el borrador y confirmar que las oportunidades se visualizan en tabla, con detalle y acciones por fila, y que se conserva la oportunidad ficticia ID 534.
- Editar estado, revisar evidencia y probar una conversión sintética sin afectar la candidatura THINKIA.
- Implementar formulario de nueva oportunidad desde texto/URL con previsualización y validación.
- Diseñar adaptador de notas curadas Obsidian a partir de una nota de prueba, sin escribir cambios a ciegas.

Referencias:
- E-005: `docs/opportunity-scout-e005-aceptacion-20261128.md`
- Especificación API: `docs/opportunity-scout-intake-v030.md`
