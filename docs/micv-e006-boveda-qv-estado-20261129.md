# MiCV QV — cierre THINKIA y conexión a bóveda (2026-11-29)

## Estado real verificado
- Panel MiCV WordPress página 525, privado, slug `micv-qvp-01-panel`; plugin 0.4.2 instalado tras rediseño.
- Candidatura THINKIA página 448 protegida; documento PDF rediseñado v04 media ID 577, enlazado desde la página.
- Misiones 486-492, todas publicadas y protegidas; seis imágenes nuevas media ID 562-567, cambio de paleta celeste a tinta/fucsia/coral; siete slugs neutros y siete enlaces internos actualizados.
- Sistema visual entropyme global: `#212136`, `#DFE0DB`, `#B52C62`, `#ED6688`, `#FFB29D`, `#F5F4F2`.
- E-005: crear propuesta artificial por API `201 created`, segundo envío `200 duplicate`, WP 534.

## Bóveda MiCV real identificada mediante Google Drive
- Raíz: [MiCV - Mi perfil vivo](https://drive.google.com/drive/folders/1VJ_8nN-QI2R6-greGJrKTAPwC2fAUBsM).
- Titular: [MiCV - QV](https://drive.google.com/drive/folders/1lLHWisNo8Gz0QFlfmRYvbsyqIf66jwN4).
- [01 RAW](https://drive.google.com/drive/folders/1HEaLicx0gJhH7TNHJlyAQquf-ju2ROX6).
- [02 WIKI](https://drive.google.com/drive/folders/1v50XMs3a75G8M_oKp9eOh1VUHj-BBmA2).
- [03 SCHEMA](https://drive.google.com/drive/folders/1xccGYu9sE3UBuUPmubo3kh35PzeeGFiq).
- WIKI contiene carpetas y notas de experiencias, misiones, perfiles, formación, publicaciones, metodologías, idiomas y otros.
- SCHEMA ya incluye plantilla YAML Misión; conservar su frontmatter como contrato. No reescribir notas existentes en bruto.

## Contrato de integración (QVP, único usuario)
WordPress: consola y registros operativos de oportunidades y candidaturas. Obsidian sincronizado con Drive: única fuente canónica del conocimiento curado. Conector Drive: acceso autenticado de lectura y escrituras *explícitas y controladas*, sujeto a permisos.

MVP de conocimiento: lectura y listado de categorías/archivos, abrir nota; después crear borrador y mostrar diff; guardar cambios aprobados con comprobación de versión previa y evidencias de fuentes RAW. Nunca insertar claves de aplicaciones ni la contraseña de la candidatura en Markdown/GitHub.

## Prioridades inmediatas
1. Nueva oportunidad a partir de texto y URL aportada manualmente, con campos normalizados editables y revisión previa. Obtención remota automática desde URL necesita controles contra SSRF y no se da por implementada.
2. Ciclo estados y metadatos de candidatura, historial auditable, próximos pasos, máximo 9 activas.
3. Consulta de bóveda desde panel y flujo de propuestas de curación.
4. Resultados y dashboard sobre datos reales.

## Limitaciones
- No hemos verificado una edición y sincronización completa de nota desde WordPress a Obsidian; localizar la bóveda por Drive no equivale a disponer de un servicio REST de Obsidian.
- El PDF v04 contiene la contraseña de acceso para destinatarios, por lo que **no** debe subirse al repositorio público.
- El PDF visual no tiene aún todo el texto seleccionable.
- Revisar redirecciones de slugs antiguos y pruebas móviles antes de ampliar uso.
