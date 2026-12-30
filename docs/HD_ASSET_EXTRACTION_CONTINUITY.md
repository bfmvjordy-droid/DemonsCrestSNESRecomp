# Continuidad — Demon's Crest HD Asset Extraction

**Actualizado:** 2026-12-29  
**Estado:** documento inicial de continuidad; contiene contexto recuperado de conversaciones anteriores y no sustituye la verificación del código, los artefactos ni los resultados actuales.

## Objetivo

Documentar y continuar la investigación para extraer, identificar y reconstruir los recursos gráficos originales de *Demon's Crest* (SNES, ROM USA), con vistas a preparar una mejora HD. El trabajo de extracción debe distinguir los datos originales, las interpretaciones y los resultados comprobados.

## Reglas de trabajo

- No modificar archivos, código ni repositorios salvo autorización expresa del usuario.
- No afirmar que una extracción, captura, análisis o reconstrucción está terminada sin evidencia verificable.
- Marcar cada afirmación técnica como **[VERIFICADO]**, **[DOCUMENTADO]**, **[HIPÓTESIS]** o **[NO VERIFICADO]**.
- Registrar comandos, rutas, hashes, parámetros, resultados y errores que permitan reproducir el trabajo.
- Actualizar este documento al terminar cada tarea sustancial, incluyendo decisiones, archivos afectados y próximos pasos.
- No incluir ROMs, datos protegidos del juego, credenciales ni secretos en el repositorio.

## Contexto técnico recuperado

Los siguientes puntos proceden del contexto resumido de una conversación anterior. Se deben volver a comprobar antes de tratarlos como resultados vigentes:

- **[NO VERIFICADO]** Se trabajó en atlas gráficos OBJ y BG de Area 1.
- **[NO VERIFICADO]** Se desarrolló o utilizó un extractor en Python.
- **[NO VERIFICADO]** Se analizaron estructuras de metasprites y el directorio/área de datos asociado a `$8B:8000`.
- **[NO VERIFICADO]** Se estudiaron las rutinas `$80:D977` y `$80:D9A7`.
- **[NO VERIFICADO]** Quedó pendiente relacionar grupos de metasprites con las formas de Firebrand, identificar gráficos OBJ y paletas, reconstruir animaciones y generar capturas BMP de frames.
- **[NO VERIFICADO]** Se mencionó un objetivo de captura de 546 frames y una auditoría de problemas en fases A–D del capturador. No se dispone aquí del detalle completo de esos siete problemas ni de una confirmación del estado actual.

## Repositorios identificados

Repositorios visibles mediante la conexión de GitHub:

