# Cuaderno de experimentos

Lo que probamos, con sus números, también lo que salió mal. Vuelve al [resumen](README.es.md). · [English](EXPERIMENTS.md)

**Cómo leerlo**
- **dB** y **SSIM** miden el parecido con el original. Más es mejor. Un SSIM de 1 es idéntico.

![Qué son los dB, con una foto de ejemplo](img/que_es_db.jpg)

- **crf** es el botón de calidad del compresor: más bajo se ve mejor y pesa más.
- **Compara solo dentro de cada tabla.** Entre tablas cambian el video y las condiciones.

## 1. Las 13 vueltas del motor en la PC

| Vuelta | Fecha (2026) | Qué cambió | Resultado |
|---|---|---|---|
| 1 | 15/12 | La persona hablando deja de dibujarse en Chrome | Video de 6:54: 1129 → **902 s** |
| 2 | 16/12 | Círculo por cuentas directas | El mismo: **866 s** |
| 3 | 17/12 | Giros en Rust, 5 piezas a la vez | El mismo: **713 s** |
| 4 | 18/12 | Los relatos ya no usan Chrome; primera vez con la tarjeta gráfica | El mismo: **873 s**, más lento |
| 5 | 19/12 | Chrome apagado del todo en relatos | El mismo: **798 s** |
| 6 | 19/12 | Color, nitidez y subtítulos en un paso de Rust | El mismo: **559 s** |
| 7 | 20/12 | Nada abre un navegador | Video de 12:21: 697 → **687 s** |
| 8 | 23/12 | Menos memoria por paso, silueta solo en su zona | Video de 4:47: 493 → **310 s** |
| 9 | 24/12 | Memoria contada por lo que gasta de verdad | El mismo, con Chrome abierto: 364-406 → **320 s** |
| 10 | 24/12 | Todas las pistas en una pasada | Con 0, 1 o 10 pistas: **320-321 s** |
| 11 | 24/12 | Un solo pintor de colores para todo | Relato de 5:01 con colores: 494 → **450 s** |
| 12 | 25/12 | La persona se pinta una vez; compresor elegido midiendo | Solo cortado de 6:04 con imágenes: 747 → **241 s** |
| **13** | 28-31/12 | **Un solo programa, una pasada, sin archivos intermedios** | 10 minutos con todo: 572 → 252 → **216 s** |

**La vuelta 4 fue peor que la 3** y se quedó, porque quitar el navegador abría el camino a las siguientes.

## 2. Comprimir el video

### 600 cuadros de un relato

| Compresor | Segundos de procesador | dB | SSIM | Megabits por segundo |
|---|---|---|---|---|
| x265 superfast (el de antes) | 116,3 | 42,97 | 0,9831 | 13,57 |
| **x264 veryfast ajustado, crf 19,2** | **31,4** | 42,40 | 0,9838 | 11,71 |
| **x264 veryfast ajustado, crf 19,8** | **30,8** | 42,05 | 0,9831 | 10,66 |
| x264 faster | 44,3 | 42,23 | 0,9838 | 10,76 |
| x264 fast | 49,9 | 42,30 | 0,9840 | 10,39 |
| x264 medium | 57,2 | 42,23 | 0,9836 | 9,60 |

### 600 cuadros de una grabación limpia

| Compresor | Segundos de procesador | dB | SSIM | Megabits por segundo |
|---|---|---|---|---|
| x265 superfast crf 17,8 | 87 | 43,27 | 0,978 | 7,3 |
| x265 medium crf 17 | 194 | 45,33 | 0,985 | 10,4 |
| x265 faster crf 16,2 | 114 | 46,62 | 0,988 | 11,3 |
| x264 superfast crf 17 | 33 | 45,23 | 0,988 | 21,9 |
| x264 veryfast crf 16 | 45 | 43,86 | 0,985 | 13,0 |
| x264 medium crf 17 | 101 | 44,37 | 0,985 | 12,4 |
| AV1 (SVT) nivel 10, crf 16 | 38 | 43,09 | 0,980 | 11,8 |
| AV1 (SVT) nivel 8, crf 20 | 75 | 43,49 | 0,980 | 9,1 |

### Descartado

| Idea | Qué pasó |
|---|---|
| El chip AMD de la PC en H.264, en relatos y noticias | A igual calidad pesa un 43 % más |
| El mismo chip en «Solo cortado», siempre | 5:45 en 94 s, pero 719 MB contra 551. Ahora se mide con cada grabación |
| El chip AMD en H.265 | Pesa entre un 60 y un 74 % más para la misma calidad |
| Chip y x264 a la vez | 17 a 19,6 s contra 14,3 del chip solo |
| Dos compresores del chip AMD a la vez | 19,8 s contra 11 de uno solo |
| Un solo x264 con 16 hilos | Un tercio de segundo borroso tras un cambio de imagen |
| x264 superfast en vez de veryfast | Pierde 0,45 dB y pesa un 9 % más |
| x264 sin trellis | Pierde 0,5 dB |
| x265 ultrafast | Pierde 3 dB |
| x265 más nuevo | Igual en este equipo |
| AV1 | Rápido, pero más pesado a igual calidad; no confirmamos que las redes lo acepten |
| Compresores en Rust (rusty_h264, rav1e) | Descartados por sus datos publicados; no los medimos |
| Más de 20 ajustes sueltos de x264 y x265 | Ninguno ahorró sin perder calidad |

