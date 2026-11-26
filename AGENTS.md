# dam · CLI de ficheros (proyecto 2 · CLI-DAM)

Nacida en 1º DAM pero pensada para cualquiera que mueva apuntes, documentos o
fotos: navegación, plantillas vacías y acciones definidas fuera del código.

## Stack y órdenes

- Python 3.12 + Typer + Rich, gestionado con uv (src layout, paquete src/dam).
- Ejecutar: `uv run dam --help` · Validar config: `uv run dam validar` ·
  Acciones: `uv run dam acciones` · Salud de la IA: `uv run dam comprobar-ia` ·
  Pruebas: `uv run pytest` (46) · Revisor del staged: `scripts/revisar.sh`.
- Cada acción de ./acciones.json es además orden directa (`dam copia-apuntes
  --simular`); registro en cli.py `_registro_directo`, nombres reservados con
  aviso. Versión actual: 1.2.0 + sección [Sin publicar] del CHANGELOG.
- Códigos de salida: 0 bien · 1 fallo · 2 uso · 3 config · 4 sin IA (el resto
  sigue funcionando sin red ni clave).

## Normas

- Mensajes y comentarios en español; código claro antes que listo.
- pathlib siempre, encoding="utf-8", nada de os.system ni shell=True: tiene que
  funcionar en Linux, Windows y macOS.
- Nunca ejecutes acciones sobre carpetas reales: solo en ~/pruebas-tareas y con
  --simular. Los comandos `dam ejecutar` los lanza el alumno, nunca tú.
- No toques .env ni escribas claves en ningún fichero. No hagas git push ni
  commits: los hace el alumno.
- Antes de cambiar un fichero, explica en 2-3 líneas qué vas a hacer.
- Las acciones viven en acciones.json (esquema en el README y en la skill
  acciones-json); añadirlas no exige tocar el código salvo tipos nuevos.