1. [DemonsCrestSNESRecomp](https://github.com/bfmvjordy-droid/DemonsCrestSNESRecomp) — repositorio específico de recompilación de Demon's Crest.
2. [DemonsCrestNativePort](https://github.com/bfmvjordy-droid/DemonsCrestNativePort) — proyecto de port nativo.
3. [DemonsCrestPythonPort](https://github.com/bfmvjordy-droid/DemonsCrestPythonPort) — proyecto Python.
4. [snesrecomp](https://github.com/bfmvjordy-droid/snesrecomp) — framework de recompilación SNES.

**[VERIFICADO, lectura de documentación pública]** El README de DemonsCrestSNESRecomp describe una recompilación nativa de PC basada en snesrecomp: el código 65816 se traduce a C y el hardware SNES se emula. También documenta funciones de grabación/captura y advierte que las capturas deben coordinarse con el avance de frame. Esto es contexto del runner/recompilación, no prueba de que la extracción HD esté completada.

**Permisos:** la consulta del repositorio DemonsCrestSNESRecomp mostró permisos de push en la conexión usada en esta sesión. No se ha realizado ninguna modificación previa a este archivo.

## Auditoría de solo lectura — 2026-12-29

### DemonsCrestPythonPort

**[DOCUMENTADO, README.md leído en GitHub]** Este repositorio se identifica como implementación viva en Python + raylib y dice contener assets derivados de ROM, capturas, documentación de investigación y pruebas. Su README declara que `assets/generated/` y `captures/` están ignorados por Git y se regeneran localmente con `tools/build_assets.sh`, usando la ROM USA propia y las capturas locales. Por tanto, el árbol público no garantiza que estén disponibles los binarios/capturas reales del usuario.

**[DOCUMENTADO, README.md]** El README enumera el pipeline:
- `tools/dc_extract/` para extracción y horneado de recursos.
- `tools/oracle/` para capturas y consultas al runner de referencia.
- `tools/build_assets.sh` como entrada de regeneración.
- `dcpy/assets.py`, `dcpy/anim.py` y `dcpy/render.py` como consumidores/renderizador de recursos.
- `docs/SPRITE_SHEET_EXTRACTION.md` como guía de extracción de hojas de sprites.

**[DOCUMENTADO, docs/SPRITE_SHEET_EXTRACTION.md leído]** La guía especifica que:
- Los sheets de referencia están en `docs/sprites/*.gif` y `*.png`; suelen ser imágenes estáticas etiquetadas y no cronologías animadas.
- Los recursos creados por el proceso de sheets se escriben en `assets/authored/sprites/<target>/` y en JSON de animación authored.
- No se debe editar `assets/generated/` para ese flujo; es contenido derivado de ROM y regenerable.
- La herramienta principal genérica es `tools/dc_extract/bake_sheet_anim.py`, con apoyo de `sheet_report.py`, `sheet_captions.py` y `sheet_lib.py`.
- Para sprites con captura real del juego, la guía prioriza el pipeline OAM/ROM sobre usar un sheet de referencia como cronología.
- El inventario de la guía marca varios bosses y las cinco formas authored como hechos, pero deja pendientes Holothurion, partes de Crawler/Ovnunu/Scula, enemigos y NPCs. Estos son estados documentados en esa guía, no verificación de los assets locales en esta sesión.

**[DOCUMENTADO, README.md]** El README de Python declara que las formas authored 1–5 están en `player_forms.json`; la forma base usa `player_anim.json`. También declara que el contenido de campaña sigue incompleto y enumera especies y pistas de audio pendientes. Esto no debe confundirse con el estado específico de extracción HD.

### DemonsCrestNativePort

**[DOCUMENTADO, README.md leído en GitHub]** El README describe un port C11 + raylib de referencia. Entre las capacidades de extracción que documenta están:
- decodificador de metasprites OAM desde `$8B:8000`;
- atlas BG por área, extraídos de CHR/paletas;
- extracción de sprites del jugador/objetos desde OAM;
- extracción de especies mediante capturas del oracle y herramientas en `tools/dc_extract/`;
- generación de imágenes y JSON de animación por especie.

El README indica además que seis formas están implementadas en la lógica, pero que aún hacen falta sheets/animaciones OAM reales por forma. Es una distinción importante entre lógica de forma y arte visual completo.

### DemonsCrestSNESRecomp

**[DOCUMENTADO, README.md leído previamente]** El proyecto es un runner/recompilación nativa de PC basada en SNESRecomp. Su documentación describe captura/avance determinista de frames. El README señala que una captura de pantalla no avanza el juego por sí misma y que los clientes deben sincronizar la lectura con el frame objetivo. No se ha auditado aún el código del capturador en esta sesión.

## Hallazgos y límites de esta auditoría

- **[VERIFICADO]** Los tres README y la guía de sprite sheets mencionados fueron leídos desde la rama pública `main` mediante GitHub.
- **[NO VERIFICADO]** No se descargaron ni inspeccionaron los assets locales ignorados por Git (`assets/generated/`, `assets/authored/` si está ignorado, `captures/`).
- **[NO VERIFICADO]** No se ejecutó ningún extractor, capturador, build ni prueba.
- **[NO VERIFICADO]** No se inspeccionaron todavía los contenidos completos de `bake_sheet_anim.py`, `sheet_lib.py`, el decodificador OAM ni las rutinas de memoria citadas en el resumen histórico.
- **[NO VERIFICADO]** No se puede confirmar desde los repositorios públicos el objetivo histórico de 546 frames ni el resultado de las fases A–D del capturador.

## Próximas tareas

1. Leer `docs/TOOLING.md`, `docs/SESSION_HANDOFF.md` y los documentos específicos de OAM/metasprites.
2. Inspeccionar `tools/dc_extract/bake_sheet_anim.py`, `sheet_lib.py` y las herramientas OAM citadas por la documentación.
3. Localizar la implementación concreta del decodificador `$8B:8000` y contrastar las rutinas `$80:D977` y `$80:D9A7` con el código/documentación.
4. Determinar qué recursos están versionados y cuáles requieren archivos locales del usuario.
5. Actualizar el estado de esta auditoría después de cada lectura o prueba, sin modificar assets ni código sin autorización.

## Registro de cambios

### 2026-12-29 — Creación inicial
- Se crea este documento para conservar el contexto recuperado y evitar perder decisiones entre conversaciones.
- No se modifican otros archivos.
- No se afirma que los resultados históricos estén verificados en el estado actual del repositorio.

### 2026-12-29 — Primera auditoría documental de repositorios
- Se inspeccionaron los README de DemonsCrestPythonPort y DemonsCrestNativePort y la guía `docs/SPRITE_SHEET_EXTRACTION.md`.
- Se identificó que el pipeline más relevante para continuar la investigación está en DemonsCrestPythonPort.
- Se constató que assets generados y capturas locales están ignorados por Git, por lo que no se presume acceso a esos datos.
- No se modificó ningún archivo de código ni recurso del juego.


## Auditoría técnica del pipeline de sprites — 2026-12-29

### Herramientas y flujo documentados en DemonsCrestPythonPort

**[DOCUMENTADO, `docs/TOOLING.md` y `tools/dc_extract/bake_sheet_anim.py`]**
- `bake_sheet_anim.py` define especificaciones medidas por objetivo (sheet, especie/forma, bandas o cajas manuales, duración y recuentos esperados) y genera PNGs y metadatos authored.
- El flujo mantiene un subdirectorio por objetivo bajo `assets/authored/sprites/<target>/`, para evitar colisiones y permitir rehacer una extracción sin borrar otras.
- Las entradas de enemigos/bosses se fusionan en `assets/authored/species_anim.json`; las formas de jugador se escriben en `player_forms.json` (formas 1–5) o `player_anim.json` (forma base).
- La librería `sheet_lib.py` ofrece análisis de sheets, extracción de poses, composición de hojas de contacto y anclaje. La documentación indica que el recorte se hace con cajas/bandas medidas y que el fondo se elimina por inundación desde los bordes para preservar píxeles oscuros interiores.
- Los sheets etiquetados no son una cronología fiable de animación; para capturas reales se prefiere el pipeline OAM/oracle.

### OAM y sprites derivados directamente del juego

**[DOCUMENTADO, README.md de DemonsCrestNativePort]**
- El port nativo declara un decodificador de metasprites OAM en `$8B:8000`.
- También declara que los sprites de especies se recuperan mediante capturas del oracle, coincidencia de firmas OAM con `match_group_from_oam.py` y composición mediante `compose_rom_metasprite` en `bake_rom_species.py`.
- La documentación declara 23 de 25 especies referenciadas por salas con arte propio (261 de 269 objetos colocados, 97%). Esta cifra es un estado declarado por el README; no se ejecutó aquí una auditoría de assets ni una regresión para verificarla.
- La documentación advierte que el juego puede transmitir CHR OBJ distinto por frame de animación; por ello, para el Hippogriff se hornea cada pose con el VRAM/CGRAM del frame que la dibuja. Esto explica por qué una captura aislada puede no contener todos los tiles de una animación.

### Límites y conclusiones

- **[VERIFICADO]** Se leyó la documentación de herramientas y el código de `bake_sheet_anim.py`; también se leyó el README del port nativo.
- **[NO VERIFICADO]** No se ha inspeccionado todavía el cuerpo completo del decodificador OAM ni se han ejecutado `match_group_from_oam.py` o `bake_rom_species.py`.
- **[NO VERIFICADO]** No se han abierto ni comparado atlas PNG, capturas VRAM/OAM/CGRAM ni salidas locales, ya que los assets y capturas necesarios pueden estar ignorados por Git.
- **Conclusión provisional:** el camino técnicamente más fiel para recuperar sprites originales es el pipeline de captura OAM + VRAM/CGRAM + composición de metasprite. El baker de sheets etiquetados es una vía secundaria para cubrir huecos, no una fuente de timing original.

### Próximo paso
Inspeccionar los archivos concretos `match_group_from_oam.py`, `bake_rom_species.py`, `extract.py` y las rutinas de decodificación OAM del port nativo; determinar entradas/salidas, supuestos de formato y dependencias de capturas locales. Después, revisar específicamente el camino de Area 1 y las referencias históricas a `$80:D977` y `$80:D9A7`.

### 2026-12-29 — Segunda auditoría documental
- Se registró el diseño de `bake_sheet_anim.py` y la distinción entre extracción por sheets y extracción OAM del juego.
- Se documentó el pipeline OAM descrito por el README del port nativo y sus límites de verificación.
- No se modificó código ni assets.
