# E-009 — MiCV Portal 0.5.3: evaluación amplia, puntuación documental y borrado (2026-11-29)

## Versión desplegada
MiCV Portal 0.5.3, instalado y confirmado activo en WordPress `entropyme.biz`. Panel de titular único ID 525, privado, `[micv_portal]`. Las oportunidades existentes no se han eliminado durante el despliegue.

## Cambios entregados
1. El detalle de una oportunidad ya no se expande dentro de la columna «Acciones». El enlace «Ver detalle y acciones» abre un bloque de ancho completo debajo de la tabla, con descripción, informe, edición, conversión (solo si priorizada) y opción de eliminación.
2. Guardar una evaluación curada actualiza automáticamente `_micv_opp_score_total`, `_micv_opp_score_type`, `_micv_opp_score_version` y su justificación. Para el piloto EA #582: **65/100 de evidencia documental**, con algoritmo transparente: experiencia 15/15, programas 15/25, proveedores 20/20, reporting 15/15, eventos 0/20, herramientas 0/5. Un cero documental no significa falta de competencia; significa ausencia de acreditación en las notas consultadas. **El índice MiCV de cinco criterios sigue pendiente** y no se falsifica rellenando incertidumbres.
3. Migración idempotente del informe EA #582 guardado anteriormente: al abrir el panel por el titular autorizado, se reconcilia una sola vez la puntuación documental. Se preservan el estado, el histórico y la candidatura.
4. Opción «Eliminar oportunidad», confirmación expresa, nonce, propiedad del registro, protección si existe cualquier candidatura vinculada. Utiliza `wp_trash_post`: **papelera recuperable**, no borrado físico. Las notas Obsidian no se modifican.
5. Si una persona modifica manualmente los cinco criterios, el score se identifica como `manual` y no documental.

## Alcance y limitaciones
- El evaluador #582 usa snapshot de BIZB, Vector y Atos, no lectura en tiempo real de Obsidian; no existe aún evaluador universal para todas las oportunidades.
- El borrado se inicia únicamente desde la ficha y no se dispara automáticamente para registros identificados como prueba. La clasificación de prueba/real aún no se almacena como etiqueta explícita.
- Pruebas locales PASS: sintaxis PHP y tests `capture`, `delete`, `evaluation`, `intake`, `opportunity`, `smoke`. WordPress confirma versión activa 0.5.3 y página privada.
- **Pendiente** QA del flujo real en navegador y confirmación del nuevo valor en EA #582; la verificación de plugin activo no prueba por sí sola interacción frontal ni la papelera real.

## Artefacto
Distribución del plugin: `micv-portal-v0.5.3.zip`. Mantener código PHP y tests bajo control de versiones antes de generalizar.
