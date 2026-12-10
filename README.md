# PracticaBioestadística

Exámenes prácticos individualizados de Bioestadística con Python, para la asignatura Bioestadística (1964) del Grado en Medicina de la Universidad Miguel Hernández de Elche. Es una aplicación web de un solo fichero y no necesita servidor.

**Usar la app:** https://fborrasumh.github.io/practicabioestadistica/
Para abrir directamente un examen: `?examen=ord-2026-27`.

## Qué hace

**Para el estudiante**
- Se identifica con sus apellidos, su nombre y el **código del aula**, que el profesorado proyecta al empezar. Con esos tres datos se genera su semilla, así que cada estudiante tiene datos distintos y nadie puede generar su examen antes de tiempo.
- Responde **30 preguntas en orden**. Al confirmar una respuesta, o dejarla en blanco, pasa a la siguiente y no puede volver atrás.
- Programa y ejecuta **Python en el navegador** (Pyodide 0.27.7, con numpy, pandas, scipy y matplotlib) y escribe el resultado numérico.
- Su código debe terminar mostrando el resultado con `print(f"solucion={resultado}")`. Al corregir se comprueba que lo que muestra coincide con la respuesta escrita.
- Tiene **120 minutos** de tiempo activo. Si el tiempo se acaba, el examen se cierra con lo que tuviera respondido.
- **Pausas** (si el examen las permite: `pausas: true`): al confirmar una respuesta puede elegir «Confirmar y pausar el reloj». El tiempo se detiene antes de que vea la pregunta siguiente. No hay límite de pausas y se reanuda sin clave, incluso después de cerrar la página, siempre en el mismo navegador.
- **Ampliar el tiempo**: junto al reloj hay un botón «+ tiempo» que solo funciona con la clave del profesorado, que indica cuántos minutos añadir (de 1 a 240). Está disponible durante el examen, en la pausa y en la pantalla de bloqueo, también cuando el tiempo ya se ha agotado (entonces los minutos cuentan desde ese momento). Queda registrado en el fichero y la corrección lo tiene en cuenta al revisar la duración.
- Si **recarga o cierra la página con una pregunta a la vista**, el examen se bloquea hasta que el profesorado escribe su clave en ese ordenador. El reloj no se detiene.
- Al terminar se descarga `APELLIDOS_NOMBRE.json`, en mayúsculas, sin tildes ni ñ y con `_` en lugar de los espacios. Por ejemplo, «García Peña, José María» da `GARCIA_PENA_JOSE_MARIA.json`.

**Para el profesorado** (botón «Profesorado», con clave)
- **Corrección en lote**: arrastra los ficheros JSON. La app regenera el examen de cada estudiante, calcula las soluciones con Python y compara sus respuestas con una tolerancia que depende de los decimales pedidos. Todas las preguntas valen lo mismo y los errores no restan.
- **Comprobación del código** (no cambia la nota): se ejecuta el código que el estudiante tenía en el editor al confirmar cada pregunta y se marca si *coincide*, *coincide pero sin «solucion=»*, si *la respuesta no aparece en la salida*, si *el código da error* (o tarda más de 20 s) o si el *código está vacío*. Se ve en cada pregunta, en una columna de resumen y en los dos CSV.
- **Notas en CSV** (se abre en Excel) con una columna por pregunta. Hay además un CSV de detalle por pregunta con la respuesta del estudiante y la solución.
- **Avisos** por estudiante: sello no válido (fichero editado), fichero renombrado, entregas duplicadas, datos que no corresponden al nombre y al código del aula, enunciados que no coinciden y tiempo activo superior al del examen más las ampliaciones. También se muestran las salidas de la ventana, las reanudaciones y las pausas (número y minutos).
- **Vista previa** del examen de cualquier estudiante, con las soluciones, para revisar las preguntas antes del examen y atender las revisiones.

## Banco de preguntas y reparto

Las preguntas se reparten de forma proporcional al número de temas impartidos en el curso 2026/2027:

| Bloque | Temas | Preguntas |
|---|---|---|
| Python | 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 130, 140 | 13 |
| Procesado de datos | 160, 170, 190, 200 | 4 |
| Probabilidad | 250, 270, 280, 290, 300, 310 | 6 |
| Inferencia | 360, 370, 380, 390, 400 (independientes y pareadas), 410 | 7 |

Cada plantilla (`src/banco.js`) genera los datos a partir de una semilla y lleva una **solución de referencia en Python**. La solución no se calcula en el ordenador del estudiante. Las pruebas generan 300 variantes de cada plantilla y ejecutan los datos y la solución en CPython. Siete plantillas se contrastan, además, con fórmulas de manual.

## Añadir un examen nuevo

1. Añade una ficha a `EXAMENES` en `src/banco.js` con un `id` y una `sal` nuevos y la lista de plantillas.
2. Genera las huellas del código del aula y de la clave en «Profesorado → Huellas para cambiar las claves» y pégalas en `aulaHash` y `profHash`.
3. **No modifiques una plantilla que ya se haya usado en un examen.** Si lo haces, los exámenes ya realizados dejarían de poder corregirse igual. Para mejorarla, crea una plantilla nueva con otro `id`.
4. Ejecuta `python3 build.py`.

## Privacidad

Durante el examen no sale nada del ordenador: las respuestas, el código y los tiempos se guardan en el navegador y viajan solo en el fichero que entrega el estudiante. Python se descarga de jsDelivr la primera vez. La página solo contiene las **huellas** (PBKDF2) del código del aula y de la clave del profesorado, nunca las claves. Los casos clínicos son inventados.

## Límites

- **Sin servidor no hay control absoluto.** El sello del fichero detecta las ediciones a mano, pero no es una firma: su clave está en el código de la página. Por eso la nota se recalcula siempre al corregir y la nota del fichero no se usa.
- Quien sepa usar las herramientas de desarrollo del navegador puede saltarse el bloqueo tras recargar. Si abre otra ventana privada, puede empezar de nuevo, aunque con los mismos datos. Esto se ve en la hora de inicio y en las salidas de la ventana: revisa esas columnas.
- El banco de preguntas es público (está en el código). Se conocen los tipos de pregunta, pero no los datos de cada estudiante.
- Con las pausas, un estudiante puede repartir el examen en varios días y consultar entre pregunta y pregunta. No ve la pregunta siguiente hasta que continúa, pero conviene tenerlo en cuenta al decidir si un examen admite pausas.
- La comprobación del código no demuestra autoría: el código puede venir de una IA o de otra persona. Además, lo guardado es lo último que había en el editor al confirmar, que puede no ser exactamente lo que se ejecutó.
- Las salidas de la ventana son una señal informativa: si se permite consultar una IA en otra ventana, habrá salidas legítimas.
- Python necesita conexión la primera vez que se carga en cada navegador. Si la red del aula falla, el estudiante puede resolver con otra herramienta y escribir el número.

## Pruebas

```bash
python3 build.py && node --check all.js
node tests/genera_variantes.js 300 /tmp/variantes.json && python3 tests/comprueba_variantes.py /tmp/variantes.json
python3 tests/oraculo.py
python3 tests/e2e.py   # Chromium + Pyodide local: examen completo, recarga, fin por tiempo y corrección en lote
```

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573).

Licencia MIT.
