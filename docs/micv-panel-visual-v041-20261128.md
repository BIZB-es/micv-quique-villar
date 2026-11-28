# MiCV Portal 0.4.1 — rediseño visual del panel QVP (2026-11-28)

## Entrega aplicada
- WordPress: plugin `MiCV Portal` **0.4.1** activo en entropyme.biz.
- Página 525, slug `micv-qvp-01-panel`, estado **draft**.
- Contenido de la página simplificado a shortcode `[micv_portal]`; el panel se genera dinámicamente desde PHP y CSS encapsulado, evitando las restricciones visuales de bloques de texto Gutenberg.
- Diseño: cabecera azul marino «Quique Villar», tarjetas resumen con cantidades reales de registros, acciones de entrada, tabla de oportunidades con detalle/edición/conversión según estados, candidaturas, tarjetas de conocimiento curado y respuesta para móvil.
- Los recuentos son **reales**, nunca los números del boceto visual. La tabla utiliza WordPress como fuente.
- `Nueva oportunidad` lleva al formulario existente; `Mis candidaturas` enlaza a registros, `Conocimiento curado` a sección informativa.
- `Importar desde URL` y edición de bóveda Obsidian: **no implementadas**, etiquetadas como próximas funcionalidades sin simular una acción.
- Se mantienen límites de nueve candidaturas, confirmaciones, nonces y permisos del código anterior.

## Comprobaciones
- Plugin 0.4.1 confirmado instalado y activo por conector WordPress.
- Página guardada y releída en `draft`; shortcode intacto.
- PHP lint PASS; mock smoke, opportunity e intake PASS; comprobaciones de la estructura visual PASS.
- **Pendiente:** validación visual de vista previa frontal autenticada y QA HTTP de botones/formularios, especialmente en móvil; sin habilitación de nuevos titulares.

## Reversión
Paquete anterior `micv-portal-v0.4.0.zip` conservado en entorno de desarrollo. El código fuente completo 0.4.1 queda pendiente de versionado en repositorio GitHub; este documento no pretende reemplazar el artefacto fuente.

## Próxima iteración
Tras verificar la vista previa, mejorar usabilidad del formulario «Nueva oportunidad» y comenzar normalización desde texto/URL. No recoger secretos de Obsidian en WordPress.
