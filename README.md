# Movistar Colombia EPG

Fuente exclusiva: Movistar TV Colombia (API de contenido de Telefónica, región `co`, catálogo `33`, locale `es-CO`).

## Archivos publicados

- `epg.xml`
- `epg.xml.gz`
- `validation.json`

## Actualización

GitHub Actions ejecuta la extracción automáticamente cada 3 horas, en el minuto 17, y publica los archivos en la rama `gh-pages`. También permite ejecución manual.

## Identificadores

Los canales se identifican con el prefijo `movistar.co.` y un identificador normalizado derivado del nombre del canal.

Los horarios se serializan en UTC, siguiendo la estructura XMLTV de `ottlat/mov.pe`.

Este repositorio es independiente de los demás proyectos de OTTLAT.