## 3. Juntar capas y mover cuadros

| Cambio | Antes | Después |
|---|---|---|
| Leer directo en memoria compartida con la tarjeta | 11,8 ms por cuadro | **1 ms** |
| Pasar al formato de video en la tarjeta | 3,95 ms | **1,2 ms** |
| Red que recorta a la persona, entrada en la tarjeta | 3,1 ms | **2,0 ms** |
| Pintar a la persona una sola vez en Rust | 97 ms | **10,9 ms** |
| Fondo borroso en paralelo | 340-410 ms | **11 ms** |
| Recortar a la persona de un video de pista | 193 ms | **28 ms** |
| Tuberías entre programas a trozos de 64 KB | 42,6 s | **39,3 s** (80 s de video) |

### La red neuronal que iba peor con más hilos

![Más hilos no siempre es más rápido](img/hilos.svg)

| Hilos | Procesador por cuadro | Espera por cuadro |
|---|---|---|
| **1** | **8,3 ms** | 8,4 ms |
| 2 | 14,8 ms | 8,4 ms |
| 4 | 20,8 ms | 6,1 ms |
| 8 | 32 ms | 4,6 ms |
| 16 | 78,6 ms | 5,3 ms |

Elegimos 1 hilo y varias redes a la vez: gasta 9 veces menos procesador.

### Descartado

| Idea | Qué pasó |
|---|---|
| Leer los videos con la tarjeta | 47 a 50 s contra 41 a 43: frena la memoria |
| Juntar dos capas con FFmpeg y Vulkan | 115 cuadros por segundo contra 291 con el procesador |
| Más piezas a la vez | 385 cuadros por segundo con 4 procesos, 354 con 12: la memoria se satura |
| Colas de 20 o 40 cuadros | Igual |
| Compilar para instrucciones más nuevas | 22,1 y 22,7 s contra 23,4 en una prueba; nada en otra |
| Blood, un compilador experimental | Un 7 % solo en la nitidez, y está en versión muy temprana |

## 4. Dibujar noticias sin navegador

| Cambio | Antes | Después |
|---|---|---|
| Juntar las escenas por franjas y no repintar lo que no cambia | 9,9 cuadros por segundo | **59,8** |
| Noticia de 60 s con todo | 226 s | **62 s** |
| Cambiar cómo guarda memoria cada hilo en Windows | 82,6 s | **21,6 s** |
| Noticia con videos dentro | 176 s | **35 s** |

Un detalle caro: con 12 hilos, el **65 % del tiempo** se iba en un punto común de Windows por el que pasaban todos.

**Plantillas animadas, de 1:03 a 0:39** (video de 1:02). Con más hilos no se arreglaba: 14 o 16 daban un 3 % y pedían 700 MB más. Lo que funcionó fue no repetir dibujos:

![Las piezas de una plantilla animada](img/plantilla_capas.jpg)

| Cambio | Milésimas por cuadro (un hilo) |
|---|---|
| Antes: se dibujaba todo en cada cuadro | 101 |
| El fondo se dibuja una vez y por cuadro solo se calcula dónde va cada pieza | 64 |
| La escena que gira se parte en capas guardadas | 53 |
| El globo, con sus puntos calculados en Rust | 50 |

Partir una escena en capas tiene trampas: lo que va suelto debe quedar encima de lo que va en fila, una caja de tamaño cero no se puede partir, y lo que todavía no se ve tiene que seguir ocupando su sitio. Las vimos al comparar 48 cuadros de las 10 plantillas en 3 colores.

## 5. El celular (Poco F7 Pro)

| Prueba | Qué pasó | Quedó |
|---|---|---|
| Exportar dentro de Chrome | 8:25 en 11:32. Lo que frena es juntar las capas dentro del navegador | No |
| Primer motor suelto en Rust, con menos funciones | 2:31, y luego 2:02 | Se completó |
| Dos compresores, primer intento | 2:18 a 2:31 con el teléfono a 39-44 °C: más calor y sonido atrasado | Entonces no |
| Dos compresores, tras reducir letras y sonido a la mitad | **1:30** a 38 °C, 1:52 a 43 °C; con uno, 2:33 | **Sí** |
| H.265 y otros modos del chip | Ninguno gana de verdad | No |
| Noticias, primera versión | 16 s en 56, con 4,5 GB. **El teléfono se reinició** | No |
| Noticias con tope de memoria y freno por calor | 1:24 en **1:01** | **Sí** |
| Solo audio de 8:25: MP3 | De 65 a **11 s** | **Sí** |
| Solo audio de 8:25: WAV / M4A | De 51 a **11 s** / de 38 a **24 s** | **Sí** |

