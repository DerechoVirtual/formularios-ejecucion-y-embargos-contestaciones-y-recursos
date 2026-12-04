---
name: indice
description: "Índice de los 6 formularios de Ejecución de sentencias y embargos — Contestaciones y oposiciones y Recursos. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Ejecución de sentencias y embargos — Contestaciones y oposiciones y Recursos: índice de formularios

> Plugin `formularios-ejecucion-y-embargos-contestaciones-y-recursos` · 6 formularios · normativa revisada el 25-11-2026.

## Qué es

Para ejecutar lo ganado: demanda ejecutiva (título judicial, no judicial, laudo, acuerdo de mediación), ejecución provisional, embargo y mejora de embargo, averiguación patrimonial, subasta, lanzamiento, ejecución hipotecaria, tercerías, oposición del ejecutado y liquidación de intereses y costas.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-ejecucion-y-embargos-contestaciones-y-recursos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-ejecucion-y-embargos`: Demandas y solicitudes I
- `formularios-ejecucion-y-embargos-demandas-2`: Demandas y solicitudes II
- `formularios-ejecucion-y-embargos-tramite-1`: Escritos de trámite I
- `formularios-ejecucion-y-embargos-tramite-2`: Escritos de trámite II
- `formularios-ejecucion-y-embargos-documentos`: Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

### Contestaciones, oposiciones y alegaciones (5)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1422 | Alegaciones del ejecutante en el incidente de abusividad apreciada de oficio | `alegaciones-ejecutante-incidente-abusividad-apreciada-civ-1422` |
| CIV-1430 | Alegaciones del ejecutante sobre la limitación de los intereses de demora | `alegaciones-ejecutante-sobre-limitacion-intereses-civ-1430` |
| CIV-1538 | Alegaciones de las partes sobre la formación de lotes en la ejecución | `alegaciones-partes-sobre-formacion-lotes-ejecucion-civ-1538` |
| CIV-1603 | Alegaciones a la liquidación presentada por el titular de un crédito posterior | `alegaciones-liquidacion-presentada-titular-credito-civ-1603` |
| CIV-2863 | Alegaciones del abogado que no acepta rebajar sus honorarios incluidos en las costas | `alegaciones-abogado-no-acepta-rebajar-honorarios-civ-2863` |
### Recursos (1)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1504 | Apelación contra el auto que deniega ejecutar un laudo arbitral en materia de arrendamientos | `apelacion-contra-auto-deniega-ejecutar-laudo-arbitral-civ-1504` |
