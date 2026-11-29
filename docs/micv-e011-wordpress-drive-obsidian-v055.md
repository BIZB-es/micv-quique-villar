# E-011 — MiCV Portal 0.5.5: conector WordPress ↔ Drive ↔ Obsidian (2026-11-29)

## Entrega verificada
MiCV Portal **0.5.5** instalado y activo en WordPress (site 246343468). Página privada 525 conserva `[micv_portal]`. El conector está **instalado pero no autenticado**: la sesión OAuth exige consentimiento expreso de la cuenta Google propietaria y credenciales de un cliente OAuth perteneciente al proyecto. No se ha probado lectura/escritura remota desde WordPress, por lo que no se considera una sincronización ya operativa.

## Funcionalidades desarrolladas
- Configuración administrativa en `https://entropyme.biz/wp-admin/options-general.php?page=micv-drive`.
- Client ID y secret en configuración de WordPress; secreto y refresh token cifrados AES-256-GCM con claves derivadas de salts WP, sin publicar ni introducir en chat.
- OAuth redirect `https://entropyme.biz/wp-admin/admin-post.php?action=micv_drive_callback`, estado CSRF aleatorio, tiempo de vida 10 min, refresh de access token y desconexión local.
- Escopo solicitado `https://www.googleapis.com/auth/drive`: amplio. El código limita lectura/escritura a notas .md directamente presentes en las nueve subcarpetas WIKI de `MiCV - Mi perfil vivo / MiCV - QV`; la cuenta debe conocer la amplitud del permiso concedido. Para producción, reducir privilegios o usar cuenta dedicada, y revisar requisitos de Google de verificación de scopes restringidos.
- Navegación y lectura directa desde Drive con ID, formato Markdown y validación de ubicación. Copia privada en CPT `micv_knowledge_draft` vinculada a usuario y `drive_id`.
- Edición, comparación, aprobación y publicación explícita, nunca automática.
- Prepublicación: lectura actual del remoto, control hash SHA-256 de la copia base, protección de identidad frontmatter YAML (`type`, `nota_id`), guardado de backup privado de bytes originales y comprobación SHA posterior de Drive.
- Si el original ha cambiado se cancela escritura con conflicto, sin fusionar ni sobrescribir silenciosamente. Control de concurrencia **optimista**; no se afirma compare-and-swap atómico de Google Drive.
- El módulo antiguo de importación manual permanece como alternativa, pero ya no es necesario una vez autorizado el conector.

## Validaciones realizadas
- Sintaxis PHP PASS.
- Pruebas locales de `capture`, `delete`, `evaluation`, `intake`, `opportunity`, `smoke` PASS.
- Nuevo `tests/drive_bridge.php` PASS: carpetas permitidas, no afirmar conexión sin token, identidad YAML, rutas y control SHA.
- WP plugin list confirma 0.5.5 activo.
- **Pendiente:** autorización Google OAuth desde cuenta administradora, prueba real Drive list/read/write sobre nota de ensayo y sincronización final Obsidian. No se ha modificado ninguna nota canónica.

## Configuración necesaria — un solo usuario
1. Google Cloud: activar Drive API y crear cliente OAuth web en proyecto dedicado con consentimiento y usuario de prueba autorizado.
2. Registrar el callback indicado en la configuración WP.
3. Guardar `client_id` / `client_secret` directamente en WordPress, **no en GitHub ni chat**, y asignar al titular WP correcto.
4. Conectar cuenta Drive que tenga acceso a la bóveda privada MiCV-QV.
5. La vista privada de entropyme pasará a consultar categorías y notas de Drive de forma directa.

No incluir credenciales o tokens, ni el PDF que contiene acceso a THINKIA, en este repositorio.
