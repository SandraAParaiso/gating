# gating

- `index.html`: el experimento. Los audios se cargan desde `primera_condicion/` y `segunda_condicion/`.
- `resultados.html`: junta los CSV de todos los participantes y genera el Excel de resultados por grupo.

## Qué hace el experimento

1. Diálogo inicial: `grupo`, `condición` (1 – Frutas o 2 – Animales), `participant` (número aleatorio de 6 cifras) y `session` (`001`).
2. Pantalla completa, fondo gris.
3. **Instrucciones** (1 s): «Escriba la palabra que crea que se está pronunciando».
4. Los dos bloques de la condición elegida, con los ensayos en orden aleatorio dentro de cada bloque:

   | Condición | Bucle      | Rutina                       | Archivo de condiciones (PsychoPy) | Ensayos |
   |:---------:|------------|------------------------------|-----------------------------------|--------:|
   | 1         | `trials`   | `primera_condicion_frutas`   | `frutas.xlsx`                     | 10 |
   | 1         | `trials_2` | `primera_condicion_otros`    | `primera_condicion.xlsx`          | 51 |
   | 2         | `trials_3` | `segunda_condicion_animales` | `animales.xlsx`                   | 14 |
   | 2         | `trials_4` | `segunda_condicion_otros`    | `segunda_condicion.xlsx`          | 47 |

5. Cada ensayo: cruz de fijación (0–0,1 s) y audio desde 0 s; a los 0,1 s aparece la caja de texto.
   La **barra espaciadora** termina el ensayo y pasa al siguiente.
6. **Agradecimientos** (1 s): «¡Gracias por participar! :)».
7. `Esc` interrumpe el experimento y guarda lo hecho hasta ese momento
   (en pantalla completa, el primer `Esc` solo sale de pantalla completa; hay que pulsarlo dos veces).

Los tiempos y textos se pueden cambiar en el bloque `CONFIG` al principio del `<script>` de `index.html`.

## Datos de cada participante

Al terminar se **descarga** un CSV en el ordenador donde se ha hecho el experimento:
`GRUPO_PARTICIPANTE_gating_condN_FECHA.csv`.

Una fila por ensayo:

| Columna | Contenido |
|---|---|
| `participant`, `grupo`, `session`, `condicion`, `date`, `expName`, `frameRate` | información de la sesión |
| `block`, `routine`, `cond_var`, `conditions_file` | bucle, rutina y archivo de condiciones de PsychoPy |
| `thisN` | posición del ensayo dentro del bloque (0, 1, 2…) |
| `thisIndex` | fila del Excel de condiciones (0 = primera fila de datos) |
| `stimulus`, `item_num`, `item`, `palabra`, `gate_ms` | audio presentado, p. ej. `02`, `Naranj`, `naranja`, `200` |
| `response` | lo escrito en la caja de texto |
| `key`, `rt` | tecla (`space`) y tiempo de respuesta en s desde el inicio del ensayo |
| `routine_started`, `routine_stopped`, `sound_started`, `sound_stopped` | segundos desde el inicio del experimento (`sound_stopped` vacío si la respuesta cortó el audio) |

## Resultados de todos los grupos (`resultados.html`)

Abre `https://TU-USUARIO.github.io/gating/resultados.html` y pulsa **Descargar Excel**. 

El Excel tiene tres hojas:

- **Resultados**: una tabla por condición, como el Excel de resultados de clase. Una fila por grupo y, para cada palabra,
  *Media de personas que han identificado la palabra* (fórmula `=aciertos/personas`, p. ej. `=4/6`) y
  *Tiempo de presentación promedio (ms)*. Al final, una fila **TOTAL** con todos los participantes de la condición.
- **Participantes**: para cada participante y palabra, si la identificó (1/0) y con qué duración.
- **Respuestas**: todos los ensayos con la respuesta escrita y si cuenta como acierto, para revisar.

Cómo se puntúa:

- Una respuesta es un acierto si coincide con la palabra sin tener en cuenta mayúsculas, tildes, espacios ni signos
  (`limon`, `LIMÓN` y `Limón` valen).
- **Tiempo de presentación** de una persona = la duración más corta del audio con la que escribió bien la palabra (primer acierto).
- Por grupo: proporción de personas con algún acierto, y media de sus tiempos entre quienes la identificaron
  (la celda queda vacía si nadie la identificó).
- En la página aparece, para cada palabra, la lista de respuestas que **no** se han contado como acierto (plurales, erratas…).
  Puedes marcar las que quieras aceptar y todo se recalcula; la selección se recuerda en ese navegador.
- Los grupos se juntan sin distinguir mayúsculas (`Grupo 1` y `grupo 1` son el mismo). Un mismo CSV cargado dos veces se ignora.
- Acepta también CSV que se hayan abierto y vuelto a guardar con Excel (separador `;`).


## Notas

- Pensado para ordenador con teclado y auriculares. Funciona en Chrome, Edge, Firefox y Safari recientes.
- Los audios se precargan antes de poder pulsar OK, así que no hay retrasos de red durante los ensayos.
- Para cambiar los estímulos, edita la lista `BLOCKS` de `index.html` (rutas de los mp3, una por ensayo) y, si cambian las
  palabras, también `WORDS` en `index.html` y en `resultados.html`.
