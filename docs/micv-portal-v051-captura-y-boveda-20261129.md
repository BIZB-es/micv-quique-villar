# MiCV Portal v0.5.1 — Captura supervisada y navegación a Obsidian (2026-11-29)

## Alcance entregado
MiCV Portal **0.5.1** instalado y activo en WordPress `entropyme.biz`. La página `/micv-qvp-01-panel/` (ID 525) sigue privada para Quique Villar.

### Captura de una oportunidad
1. Pegar una descripción de la oferta y/o un enlace HTTPS.
2. Previsualizar sugerencias extraídas **solo de etiquetas explícitas** (`Puesto:`, `Empresa:`); los otros campos se completan manualmente.
3. Corregir título, organización, URL y evidencia; confirmar la intención humana.
4. Guardar como oportunidad privada en estado `detected`, puntuaciones iniciales 0/5 y confianza `pendiente`. Se conserva la descripción de origen para revisión posterior.

Esta versión **no descarga ni analiza automáticamente URL externas**, no ejecuta instrucciones de ofertas y no convierte ni presenta candidaturas automáticamente. El formulario manual anterior permanece como opción avanzada.

### Bóveda de conocimiento
Se identificó y leyó la estructura auténtica de `MiCV - Mi perfil vivo/MiCV - QV` (Drive sincronizado con Obsidian): `01 RAW`, `02 WIKI`, `03 SCHEMA`. WIKI tiene categorías específicas y SCHEMA contiene plantillas YAML. Se inspeccionaron la plantilla de Misión y dos notas curadas de Experiencia, preservándolas.

El panel ahora ofrece enlaces directos de lectura/navegación a las carpetas privadas de CVs RAW, Experiencias, Misiones, Formación y raíz de QV. **No** equivale a una API de edición de Obsidian. Las futuras escrituras requerirán selección de nota, borrador, comparación/diff y aprobación explícita.

### Pruebas
- `php -l` PASS; smoke, opportunity, intake PASS.
- `tests/capture.php` PASS: extracción de etiquetas, preview sin escritura, confirmación obligatoria, guardado y persistencia de la descripción original.
- WordPress confirma plugin activo 0.5.1 y página privada con shortcode `[micv_portal]`.
- **Pendiente** QA E2E de formulario en navegador y de separación de datos; no se han creado oportunidades reales mediante este flujo.

### Backlog de siguiente iteración
- Gestión de candidaturas: fechas, contacto, feedback, siguiente acción, resultado, historial.
- Sincronizador Drive/Obsidian con control de versiones y revisión humana.
- Capturador URL seguro (sin SSRF y nunca siguiendo instrucciones de contenido externo).
- Dashboard con indicadores basados en registros efectivos.
- Mantener un único titular; otros usuarios quedan fuera de alcance.

### Seguridad
No almacenar contraseñas de WordPress, claves de la candidatura THINKIA ni secretos de aplicaciones en GitHub o Markdown. El PDF publicado que incluye la clave de la página se distribuye solo bajo control del responsable.

### Evidencias anteriores
- `docs/micv-e006-boveda-qv-estado-20261129.md`
- `docs/thinkia-misiones-paleta-slugs-20261128.md`
- `docs/entropyme-design-system-v1-20261128.md`
