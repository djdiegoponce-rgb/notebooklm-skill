# YouTube → Gmail Borrador + NotebookLM — Escenarios Make.com

Automatización creada el 29/04/2026 para monitorizar 6 canales de YouTube y crear borradores de Gmail con instrucciones de NotebookLM.

## Canales monitorizados

| Canal | Handle | Channel ID | Scenario ID |
|-------|--------|------------|-------------|
| Uri Sabat | @UriSabatTV | UCfJYyfonhgqd3Pwbx_df4Zw | 9085014 |
| Alejavi Rivera | @alejavirivera | UCxcDzs-4quJV4QsairlFYNg | 9085034 |
| Migue Baena IA | @MigueBaenaIA | UCX_dT6nVtCIHRo_GFOsWK2A | 9085036 |
| Juan Pe Navarro | @juanpe.divisual | UCh0yfHiqN7Rt0jKlOKYjYXA | 9085037 |
| Tengo un Plan Podcast | @tengounplanpodcast | UCJFP-5V2-0BFeVmKifG0H_Q | 9122411 |
| Roca Project | @rocaproject | UCYQgLLpodcast | 9085039 |

## Escenarios individuales (6 canales)

Cada canal tiene su propio escenario que:
- **Trigger**: RSS `rss:TriggerNewArticle` — se activa cuando se publica un nuevo video
- **Acción**: `google-email:createADraft` — crea un borrador en Gmail (no envía)
- **Horario**: Diario a las 09:00 (Madrid)
- **Contenido del borrador**:
  - ⭐ Nuevo video destacado (título, fecha, enlace)
  - Instrucciones para crear un NotebookLM con la URL del video
  - Lista de los otros 5 canales seguidos con enlaces directos

## Escenario consolidado — UN SOLO CORREO (ID: 9147262)

Nombre: `YouTube Digest 6 Canales Borrador Gmail NotebookLM`

Arquitectura:
- **Módulo 1 (Trigger)**: RSS @UriSabatTV — se activa cuando Uri Sabat publica
- **Módulos 2-6**: HTTP GET de los RSS feeds de los otros 5 canales
- **Módulo 7**: `google-email:createADraft` — UN SOLO borrador con los 6 canales

El borrador consolidado incluye:
- Sección destacada con el nuevo video de Uri Sabat (datos completos del RSS)
- Secciones para los otros 5 canales con enlace al último video (extraído del XML via Make.com string functions)
- Instrucciones de NotebookLM para cada canal

> **Nota**: El escenario consolidado se activa cuando @UriSabatTV publica un nuevo video. Los escenarios individuales se activan independientemente para cada canal.

## Cómo crear un NotebookLM con un video

1. Copia la URL del video del borrador de Gmail
2. Abre [NotebookLM](https://notebooklm.google.com)
3. Haz clic en **"Nuevo notebook"**
4. En **"Añadir fuentes"** → pega la URL del video de YouTube
5. NotebookLM procesará el transcripto del video como fuente

## Conexiones Make.com utilizadas

- **Gmail**: `My Gmail connection` (ID: 13418344) — djdiegoponce@gmail.com
- **RSS**: módulo nativo de Make.com (sin conexión OAuth necesaria)
- **HTTP**: módulo nativo de Make.com (sin conexión OAuth necesaria)
