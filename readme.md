# gating

Versión web (HTML + JavaScript, sin dependencias) del experimento de *gating* creado originalmente en PsychoPy.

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

### Enlaces para cada grupo

Los campos del diálogo se pueden rellenar desde el enlace, así cada grupo recibe el suyo y no se equivoca de condición:

```
https://TU-USUARIO.github.io/gating/?grupo=Grupo%201&condicion=1
https://TU-USUARIO.github.io/gating/?grupo=Grupo%202&condicion=2
```

(`%20` es un espacio. También admite `participant` y `session`.)

## Datos de cada participante

Al terminar se **descarga** un CSV en el ordenador donde se ha hecho el experimento:
`GRUPO_PARTICIPANTE_gating_condN_FECHA.csv`. Los alumnos te lo entregan (Moodle, carpeta compartida…).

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

Opcional: con [DataPipe](https://pipe.jspsych.org) los CSV se guardan solos en un proyecto de OSF en vez de descargarse
(pon su *experiment ID* en `datapipeExperimentId` dentro de `CONFIG`). Si el envío falla, el CSV se descarga como respaldo.

> No subas datos de participantes al repositorio: si es público, cualquiera puede verlos. El `.gitignore` ya excluye la carpeta `data/`.

## Resultados de todos los grupos (`resultados.html`)

Abre `https://TU-USUARIO.github.io/gating/resultados.html`, arrastra todos los CSV (se pueden añadir en varias tandas)
y pulsa **Descargar Excel**. Los archivos no salen de tu navegador.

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

## Publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (p. ej. `gating`).
2. Sube todo el contenido de esta carpeta: `index.html`, `resultados.html`, `readme.md`, `.gitignore`,
   `primera_condicion/` y `segunda_condicion/`.
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   rama `main`, carpeta `/ (root)` → **Save**.
4. Al cabo de un minuto estará en `https://TU-USUARIO.github.io/gating/`.

## Probarlo en tu ordenador

Abrir `index.html` con doble clic **no funciona**, y tampoco en vistas previas de archivos (por ejemplo, la de la app de Claude):
en esos casos la página no sabe en qué carpeta está y no encuentra los audios. Arranca un servidor local en esta carpeta:

```powershell
python -m http.server 8000
```

y abre <http://localhost:8000> (experimento) o <http://localhost:8000/resultados.html> (resultados).
`resultados.html` sí funciona abierta con doble clic.

## Notas

- Pensado para ordenador con teclado y auriculares. Funciona en Chrome, Edge, Firefox y Safari recientes.
- Los audios se precargan antes de poder pulsar OK, así que no hay retrasos de red durante los ensayos.
- PsychoPy no aplica la ventana de Hamming a los sonidos cargados desde archivo, así que aquí tampoco: los mp3 suenan tal cual.
- Para cambiar los estímulos, edita la lista `BLOCKS` de `index.html` (rutas de los mp3, una por ensayo) y, si cambian las
  palabras, también `WORDS` en `index.html` y en `resultados.html`.
