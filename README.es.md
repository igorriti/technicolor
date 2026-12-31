# technicolor

[English](README.md)

**Tu foto o tu video, copiado como una película Technicolor de los años 30 a 50. En el navegador, con tu propia placa de video.**

### [Abrir el revelador](https://igorriti.github.io/technicolor/)

[![Antes y después en películas reales](media/before-after.webp)](https://igorriti.github.io/technicolor/media/before-after.mp4)

[Verlo en calidad completa](https://igorriti.github.io/technicolor/media/before-after.mp4)

Arrastrá una foto o un video y mirá cómo se arma: tres negativos en blanco y negro y después una tinta sobre otra. Tocá cualquier paso para verlo en grande, compará el resultado con el original, elegí 1935, 1950 o 1955, sacale el grano si la preferís limpia, y guardalo. No se instala nada y no se sube nada. Todo el programa es un solo archivo, [`index.html`](index.html), y también anda sin internet.

## Qué era Technicolor

Technicolor no grababa el color. Desde 1932, su cámara dividía la luz y exponía **tres negativos en blanco y negro** a la vez: uno para el rojo, uno para el verde y uno para el azul. El laboratorio convertía cada negativo en un relieve de gelatina, lo cargaba con **tinta** cian, magenta o amarilla, y apretaba los tres sobre una misma película en blanco, uno después del otro, parecido a imprimir un afiche.

Por eso se ve así. Las tintas las elegía el laboratorio, no se formaban dentro de la película, y podían ser profundas y limpias.

*Foxfire* (1954) fue la última película estadounidense filmada con esas cámaras. La copia con tintas siguió unos veinte años más, con películas filmadas en negativo color común; el laboratorio de Hollywood la cerró en 1975 y el italiano, el último, en 1980 ([George Eastman Museum](https://eastman.org/technicolor/technology/dye-transfer-printing)).

## Qué hace esto

[Mirarlo dibujado, con las curvas y las medidas](https://igorriti.github.io/technicolor/#made): la cámara, los tres negativos, las tintas, las capas corridas y lo que hubo que buscar.

Repite el proceso, paso por paso, en cada píxel:

1. **Luz.** El RGB de la imagen se convierte en un espectro posible.
2. **Tres negativos.** Ese espectro expone tres películas en blanco y negro a través de los filtros de la cámara.
3. **Grano.** Cada punto de cada negativo recibe una cantidad al azar de granos de plata. El grano *es* la imagen; no se le pone ruido encima.
4. **Tintas.** Los negativos pasan a ser tinta cian, magenta y amarilla, con la absorción medida en copias reales. Las tintas se corren un poco y las tres capas quedan desalineadas unas micras, como se midió en película original.
5. **Proyección.** La luz de arco atraviesa las tintas, longitud de onda por longitud de onda, hasta la pantalla.

Technicolor también dependía de personas, así que dos de sus trabajos están acá:

- **El que elegía la luz.** El laboratorio decidía la luz de copiado toma por toma. Una red neuronal chica encuentra las caras y la luz se elige para que la piel se vea bien. Si la luz de la foto está teñida (una lámpara amarilla, una diapositiva desteñida), se saca casi todo el tinte antes de copiar. Si hay una cara, la piel dice cuánto falta sacar.
- **El maquillaje.** Los actores usaban un maquillaje que [evitaba los colores extremos](https://www.eastman.org/sites/default/files/technicolor/pdfs/CameraDept_TechnicolorCinematography.pdf) (Winton Hoch, de Technicolor, 1942). La gente de tus fotos no lo usa, así que se saca el exceso de rojo de la piel.

## Qué tan cerca está

Está cerca, y todavía se distingue de lo real.

### El benchmark

Pasé 150 fotos comunes por cada método y comparé los resultados con fotografías de copias Technicolor reales de **14 películas que nunca se habían usado en este proyecto** (80 fotogramas). Las reglas se escribieron antes de abrir esas páginas, nadie miró los fotogramas y después no se ajustó nada. Menos es más parecido.

| | Distancia de color | Margen (90 %) | Casi negro |
|---|---:|---:|---:|
| *Copias reales de otras 13 películas, como referencia* | *0,09* | | |
| **Este revelador** | **0,12** | 0,12–0,20 | 1,7 % |
| La foto sin tocar | 0,24 | 0,21–0,35 | 0,1 % |
| [Mezcla de canales](https://github.com/mitkunz/resolve_DCTLs) | 0,24 | 0,22–0,35 | 0,1 % |
| [SweetFX Technicolor 2](https://github.com/CeeJayDK/SweetFX) | 0,29 | 0,26–0,40 | 0,0 % |
| [SweetFX Technicolor](https://github.com/CeeJayDK/SweetFX) | 0,29 | 0,25–0,41 | 0,0 % |

- Es el más cercano de los métodos que probé, y los márgenes no se tocan. Puede haber mejores que no probé.
- Las muestras chicas agregan un error propio. Sin ese error, las copias reales quedan a 0,05 y este revelador a 0,09: todavía falta.
- El plan tenía 16 películas. Saqué *Gone with the Wind* y *The Great Mr. Handel* porque ya se había usado acá otro material de ellas. Con las 16 da 0,11, y las copias reales, 0,08.
- Esas dos eran las únicas filmadas con la cámara de tres tiras. Las otras 14 se imprimieron con las tintas de Technicolor a partir de negativo color común.
- Una de las películas previstas, *Rogues of Sherwood Forest*, quedó afuera: su página tiene solo dos fotogramas de muestra.
- Su punto flojo es la última columna: cierra las sombras más que los demás.
- Las escenas no son las mismas, y las copias son viejas y las fotografiaron archivos.

**La prueba anterior, más chica**, con 50 de esas fotos y un fotograma de cada una de otras 8 películas:

| | Distancia de color | Distancia en 25 medidas | Un programa acierta cuál es la real |
|---|---:|---:|---:|
| **Este revelador** | **0,30** | **2,05** | **82 %** |
| SweetFX Technicolor 2 | 0,37 | 2,77 | 87 % |
| La foto sin tocar | 0,38 | 2,27 | 91 % |
| Mezcla de canales | 0,38 | 2,37 | 92 % |
| SweetFX Technicolor | 0,45 | 2,57 | 96 % |

Los números son más grandes porque 8 fotogramas son muy pocos: ahí las copias reales de otras películas dan 0,26. "25 medidas" es lo que se usó para ajustar el revelador, y algunas de estas fotos se miraron al hacer la corrección de la luz teñida.

En los 21 ejemplos que publica Nx 3-Strip, un producto pago, la distancia de color es 0,25 acá y 0,32 allá; sus imágenes pueden tener otros retoques.

### Otras mediciones

- **Contra copias reales.** En 27 medidas de tono y color, la distancia a fotografías de copias de 25 películas es 1,9. La de las fotos sin tocar es 2,8. Una película real suele estar a 2,1 de las demás. Estas películas se usaron para ajustar.
- **El grano y la nitidez** se midieron en escaneos de película original. La cantidad de grano erra un 22 % en promedio; las copias reales difieren entre sí mucho más.
- **Luz teñida.** En 14 fotos a las que les puse luz amarilla, la copia mostraba 1,2 veces el tinte del original; ahora muestra 0,5. La película vieja que se puso rosa se corrige menos: de 1,1 a 0,9. La luz azul no se corrige, porque no se puede distinguir de un cielo azul.
- **Todavía no lo juzgó ninguna persona.** Las comparaciones a ciegas hasta ahora las votaron dos modelos de IA.

**Fallas conocidas**

- Los azules del cielo tiran al violeta. En las copias reales también, y más: el azul típico tiene un tono de 257° en las fotos comunes, 280° acá y 301° en las copias reales.
- Una foto tomada con luz azul queda más azul.
- Los negros al lado de una cara a contraluz pueden quedar algo grises.
- Los colores que ningún objeto real tiene, como el neón y las luces LED, son una estimación.
- Algunas decisiones, como el contraste y la calidez, se ajustaron hasta acercarse a las copias. No son una práctica documentada del laboratorio.
- Solo en color, un buen LUT podría hacer casi lo mismo. El grano, la suavidad de cada capa y la luz elegida para cada imagen son lo que un LUT no puede hacer.
- Las fotos HEIC del iPhone no abren en Firefox. La página lo avisa.
- Se probó en una Mac con Chrome, Firefox y el motor de Safari, también en tamaño de celular. Falta probarlo en un teléfono real, en Windows y en Edge. Si te falla, [avisá acá](https://github.com/igorriti/technicolor/issues).

## Fuentes

- Tintas de copias reales: [Timeline of Historical Film Colors](https://filmcolors.org/timeline-entry/1301/), mediciones del proyecto ERC FilmColors
- Películas de la cámara: Ashton y Jenkins, *The Cine-Technician*, enero-febrero de 1953
- Negativos y copias originales escaneados: [Film Atlas](https://www.filmatlas.com/)
- Máscaras de las matrices: patente de EE. UU. 2.413.468 (G. F. Rackett para Technicolor)
- Detección de caras: [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet), de Shiqi Yu, MIT ([licencia](licenses/YuNet.txt))

Otros ya pasaron por acá: *A Spectrally Based Method for the Emulation of the Technicolor Process on Digital Images*, de T. Edwards; [spektrafilm](https://github.com/andreavolpato/spektrafilm), de A. Volpato; y el programa comercial Nx 3-Strip.

## Películas del video

| Película | Derechos |
|---|---|
| [*Royal Wedding*](https://archive.org/details/royal-wedding-1951-by-stanley-donen) (*Bodas reales*, 1951), Stanley Donen | Dominio público en Estados Unidos: no se renovaron los derechos ([Wikipedia](https://en.wikipedia.org/wiki/Royal_Wedding)) |
| [*Charade*](https://archive.org/details/charade-1963-cary-grant-audrey-hepburn-walter-matthau-1080p-reup) (*Charada*, 1963), Stanley Donen | Dominio público en Estados Unidos: salió sin un aviso de derechos válido ([Wikipedia](https://en.wikipedia.org/wiki/Charade_(1963_film))) |
| [*The Little Princess*](https://archive.org/details/the-little-princess-1939-by-walter-lang) (*La pequeña princesa*, 1939), Walter Lang | Dominio público en Estados Unidos: no se renovaron los derechos ([Wikipedia](https://en.wikipedia.org/wiki/The_Little_Princess_(1939_film))) |
| [*McLintock!*](https://archive.org/details/mclintock-1963-by-andrew-v.-mclaglen) (1963), Andrew V. McLaglen | Dominio público en Estados Unidos: no se renovaron los derechos ([escrito del gobierno de EE. UU., 1999](https://www.justice.gov/sites/default/files/osg/briefs/1998/01/01/98-1426.resp.pdf)) |
| [*Tears of Steel*](https://mango.blender.org/) (2012), Ian Hubert | (CC) Blender Foundation, mango.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); con los colores cambiados |

Las cuatro primeras pueden seguir protegidas en otros países. El video no tiene sonido, porque la música de algunas está protegida.

El "antes" es cada película como circula hoy, no una copia original, y el "después" no es una restauración oficial. *Royal Wedding* y *The Little Princess* son de los años de la cámara de tres tiras; la copia de *The Little Princess* se había puesto rosa. *Charade* y *McLintock!* son posteriores, y *Tears of Steel* se filmó con una cámara digital: ahí el "después" muestra cómo se podrían haber visto.

La foto de ejemplo y el retrato de la página son de la Kodak Lossless True Color Image Suite.

---

Es el estudio de un aficionado sobre un proceso histórico. No tiene relación con la empresa Technicolor ni su aval; el nombre es su marca y acá solo se usa para decir de qué proceso se trata.
