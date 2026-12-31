# Cortalisto: cómo hicimos un motor de exportar video en Rust, con todas las mediciones

**Español** · [English](README.md)

**13 vueltas de motor, una PC sin tarjeta dedicada, un celular y todo anotado: lo que funcionó y lo que no.**

![Foto polaroid, carrusel y noticia animada, en movimiento](img/movimiento.gif)

*Tres trozos de video hechos con el editor.*

**Así se ve el editor completo:**

![El editor completo: video, cortes, herramientas y línea de tiempo](img/editor_completo.jpg)

*Arriba, los botones para importar, limpiar el audio, buscar clips y hacer noticias o relatos. A la izquierda, el video. En el centro, la lista de cortes. A la derecha, las herramientas y Exportar. Abajo, la línea de tiempo con las imágenes y la voz.*

> **Beta cerrada.** Por ahora Cortalisto solo lo usa **Eister**, que lo creó, para hacer sus propios videos. Todavía no se puede descargar ni comprar. **Próximamente saldrá la aplicación, con más funciones.**
>
> Página web: **[cortalisto.blogspot.com](https://cortalisto.blogspot.com/)**

Aquí no hay código. Hay tiempos, pruebas, errores y conclusiones de un editor de video real, para que otros no repitan los mismos intentos.

| | |
|---|---|
| **10 minutos de video con todo encendido** | de 9:32 a **3:36** en la misma PC |
| **El mismo relato de 6:04** | PC de escritorio **1:51**; celular **0:43** |
| **8:25 de video en un celular** | de 11:32 (dentro de Chrome) a **1:30** (motor propio en Rust) |
| **Memoria máxima en la PC** | de 3,3-7,4 GB a **1,4-2,5 GB** (hasta 2,8 en noticias de plantilla) |
| **Equipos probados** | **uno de cada**: un Ryzen 7 5700G y un Poco F7 Pro |

## Lo que conseguimos

- **10 minutos de video con todo encendido salen en 3:36**, en una PC **sin tarjeta gráfica dedicada**. Es casi tres veces más rápido que ver el video.
- **En un teléfono, un relato de 6:04 sale en 43 segundos**: más de ocho veces más rápido que verlo.
- **Con nuestro motor anterior, el mismo trabajo tardaba 9:32.** Lo bajamos a menos de la mitad sin quitar ningún efecto.
- **Videos completos, no clips de 10 segundos**: de 6 a 12 minutos, con la persona recortada, imágenes, subtítulos, colores y varias pistas.
- **En noticias con dibujos animados, son los tiempos más rápidos que encontramos publicados entre los que no usan tarjeta dedicada**: de 45 a 64 cuadros por segundo, contra 6,6 a 23 de los otros dos.

Detrás hay **13 vueltas de motor en 17 días** y decenas de pruebas anotadas, también las que salieron mal.

> **Para ser justos:** lo hemos medido en una sola PC y un solo celular, y todavía no hemos exportado el mismo video en CapCut, DaVinci Resolve o Premiere. Lo que falta está en [Lo que falta comprobar](#10-lo-que-falta-comprobar).

- Todos los experimentos, también los fallidos: [EXPERIMENTOS.md](EXPERIMENTOS.md)
- Los números en una tabla: [datos/mediciones.csv](datos/mediciones.csv)

## Qué nos diferencia

### Hecho para que lo maneje una IA, gastando pocos tokens

Un token es el trocito de texto que cobra una IA. Aquí la IA decide lo mínimo y el programa hace lo repetitivo.

- **Todo el editor se puede manejar con otra IA**, por un conector MCP con **89 herramientas**: cortes, imágenes, animaciones, subtítulos, colores, pistas, relatos, noticias y exportar.
- **La IA solo ve 3 de esas 89.** Busca la que necesita cuando la necesita. Así, lo que lee al empezar baja de unas 68.000 letras a 1.900: **36 veces menos**.
- **Hasta 15 pasos en una sola orden.** En vez de 15 idas y vueltas, una.
- **Exportar no gasta ni un token.** Tampoco los subtítulos, las animaciones, los colores ni recortar a la persona: lo hace el programa en tu equipo.
- **También hay modo sin IA** para acomodar imágenes y armar noticias.
- **Lo importante lo aprueba una persona**: la IA propone los cortes, pero no los da por buenos.

### De la idea al video, no solo editar

| Para qué | Qué hace |
|---|---|
| **Relatos** | 29 temas y 105 estilos de dibujo. Con una idea salen el guion, tres primeras líneas para elegir y las instrucciones para crear cada imagen |
| **Noticias** | De un audio a un video vertical con escenas animadas |
| **Películas y series** | Tráiler, fragmentos y fotos libres |
| **Clips** | Busca los mejores momentos de un video largo |
| **Grabar** | Teleprompter que sigue la voz y cámara del celular |

### Cómo se hizo: las ideas de Eister y la IA programando

Cortalisto no salió de pedirle «hazme un editor» a una IA. Desde el primer día, **Eister**, sin ser programador, puso las ideas, probó cada versión, encontró los fallos y mandó corregir. **La IA escribió el código, y muchas veces se quedó trabada** o se conformó antes de tiempo. En esos casos, la salida fue una idea de Eister:

| Dónde se quedó la IA | La idea de Eister | Qué pasó |
|---|---|---|
| Exportar en el celular dentro de Chrome tardaba 11:32 y parecía el límite | Un motor propio en Rust, sin Chrome | **1:30** |
| El motor de la PC tardaba casi lo que duraba el video | Una sola pasada, y a la mitad de tiempo | 10 minutos en **3:36** |
| Las noticias de plantilla tardaban lo mismo que duraban | Quitar trabajo a JavaScript y pasarlo a Rust | De 1:03 a **0:39** |
| Entre dos imágenes se veía un instante negro y ninguna prueba lo avisó | Mirar el video con los ojos: ahí lo encontró | Arreglado |
| Partió los relatos en 105 temas sueltos | Juntarlos: «un solo nicho debería tener todo» | 29 temas |

**Lo que aprendimos:** la IA mide y programa rápido, pero hace falta alguien que diga «esto todavía no está bien» y que proponga otro camino.

## 1. Qué es

Cortalisto es un editor para videos verticales en español (1080x1920 a 30 cuadros por segundo): noticias cortas y relatos de 6 a 10 minutos con una persona hablando. Limpia la voz, acomoda imágenes, pone subtítulos y efectos, y exporta.

El reto era este: **que exportar tarde menos de lo que dura el video, con todo encendido y en una PC sin tarjeta gráfica dedicada.**

## 2. Dónde lo probamos

| | PC | Celular |
|---|---|---|
| Equipo | De escritorio, Windows 11 | Poco F7 Pro, Android |
| Procesador | AMD Ryzen 7 5700G, 8 núcleos y 16 hilos | Snapdragon 8 Gen 3 |
| Gráficos | Radeon integrada (Vega 8) | Adreno 750 |
| Memoria | 16 GB DDR4-3200, **una sola barra** | LPDDR5X |
| Quién comprime el video | El procesador, con x264 | El chip de video del teléfono |
| Condiciones | Chrome abierto (unos 6 GB ocupados) | Pantalla encendida, de 38 a 43 °C |

Sin probar todavía: tarjetas NVIDIA, procesadores Intel, Mac, iPhone y otros Android.

## 3. Los tiempos de hoy en la PC

![Tiempo de exportar antes y ahora](img/antes_ahora.svg)

Vueltas 12 y 13, **el mismo video en cada fila**. En el relato, los 10 minutos y «Solo cortado», el dato de hoy es posterior e incluye las últimas mejoras.

| Video completo | Dura | Vuelta 12 | Hoy | Veces lo que dura |
|---|---|---|---|---|
| Relato con todo encendido (círculo, silueta, colores, 3 pistas, animaciones, frases, carruseles) | 10:00 | 9:32 | **3:36** | 0,36 |
| Relato con la persona en pantalla | 6:04 | 4:53 | **1:53** | 0,31 |
| Voz e imágenes | 12:21 | 8:21 | **3:34** | 0,29 |
| Solo cortado, sin nada encima, con subtítulos | 5:45 | 2:17 | **1:49** | 0,32 |
| Noticia con dibujos animados, solo voz | 1:21 | 1:38 | **0:38** | 0,47 |
| Noticia hecha con plantillas, solo voz | 1:02 | 1:07 | **0:39** | 0,63 |

«Veces lo que dura»: 0,36 significa que 10 minutos de video tardan 3,6 en exportarse. **Menos es mejor.**

**Lo más pesado que se le puede pedir a «Solo cortado»**, medido el 31/12/2026 con el editor completo:

| Qué lleva encima | Dura | Antes | Hoy | Peso |
|---|---|---|---|---|
| 108 imágenes (27 son videos), fondos, videos encima, animaciones, 42 frases y música | 9:40 | 6:27 | **4:40** | 752 MB |
| Un video de fondo detrás de la persona recortada | 4:50 | 3:11 | **2:22** | 819 MB |
| Fotos de fondo detrás de la persona recortada | 4:50 | 2:32 | **1:43** | 685 MB |
| Imágenes | 4:50 | 2:08 | **1:47** | 424 MB |

En los dos casos con fondo, la PC estaba algo ocupada cuando se midió el «antes», así que parte de la mejora viene de ahí.

**El punto débil que quedaba:** las noticias de plantilla tardaban lo mismo que duraban. En ellas se mueve todo en cada cuadro (el fondo, el globo, la cámara), y el programa volvía a dibujar unas 66 piezas cada vez. Ahora los dibujos se hacen una vez, se guardan, y por cuadro solo se calcula dónde va cada uno: de 101 a 55 milésimas por cuadro en un hilo.

## 4. Cómo está hecho el motor

Antes, varios programas se pasaban el video unos a otros y guardaban copias intermedias. Ahora **un solo programa en Rust lo hace todo en una pasada**:

![Antes, varios programas con copias; ahora, una sola pasada](img/una_pasada.svg)

```mermaid
flowchart LR
    A[Leer la grabación] --> B[Pintar con la tarjeta gráfica]
    B --> C[Pasar a formato de video en la tarjeta]
    C --> D[Poner subtítulos]
    D --> E[Comprimir]
    S[Mezclar el sonido] --> F[MP4 final]
    E --> F
```

| Paso | Con qué |
|---|---|
| Leer video | FFmpeg en la PC; el chip del teléfono en el celular |
| Juntar capas, recortes, transiciones, colores y desenfoques | Rust con OpenGL ES 3 |
| Recortar a la persona | Una red neuronal pequeña, dentro del mismo proceso |
| Escenas de noticias | React dibujado **sin navegador** |
| Subtítulos | Un motor de letras propio en Rust |
| Comprimir en la PC | x264 ajustado: dos a la vez, cada uno con medio video |
| Comprimir en el celular | Dos compresores del chip a la vez |

Es la misma base de código en la PC y en el celular.

**Lo que no es nuestro:** FFmpeg lee los videos y x264 los comprime en la PC. Son proyectos excelentes de otras personas. Lo que hicimos nosotros es todo lo que pasa en medio y la forma de coordinarlo.

### Lo que más ayudó

1. **Un solo programa, sin archivos intermedios.** Fue el cambio más grande: 10 minutos con todo, de 572 a 252 segundos.
2. **No esperar a la tarjeta gráfica.** Leer directamente en una memoria compartida bajó un paso de 11,8 a 1 milésima por cuadro.
3. **No subir dos veces el mismo cuadro** a la tarjeta.
4. **Medir el compresor en vez de suponer.** x264 bien ajustado gastó 3,7 veces menos procesador que nuestro x265 anterior, con una calidad parecida.
5. **Dibujar una vez y mover muchas.** En las plantillas animadas, de 1:03 a 0:39.
6. **Un solo hilo por cada red neuronal pequeña.** Con 16 hilos gastaba 78,6 milésimas de procesador por cuadro. Con uno, 8,3.

![Las piezas de una plantilla animada](img/plantilla_capas.jpg)

![Más hilos no siempre es más rápido](img/hilos.svg)

### ¿Queda algo de JavaScript?

| Al exportar | ¿Usa JavaScript? |
|---|---|
| Relatos, «Solo cortado», películas | **No** |
| Cómo sale la persona: círculo, silueta, mitad y mitad, fondo | **No** |
| Subtítulos, colores, animaciones, carruseles, sonido | **No** |
| Noticias con dibujos animados | **Sí, una parte**: dice qué se mueve. El fondo, el globo y los giros ya los calcula Rust |

Esa parte corre dentro del motor, sin abrir ningún navegador. La pantalla del editor sí es una página web, pero eso no afecta a lo que tarda en exportar.

### Lo que hoy la frena

En la PC, el procesador: **x264 se lleva el 56 % y leer los videos, el 32 %.** Antes frenaba la memoria.

## 5. ¿Es más rápido un teléfono que una PC de escritorio?

Si preguntas en internet qué es mejor, un **Ryzen 7 5700G** o un **Poco F7 Pro**, la respuesta típica es la PC. Exportamos **los mismos tres videos en los dos equipos, con el mismo motor**, y esto salió:

![Cuadros por segundo en la PC y en el celular](img/pc_celular.svg)

| El mismo video | Dura | PC | Celular | Gana |
|---|---|---|---|---|
| Relato con la persona, imágenes y efectos | 6:04 | 1:51 a 1:59 | **0:43 a 0:48** | **Celular**, unas 2,5 veces |
| Noticia con escenas dibujadas | 1:21 | 0:41 a 0:44 | 0:39 | Casi empate |
| Noticia hecha con plantillas animadas | 1:02 | 0:41 a 0:44 | 0:41 a 0:44 | Empate |

Antes de la última mejora, las plantillas tardaban 0:57 en la PC y 1:30 en el celular.

### ¿Y la calidad?

La medimos en dB: cuanto más alto, más se parece al original.

![Qué son los dB, con una foto de ejemplo](img/que_es_db.jpg)

Comparamos el relato (1.700 cuadros, solo el brillo) contra una copia sin pérdida hecha en la PC:

| Quién comprime | Peso | Parecido (PSNR) | Parecido (SSIM) |
|---|---|---|---|
| PC, x264 | 403 MB | **41,3 dB** | **0,978** |
| PC, chip de la Radeon | 464 MB | 39,5 dB | 0,967 |
| Celular, chip del Snapdragon | 400 MB | 37,7 dB | 0,966 |

**El celular corre más, pero la PC conserva más detalle con el mismo peso.** La copia sin pérdida se dibujó en la PC, así que una pequeña parte de la diferencia del celular puede venir de cómo redondea su tarjeta gráfica.

### Por qué pasa

| | Ryzen 7 5700G | Snapdragon 8 Gen 3 | Ventaja |
|---|---|---|---|
| Procesador, todos los núcleos (Geekbench 6) | 63 % más | Referencia | **PC** |
| Potencia gráfica teórica | unos 2,0 billones de operaciones por segundo | de 2,3 a 2,8, según la fuente | Celular, por poco |
| Velocidad de la memoria | 25,6 GB/s con una barra (medimos 24) | unos 77 GB/s | **Celular, 3 veces** |
| Comprimir el video | Lo hace el procesador | Lo hace un chip dedicado | **Celular** |

1. **El teléfono tiene un especialista.** Su chip de video comprime mientras el procesador hace otras cosas. En la PC, comprimir es más de la mitad del trabajo.
2. **La memoria del teléfono es unas tres veces más rápida.** Un cuadro vertical sin comprimir ocupa unos 8 MB y se copia varias veces. A 100 cuadros por segundo, la memoria importa mucho.
3. **Cuanto más hay que calcular por cuadro, más se acerca la PC.** Con escenas dibujadas y con plantillas, los dos quedan casi iguales.

### «Pero el 5700G también tiene chip de video»

Es verdad, y lo probamos. Con él, 2 minutos sencillos de «Solo cortado» salieron en 32 segundos, contra 42 con x264. El problema es el peso: **en relatos y noticias, a la misma calidad, el archivo pesa un 43 % más.** Por eso solo se usa cuando con esa grabación no pesa más ni se ve peor.

### Entonces, ¿cuál es mejor?

- **Para exportar rápido un video con persona, imágenes y efectos:** en nuestras pruebas, el teléfono.
- **Para la mejor imagen con el mismo peso:** la PC.
- **Para noticias con dibujos y plantillas:** cualquiera de los dos.
- **Para trabajar mucho rato:** la PC, casi seguro. Un video de 8:25 pasó en el teléfono de 1:30 a 1:52 solo por empezar a 43 °C en vez de 38. Una serie larga no está medida.

**La conclusión útil:** para exportar video, «qué procesador es más rápido» es la pregunta equivocada. Pregunta quién comprime, qué tan rápida es la memoria y cuánto calor aguanta.

*La potencia gráfica del 5700G es un cálculo (512 unidades × 2 × 2,0 GHz). Los datos del Snapdragon y de Geekbench 6 vienen de [NanoReview](https://nanoreview.net/en/soc/qualcomm-snapdragon-8-gen-3) y [CPU-Monkey](https://www.cpu-monkey.com/en/compare_cpu-qualcomm_snapdragon_8_gen_3-vs-amd_ryzen_7_5700g), tal como los muestra el buscador.*

## 6. De Chrome a Rust en el celular

![El mismo video de 8:25 en el celular](img/celular.svg)

El mismo video de 8:25 en el mismo teléfono:

| Versión | Tiempo |
|---|---|
| Dentro de Chrome, ya optimizado | 11:32 |
| Primera app instalada, en Rust | 2:49 |
| Avisando a Android de que es trabajo urgente, a 41 °C | 2:09 |
| Dos compresores a la vez, a 43 °C | 1:52 |
| **Lo mismo, empezando a 38 °C** | **1:30** |

![La noticia que reinició el teléfono](img/memoria_celular.svg)

Lo que aprendimos:

- **El calor manda.** Un tiempo sin temperatura no dice mucho.
- **Un error serio:** la primera versión que dibujaba noticias en el teléfono usó 4,5 GB de memoria y **lo reinició**. Con un tope de memoria y freno por calor, 1:24 de noticia salía en 1:01, y con la versión de hoy 1:21 sale en 0:39.
- **El sonido salía 43 milésimas tarde**, porque el compresor de Android añade silencio al principio y no avisa.

## 7. Comparación con otros editores

![Cuadros por segundo de cada editor](img/comparativa.svg)

**Qué hacemos bien nosotros:**

- **En el celular, de 135 a 254 cuadros por segundo** en relatos completos de 6 y 8 minutos. Nuestro mejor dato supera al de CapCut en un portátil (176).
- **En la PC, de 83 a 104 cuadros por segundo en videos de 6 a 12 minutos**, con la persona recortada, imágenes, efectos y subtítulos. La prueba de CapCut fue un video de 5 minutos con 3 capas, y la de Framewave, uno de 10 segundos con una tarjeta GTX 1060.
- **Mantenemos la velocidad en videos largos.** El de 12:21 sale en 3:34.

![Videos con dibujos animados, sin tarjeta dedicada](img/comparativa_animadas.svg)

**En videos animados sin tarjeta dedicada, el nuestro es, hasta hoy, el más rápido que encontramos con tiempos publicados.** Kario llega a más, de 223 a 267, pero con una RTX 5090, una de las tarjetas más potentes que existen.

### Tiempos publicados por otros

**Estos números no los medimos nosotros.** Cada uno usa otro equipo, otro video y otra calidad, así que **no forman una clasificación**. Los ponemos con su fuente para dar una idea de por dónde anda cada uno.

| Programa | Equipo | Prueba | Cuadros por segundo |
|---|---|---|---|
| [CapCut de escritorio](https://techsnopy.com/capcut-desktop-vs-davinci-resolve-on-a-mid-range-windows-11-laptop-real-export-speed-ram-usage-watermark-test/) | Portátil de 6 núcleos, gráficos integrados | 5:00 a 60 cuadros, 3 capas, color y subtítulos: 1:42 | 176 |
| [DaVinci Resolve gratis](https://techsnopy.com/capcut-desktop-vs-davinci-resolve-on-a-mid-range-windows-11-laptop-real-export-speed-ram-usage-watermark-test/) | El mismo portátil | La misma prueba: 2:38 | 114 |
| [Framewave](https://github.com/QDHShamiro/framewave) (Rust) | GTX 1060 | 10 s de 4K a 1080p con título: 4,3 s | 70 |
| [HyperFrames](https://staffos.xyz/blog/hyperframes-vs-remotion-render-benchmark) (navegador) | Servidor de 8 núcleos virtuales | Tarjetas animadas sobre video vertical | 9,7 a 23 |
| [Remotion](https://staffos.xyz/blog/hyperframes-vs-remotion-render-benchmark) (navegador) | El mismo servidor | La misma prueba | 6,6 a 13,5 |
| [Kario](https://www.karioai.com/blog/kario-vs-hyperframes-vs-remotion-render-benchmark) (prueba del fabricante) | Core Ultra 9 y RTX 5090 | Títulos y gráficos de 30 s | 223 a 267 |
| **Cortalisto, PC** | Ryzen 7 5700G, gráficos integrados | Relatos completos de 6 a 12 minutos | **83 a 104** |
| **Cortalisto, PC** | El mismo | «Solo cortado» con fondos, videos y animaciones | **61 a 84** |
| **Cortalisto, PC** | El mismo | Noticias dibujadas y de plantilla | **45 a 64** |
| **Cortalisto, celular** | Poco F7 Pro | Relatos completos de 6:04 y 8:25 | **135 a 254** |

**CapCut contra nosotros, sin trampas:** en su prueba publicada, CapCut saca más cuadros por segundo que nuestra PC (176 contra 83 a 104). Pero son trabajos distintos: el suyo es un video de 5 minutos con 3 capas; el nuestro, relatos de 6 a 12 minutos donde además una red neuronal recorta a la persona cuadro por cuadro. Ese artículo tampoco dice la calidad final. En el celular, nuestro motor llega a 254. Falta medir el mismo video en los dos.

### Editores abiertos que quitan silencios y muletillas

| Proyecto | Silencios | Repeticiones | Muletillas | Quién decide | Publica tiempos de exportar |
|---|---|---|---|---|---|
| [video-use](https://github.com/browser-use/video-use) | Sí | Sí, salidas en falso | Sí | Una IA; tú apruebas el plan | No |
| [Vedit](https://github.com/onetwothird/Vedit) | Sí | Sí | Sí | Reglas; luego tú o una IA | No |
| [MakeMyClip](https://github.com/MakeMyClip/editor) | Sí | Sí | No lo vimos | Una IA con sus herramientas | No |
| [Cutscript](https://github.com/astrospacelive-maker/cutscript) | Sí | No lo dice | Sí | Tú o una IA | No da cifras |
| [Orkas VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | Sí | Sí | Sí | Una IA | No |
| [Framewave](https://github.com/QDHShamiro/framewave) | Sí | No lo vimos | Sí | Tú o una IA | Sí |
| [CanCut](https://github.com/thumanggors/cancut) (Windows y Android) | No lo dice | No lo dice | No lo dice | Tú o una IA | No |
| **Cortalisto** | Sí | Sí, se queda la última toma | Sí | **Reglas y una IA proponen; una persona aprueba** | **Sí, aquí** |

*Según la página de cada proyecto, leída el 31/12/2026. Pueden haber cambiado.*

### Qué tiene de distinto

- **Que una IA maneje el editor tampoco es único.** Varios de esta lista lo hacen. Lo nuestro es que la IA lea muy poco y que todo lo pesado lo haga el programa.
- **Quitar muletillas ya no es una novedad.** Lo hacen muchos, y sería falso venderlo como algo único.
- **Lo que casi no encontramos en otros** es esto junto: el mismo motor medido en PC y en celular, videos completos de 6 a 12 minutos en vez de clips de 10 a 30 segundos, y **la lista de todo lo que salió mal**.

## 8. Cómo limpia la voz: muletillas, silencios y tomas repetidas

![Un minuto de audio real, antes y después](img/limpiar_onda.png)

Ese minuto quedó en 42 segundos. Así se ve en el editor, con lo dudoso en amarillo y lo seguro en rojo:

![El editor con las pausas y repeticiones marcadas](img/editor_limpiar.jpg)

**Un ejemplo real de esa grabación:**

| Lo que se dijo | Lo que queda |
|---|---|
| ~~Quédate al final,~~ quédate hasta el final porque vas a ver sus estrategias | Quédate hasta el final porque vas a ver sus estrategias |
| En Richford, ~~un pueblo pequeño de Estados,~~ un pueblo pequeño de Nueva York | En Richford, un pueblo pequeño de Nueva York |

**Lo que no encontró solo:** en la misma grabación se dice «1930» y enseguida se corrige, «1939». Las reglas no lo marcaron. Para eso están la persona y el modo manual con IA.

### Paso a paso

1. **Pasa la voz a texto**, con la hora de cada palabra.
2. **Marca lo que sobra**:
   - *Muletillas seguras*: «eh», «em», «mmm».
   - *Muletillas dudosas*: «este», «o sea», «bueno», solo si van sueltas entre pausas. En una frase normal son palabras de verdad.
   - *Muletillas disfrazadas*: cuando el programa de voz escribe un «eh» como si fuera «a», «y» o «la».
   - *Tomas repetidas*: se queda la última.
   - *Silencios*: no los borra todos. Deja una pausa distinta en la coma, en el punto y a media frase, para que no suene a robot.
3. **Modo manual con la IA que tú quieras.** El editor prepara un texto, tú lo pegas en tu IA y traes la respuesta. No hace falta pagar una conexión automática.
4. **La IA nunca decide segundos.** Solo dice qué palabras quedan. El programa las busca en el audio y corta en el borde exacto.
5. **Vuelve a escuchar el resultado** y, si hay dudas, repite hasta 3 vueltas.
6. **Nada se corta sin permiso.** La persona aprueba.

**Lo que medimos:**

| Prueba | Resultado |
|---|---|
| Encontrar 21 repeticiones puestas a propósito | 18 en la nube en 10 s; 19 en la PC en 73 a 89 s; ninguna falsa |
| Encontrar cortes que se escapaban, con 1 aviso falso por minuto (18 videos) | De 67 % a 76 % con 5 redes pequeñas propias |
| Buscar repeticiones por letras o por significado | Por letras 43 de 45; por significado, de 38 a 42 |
| Colocar cada palabra en su sitio, versión en Rust contra la anterior | 18.994 palabras: ninguna cambió |
| Muletillas: cuántas encuentra y cuántas se inventa | **Sin medir por separado** |

## 9. Qué hace el editor, con imágenes

### Cómo sale la persona

![Ocho formas de salir en el video](img/formas.jpg)

Se elige con un botón, para todo el video o solo para un trozo. Con cualquier imagen o video de fondo:

![Pestaña para elegir cómo sale la persona](img/editor_como_salgo.jpg)

### Imágenes, efectos y noticias

![Carrusel, foto polaroid, frase grande y noticia animada](img/efectos.jpg)

- **Imágenes**: se acomodan solas donde se habla de ellas; también hay carruseles y collages.
- **Noticias**: del audio al video, con escenas dibujadas.

### Animaciones

28 entradas y 22 movimientos, en cualquier pista. Se eligen las que gustan y el editor las mezcla:

![Ventana de animaciones](img/editor_animacion.jpg)

### Subtítulos y frases grandes

![Ventana para editar subtítulos](img/editor_subtitulos.jpg)

### Colores

Hay 3 ajustes automáticos (color, iluminación y nitidez) y 6 a mano. **Tú eliges la intensidad de cada uno**: los automáticos van de 0 a 100 %, y los manuales, de -100 a 100 %. Se puede cambiar todo el video o solo un trozo, y «Restablecer» lo deja como estaba.

![La misma toma al 0, al 40 y al 100 % de intensidad](img/colores.jpg)

Para la mayoría de las tomas basta con un toque suave. Subirlo todo al máximo suele quedar demasiado fuerte.

![El editor completo con la ventana de colores abierta](img/editor_completo_colores.jpg)

La ventana de cerca: cada barra sube o baja la intensidad de un ajuste, y la flecha del lado lo restablece.

<img src="img/editor_colores.jpg" width="380" alt="Ventana de colores, con una barra de intensidad para cada ajuste">

### Teleprompter que sigue la voz

![Teleprompter](img/editor_teleprompter.jpg)

### Y además

- **Línea de tiempo**: varias pistas de video y audio, dividir, copiar, imán, velocidad de 1 a 3 veces sin cambiar el tono, volumen de 0 a 1000 % y 100 pasos para deshacer.
- **Celular**: pasa el proyecto con un código QR y lo exporta el teléfono.
- **Control por IA**: 89 herramientas MCP; está explicado [arriba](#qué-nos-diferencia).
- **Salida**: MP4, MP3, WAV, M4A y subtítulos SRT.

*Los ejemplos salen de un video de prueba. Las escenas de época son imágenes hechas con IA.*

## 10. Lo que falta comprobar

- [x] El mismo video en la PC y en el Poco F7 Pro, con tiempo, peso y calidad.
- [x] Las plantillas animadas en el celular, con la última mejora.
- [ ] **El mismo video en CapCut, DaVinci Resolve y Premiere**, en esta misma PC.
- [ ] PC con **NVIDIA** y con **Intel**, y equipos más viejos.
- [ ] Otros teléfonos Android.
- [ ] Cuánta electricidad gasta cada equipo por video.
- [ ] Varios videos seguidos en el teléfono, hasta que se caliente del todo.
- [ ] Una segunda barra de memoria en la PC. Creemos que ayudaría, pero no está medido.
- [ ] Aciertos y errores solo con muletillas.
- [ ] Que otra persona repita las pruebas.

## 11. Próximos pasos

1. **Todo el motor en Rust.** Pasar lo último que queda en JavaScript: mover las escenas de las noticias animadas. Es lo que más frena en ese tipo de video.
2. **Después, el resto del editor.** Pasar a Rust, por partes, los programas de apoyo que hoy están en Python, empezando por lo que más tarda o más pesa.
3. **Menos memoria en el celular.** Las noticias de plantilla usan 1,9 GB. Bajarlo a 1,5 dejaría trabajar a más hilos a la vez.
4. **El mismo video contra CapCut, DaVinci Resolve y Premiere**, en esta PC.
5. **Más equipos**: NVIDIA, Intel desde la octava generación y otros teléfonos.

Cada paso se medirá igual que los anteriores, y aquí quedará el resultado, salga bien o mal.

### ¿Cuándo sale la aplicación?

Todavía no hay fecha. Primero queremos añadir más funciones y probarlas bien. Cuando esté lista, lo anunciaremos en [cortalisto.blogspot.com](https://cortalisto.blogspot.com/).

## 12. Cómo medimos

- **Videos completos**, no solo trozos cortos.
- **El mismo video antes y después**, con los mismos programas abiertos.
- **Los trozos de prueba, al menos dos veces.** La misma prueba puede variar hasta un 10 %. Varios videos completos se midieron una sola vez.
- **Calidad con números y con los ojos:** nos pusimos un límite de 0,3 dB de pérdida al ajustar, y además miramos las fotos.
- **Buscamos fallos:** cuadros negros, imagen congelada y voz separada de la boca.

**Límites:** lo medimos nosotros mismos, en nuestros equipos y con nuestros videos. Las grabaciones son personales y no se publican.

## Licencia

El texto, los gráficos y los datos son libres con [Creative Commons Atribución 4.0](https://creativecommons.org/licenses/by/4.0/deed.es): puedes copiarlos y usarlos si dices de dónde salieron: «Cortalisto, de Eister». El programa Cortalisto no está incluido.

CapCut, DaVinci Resolve, Premiere y los demás nombres son de sus dueños. No tenemos relación con ellos.
