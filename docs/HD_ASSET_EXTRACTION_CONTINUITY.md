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

## Estado actual de continuidad

- **[VERIFICADO]** Este archivo se crea como punto central de continuidad.
- **[VERIFICADO]** Se identificaron los cuatro repositorios anteriores.
- **[NO VERIFICADO]** No se ha recuperado el historial completo del chat anterior.
- **[NO VERIFICADO]** No se han inspeccionado todavía todos los archivos, scripts, atlas, capturas ni commits necesarios para reconstruir el estado exacto de la extracción.

## Próximas tareas

1. Inspeccionar el árbol y los commits actuales de los repositorios pertinentes, sin modificar nada.
2. Localizar los scripts de extracción, datos de entrada documentados, atlas y capturas existentes.
3. Revisar el capturador y recuperar su estado real, incluyendo el objetivo de 546 frames si sigue siendo aplicable.
4. Retomar el análisis de metasprites, tablas gráficas y paletas a partir de evidencia reproducible.
5. Actualizar este documento con rutas exactas, comandos, resultados y estado de verificación tras cada tarea.

## Registro de cambios

### 2026-12-29 — Creación inicial
- Se crea este documento para conservar el contexto recuperado y evitar perder decisiones entre conversaciones.
- No se modifican otros archivos.
- No se afirma que los resultados históricos estén verificados en el estado actual del repositorio.
