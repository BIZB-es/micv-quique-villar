# Entropyme — sistema visual universal v1 (28-11-2026)

## Decisión
La identidad cromática de **entropyme** es compartida por sitio, MiCV y entregables profesionales (candidaturas, CV web, misiones, casos de éxito). **No utilizar paletas independientes para cada candidatura.** Mantener adaptación de jerarquías y layouts a cada entregable.

## Tokens cromáticos
| Token | HEX | Uso |
|---|---|---|
| ink / secondary / foreground | `#212136` | Titulares, texto, encabezados, botones primarios |
| stone / tertiary | `#DFE0DB` | Bordes, divisores, superficies suaves |
| fuchsia / primary | `#B52C62` | Enlaces, interacción, acentos |
| rose | `#ED6688` | Acento secundario |
| coral | `#FFB29D` | Ilustración y acentos puntuales |
| surface | `#F5F4F2` | Tarjetas y fondos discretos |
| background | `#FFFFFF` | Fondo y superficie principal |

## Tipografía
Conservar las fuentes ya registradas en el sitio: Rubik (títulos) e Inter (cuerpo). Mantener contrastes legibles; no usar rosa coral para texto pequeño sobre blanco.

## Implementación aplicada
- WordPress `entropyme.biz`, tema Twenty Twenty-Four, Global Styles ID 65.
- Paleta `settings.color.palette.theme` reemplazada manteniendo slugs compatibles: `primary`, `secondary`, `foreground`, `background`, `tertiary`; añadidos `entropyme-rose`, `entropyme-coral`, `entropyme-surface`.
- Enlaces globales fucsia, hover magenta más oscuro; botones primarios azul tinta y hover fucsia.
- Variables CSS globales `--entropyme-ink`, `--entropyme-stone`, `--entropyme-fuchsia`, `--entropyme-rose`, `--entropyme-coral`, `--entropyme-surface`.
- Se preserva ocultación específica del título automático de la página MiCV privada 525; sin afectar títulos de otras páginas.
- Estilo correctivo para encabezados de color inline heredado en CV THINKIA ID 448 y páginas de misiones 486-492.
- No se modificaron los contenidos ni la privacidad del panel.

## Contrato para generación de candidaturas
1. Usar los tokens de tema `var(--wp--preset--color--...)` y clases semánticas; no dispersar colores `#667085`, `#323856` u otros valores puntuales en HTML futuro.
2. Usar Rubik para títulos, Inter para contenido; tarjetas blancas cálidas, bordes piedra y esquinas moderadamente redondeadas cuando aporten claridad.
3. Fucsia indica elementos accionables; estados de candidatura deben conservar significado (no usar el color de marca como equivalente automático de aprobado/denegado).
4. Renderizar y validar a anchura de escritorio y móvil; comprobar contrastes, enlaces y exportación PDF por separado.
5. Página publicada de CV o candidatura no debe depender de la sesión privada de MiCV.
6. Versionar los entregables y sus decisiones visuales sin incrustar información privada en repositorios públicos.

## QA / límites
Cambios globales guardados y releídos por conector. Se ha confirmado que la candidatura THINKIA sigue publicada y el panel 525 sigue privado. **No se ha realizado aún una revisión visual manual del conjunto de páginas ni auditoría de contraste de todos los bloques.**

## Reversión de color (valores antes de esta actualización)
`primary #323856; secondary #8C8369; foreground #323856; background #ffffff; tertiary #F7F2EE`. Restituir en Global Styles si se requiere.
