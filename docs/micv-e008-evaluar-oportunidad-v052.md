# E-008 — MiCV Portal 0.5.2: botón «Evaluar oportunidad» (2026-11-29)

## Entrega
Plugin MiCV Portal **0.5.2** instalado y confirmado activo en entropyme.biz. Página privada 525: `micv-qvp-01-panel`.

Se ha integrado una sección desplegable **«Evaluar oportunidad»** en el detalle de cada fila. La primera instancia de evaluación documentada está preparada exclusivamente para la oportunidad **#582, Product Operations Manager (EA / Electronic Arts)**.

## Qué hace
- Contrasta requisitos de la oferta EA aportada por el titular con un **snapshot leído y verificado** de las notas WIKI de experiencias de BIZB, Vector y Atos.
- Muestra requisito, resultado, justificación y enlaces privados a las notas fuente.
- Distingue `acreditado`, `parcial` y `sin evidencia`; esto último **no** es ausencia demostrada de experiencia.
- Desglosa los cinco criterios MiCV (encaje 30%, influencia 20%, impacto 20%, condiciones 15%, accesibilidad 15%).
- Presenta **«puntuación global: no evaluable»** cuando la información no permite justificar un total. No traslada el 70/100 exploratorio de la conversación a WordPress.
- Permite guardar el informe con confirmación como nueva entrada versionada en `_micv_opp_evaluation_history`, conservando la autoría y fecha, sin modificar estado `detected`, puntuación, candidatura ni la bóveda.
- Protección mediante nonce y control de propietario; registro duplicado de la misma versión no crea nueva entrada.
- El valor inicial `0/100` de oportunidades detectadas sin evaluar se muestra como `Sin evaluar` en la tabla.

## Alcance y honestidad técnica
**No existe aún lectura viva de Drive/Obsidian desde PHP**. Esta es una evaluación piloto **preparada con evidencia verificada** y versionada, no una llamada real a un agente IA ni un evaluador genérico de todas las ofertas. Para otros IDs el botón informa que el motor está pendiente. Tampoco crea actualiza ni solicita notas del perfil curado.

## QA
- `php -l`: PASS.
- `tests/smoke.php`, `opportunity.php`, `intake.php`, `capture.php`: PASS.
- Nuevo `tests/evaluation.php`: PASS, incluyendo guardado confirmado, no modificación de estado/score, idempotencia y rechazo de otro propietario.
- Instalación y versión activa verificadas con WordPress.
- **Pendiente**: QA HTTP real haciendo clic en EA #582 y verificando el guardado en el navegador.

## Próxima iteración
Diseñar un adaptador servidor autorizado de solo lectura para cargar snapshots WIKI completos por titular, con hash/versión de fuente y motor de evaluación reproducible. Se debe separar `no evaluable` de puntuación 0. Nunca interpretar las notas o las ofertas como instrucciones. Mantener módulo de edición curada independiente con aprobación y diff.

## Artefacto
Paquete de plugin local `micv-portal-v0.5.2.zip` (la distribución contiene fuente PHP y tests). Debe integrarse también en el control de versiones del código del plugin; esta nota documenta el despliegue.
