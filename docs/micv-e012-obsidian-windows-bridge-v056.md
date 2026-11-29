# E-012 · MiCV Obsidian Local Bridge v0.5.6 — entrega 2026-11-29

## Entregado
- Plugin WordPress MiCV Portal **0.5.6** instalado y activo en entropyme.biz.
- Agente Python estándar **MiCV Bridge Windows 0.1.0**, ZIP local con configuración e inicio mediante archivos BAT.
- El plugin reemplaza la navegación principal de Drive por el panel local «Obsidian · Puente Windows». El editor editorial anterior se conserva para revisión privada, diff, aprobación e historial.

## Arquitectura
Obsidian Local REST API (Windows, 127.0.0.1:27124 HTTPS) ← agente local (inicia conexiones salientes) → WordPress `/wp-json/micv/v1/local-bridge/{next,result}` (HTTPS + token).
No se abre ningún puerto entrante en Windows ni router. La cuenta Google Cloud y el conector OAuth Drive no son necesarios para esta ruta.

## Emparejamiento
En WP Admin → Ajustes → «MiCV · Puente Obsidian», generar token una vez (64 caracteres hex). WordPress almacena únicamente SHA-256 del token. En Windows `CONFIGURAR-MiCV-Bridge.bat` pregunta por URL, token y API Key local de Obsidian. La clave queda en `%LOCALAPPDATA%\\MiCVBridge\\config.json` con ACL restrictiva cuando es posible, nunca en WP, chat ni GitHub. El agente fija por SHA-256 el certificado del plugin local antes de enviar la clave.

## Protocolo y control
Trabajos con UUID: `catalog`, `read`, `write`. Solo se permite `MiCV - QV/02 WIKI/<carpeta>/<nota>.md`, sin rutas ascendentes, y se limitan los tamaños. WordPress crea copias de revisión privadas. La publicación requiere borrador + diff + aprobación y doble confirmación de hash SHA-256 en el PC inmediatamente antes de escribir. La Local REST API no ofrece compare-and-swap atómico: la protección es **optimista** y una edición concurrente entre la última lectura y PUT es teóricamente posible. Tras publicar se vuelve a leer y verificar.

## Verificación
- Sintaxis PHP de ambos archivos: PASS.
- Tests previos: smoke, capture, delete, drive_bridge, evaluation, intake, opportunity PASS.
- Python compilación y comprobación local de rutas/YAML PASS.
- WordPress plugin list: 0.5.6 activo.

## No verificado aún
La conexión real PC → WordPress/Obsidian no puede probarse desde la sesión del servidor: requiere que el usuario ejecute el puente en su Windows. La interfaz debe mostrar «sin conexión reciente» hasta el primer polling autenticado; no afirmar sincronización real antes de ese momento.

## Límites conocidos
- Un solo trabajo pendiente por vez, sondeo cada 6 segundos, catálogo máximo 1.200 notas.
- Token de emparejamiento se muestra una sola vez; rotarlo desactiva la copia local hasta reconfigurar.
- El proceso local debe permanecer abierto; instalación como servicio/arranque automático futura.
- El módulo antiguo de Drive sigue instalado pero sin autorización. No duplicar versiones de las notas.
- El puente recibe Markdown fuente en un trabajo de publicación solo tras aprobación; no se ejecutan instrucciones dentro de las notas.

## Próxima prueba necesaria
1. Rotar la API Key de Obsidian expuesta parcialmente en una captura anterior.
2. Emparejar desde WordPress y configurar Windows localmente (sin compartir secretos).
3. Mantener Obsidian abierto, ejecutar `INICIAR-MiCV-Bridge.bat` y comprobar «conectado recientemente» en WP.
4. Solicitar catálogo y abrir una nota en modo lectura. Comprobar estructura YAML.
5. Solo después probar escritura con una nota de ensayo y controlar los conflictos.
