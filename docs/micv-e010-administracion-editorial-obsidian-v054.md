# E-010 — MiCV Portal 0.5.4: administración editorial de notas (2026-11-29)

## Estado
Instalado y confirmado activo en `entropyme.biz`, página privada `/micv-qvp-01-panel/` (ID 525). El módulo «Conocimiento curado» muestra ahora un taller de revisión editorial para la bóveda privada **MiCV - Mi perfil vivo / MiCV - QV / 02 WIKI**.

## Capacidades
- Navegación hacia nueve categorías WIKI existentes en Drive (experiencias, misiones, perfiles, formación, idiomas, publicaciones, metodologías, herramientas y posiciones).
- Catálogo de seis notas reales verificadas por el conector de Drive (tres experiencias BIZB, Vector, Atos; tres misiones: tecnología electoral, oficina de calidad, Caravel).
- Importación manual de Markdown íntegro mediante copiar/pegar desde la nota existente. La copia de trabajo se almacena como **post privado y propiedad del usuario**, no como archivo canónico.
- Editor Markdown de propuestas, preservando texto de frontmatter YAML y enlaces `[[wikilink]]` en formato de texto.
- Comparación de texto mediante `wp_text_diff`, confirmación explícita de aprobación, historial local de acciones y exportación `.md` tras aprobar.
- Protección mediante nonce, comprobación de titular, límite de tamaño e identidad del documento original Drive. Hash SHA-256 de la **copia importada** como referencia, no del archivo remoto.
- Sin cambios en módulos de oportunidades/candidaturas. Pruebas locales de sintaxis y suites anteriores PASS.

## Límite explícito
**No existe aún conector servidor WordPress ↔ Drive/Obsidian**. No se puede afirmar sincronización directa, lectura en vivo ni edición del archivo original. Un cambio aprobado queda `aprobada_pendiente_sync`, descargable como Markdown. Incluso si se importa hoy, una edición posterior en Drive no se detecta automáticamente; antes de sustituir el archivo en Obsidian se debe contrastar versión vigente y resolver conflictos. No introducir secretos ni información no autorizada en notas.

## Siguiente fase
- Adaptador autenticado de Drive con lectura por ID y control de `modifiedTime` / versión / hash de bytes.
- Diferencias con la versión más reciente del remoto y escritura condicional segura, idempotente, con respaldo/rollback y auditoría.
- Reconciliación automática de catálogo y YAML, consultas desde WordPress, con permisos por titular.
- Prueba de aceptación controlada sobre una nota de ensayo, sin tocar notas canónicas.
