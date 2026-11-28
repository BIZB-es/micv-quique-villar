# Entropyme / MiCV — ajuste del espacio superior y candidatura THINKIA rediseñada (2026-11-28)

## Cambios aplicados
- Panel privado WordPress 525 (`micv-qvp-01-panel`): ocultar cabecera de tema y contenedor de título vacío, y eliminar margen/padding superior del área de contenido. La cabecera propia del plugin se mantiene.
- Candidatura THINKIA WordPress 448 (`cv-quique-villar-thinkia`): rediseño Gutenberg con clases CSS específicas `entropyme-cv-*`, usando la paleta global de entropyme.
- Hero con foto y papel profesional; descargas visibles; indicadores extraídos del texto existente: 25+ años, 4 M€ recurrentes, 15+ clientes institucionales, 7 misiones documentadas.
- Seis fortalezas presentadas en tarjetas; experiencia en tres bloques; siete misiones enlazadas en tarjetas; se mantienen herramientas, publicaciones, formación, idiomas y contacto.
- No se alteraron permisos, estado de publicación, PDF o URL de la candidatura. El panel continúa `private` y THINKIA `publish` con las restricciones de acceso ya existentes.

## Verificación de datos
- Guardado y readback de los dos registros y Global Styles correctos.
- 6 tarjetas de capacidades y 7 misiones con enlaces, foto id 483, PDF original y correo conservados.
- CSS global guardado y personalizado por `page-id-525` y `page-id-448` para no cambiar layouts de otras páginas.
- QA visual manual autenticado pendiente: comprobar especialmente viewport móvil, hueco superior y saltos de línea. El conector no devuelve captura renderizada autenticada.

## Diseño
Tokens globales: tinta `#212136`, piedra `#DFE0DB`, fucsia `#B52C62`, rosa `#ED6688`, coral `#FFB29D`.
Usar misma jerarquía para siguientes candidaturas sin duplicar textos ni convertir el CV en una plantilla rígida.

## Reversión
WordPress mantiene revisiones de página. Para revertir CSS usar la versión previa de `Global Styles` o eliminar el bloque identificado por comentario `entropyme page layouts v2` y el bloque `Mission cards`.