![La noticia que reinició el teléfono](img/memoria_celular.svg)

A 43 °C, el chip baja de golpe: de 7,2 a 9,2 milésimas por cuadro.

## 6. Voz a texto

Con **una sola voz**. El texto de referencia favorece un poco a Google.

| Modelo | Error |
|---|---|
| Google, en la nube | 3,2 % |
| Cohere 2 grande, en la PC | 3,2 %; tarda casi lo que dura el audio |
| Nano | 8,3 % |
| Parakeet | 13,1 % |
| CrisperWhisper small | 13,9 % |

- Partir el audio en dos mitades bajó las palabras que faltaban **de 25 a 2**. Pedir otra vez el mismo audio daba la misma respuesta.
- **Alinear palabras en Rust**: el modelo bajó de 1.204 a 904 MB y ninguna de 18.994 palabras cambió. A mitad de tamaño (603 MB), 1 de unas 6.100 se movía 20 milésimas, y se descartó.

## 7. Cortar errores y repeticiones

![Un minuto de audio real, antes y después](img/limpiar_onda.png)

| Prueba | Qué pasó | Quedó |
|---|---|---|
| Redes pequeñas propias, con 18 videos | De 67 a 76 % encontrado, a 1 aviso falso por minuto | Sí |
| Un modelo local de decisiones | No mejora; 3,4 s por frase y 4 GB | No |
| Memoria de frases que la persona suele cortar | Acierta 0 de 143 | No |
| Aprender el color de los avisos con más videos | Se estanca en 92 % desde 8 a 11 videos | Tope |
| Aprender los bordes del corte | De 86,4 a 86,6 % | No |
| Comparar por significado | De 38 a 42 de 45 repeticiones; por letras, 43 | No |
| Pausa larga como señal de error | Solo 14 de 65 lo eran | No |

## 8. Teleprompter que sigue la voz

![Teleprompter](img/editor_teleprompter.jpg)

8 grabaciones: a cuántas palabras de la voz queda el texto, de media.

| Método | Distancia |
|---|---|
| Velocidad fija | 14,9 palabras |
| Por el volumen y las pausas, sin internet | **2,3 palabras** |
| Reconociendo palabras (simulado) | 1,8 palabras |
| Por el volumen, siguiendo un único sitio posible | 137: se pierde y no vuelve |

## 9. Elegir los mejores momentos para clips

29 videos, comparados con «lo más repetido» de YouTube. **Elegir al azar da 0,99.**

| Método | Resultado |
|---|---|
| Clips cortos, puntaje propio | 1,05 |
| Clips cortos, con nota de una IA | 0,93, peor que el azar |
| Clips largos, de 75 a 90 s | Empatan con el azar |

Es una mejora muy pequeña. No tenemos un método que adivine lo viral.

## 10. Errores que nos costaron caro

### El círculo que temblaba

El editor puede enseñar la cara de quien habla dentro de un **círculo que se mueve por la pantalla**. En vez de deslizarse, daba saltitos.

![El círculo temblando y arreglado](img/circulo_temblaba.gif)

![Cuadro por cuadro, dónde salía y dónde debía estar](img/circulo_temblaba.jpg)

**Por qué:** la orden de moverse llegaba un poco antes o un poco después, según lo ocupada que estuviera la PC. Dos exportaciones del mismo video solo coincidían en el 62 % de los cuadros.
**Arreglo:** calcular el sitio con la hora exacta de cada cuadro. Coincidieron al 100 %.

### El título que aparecía a media pantalla

![El título que saltaba](img/titulo_saltaba.svg)

**Por qué:** lo que todavía no se veía no ocupaba sitio, así que el título se colocaba como si estuviera solo. Al aparecer lo demás, saltaba.
**Arreglo:** lo invisible guarda su lugar desde el principio.

### Comparar con los cuadros corridos

Para saber si un video perdió calidad se compara cuadro con cuadro. Si uno va adelantado, la nota sale mala aunque el video esté bien.

![Comparar bien y comparar un cuadro tarde](img/cuadros_corridos.jpg)

**Nos pasó con el celular:** una primera medida daba 26,8 dB. Al alinear los cuadros eran 37,7.

### Subir a la tarjeta dos veces lo mismo

El mismo cuadro viajaba dos veces a la tarjeta gráfica. El video salía bien y nadie lo notaba. Junto con las esperas, costaba más de un minuto en un video largo.

### Optimizar lo que no frena

Probamos a comprimir con el chip de la tarjeta en el motor viejo y casi no ayudó. Lo que frenaba eran las copias en el disco:

![Antes, varios programas con copias; ahora, una sola pasada](img/una_pasada.svg)

### Creer una sola medición

La misma prueba, sin cambiar nada, dio 117 segundos una vez y 131 otra. Con una sola medida se puede creer que algo mejoró cuando solo tuvo suerte.

### Quedarse sin memoria no siempre da error

En la PC, un programa se quedó girando para siempre sin escribir nada. En el celular, el teléfono se reinició (está arriba, en la parte del celular).
