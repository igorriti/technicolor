# technicolor

[English](README.md)

**Tu foto o tu video, copiado como una película Technicolor de los años 30 a 50. En el navegador, con tu propia placa de video.**

### [Abrir el revelador](https://igorriti.github.io/technicolor/)

[![Antes y después en películas reales](media/before-after.webp)](https://igorriti.github.io/technicolor/media/before-after.mp4)

[Verlo en calidad completa](https://igorriti.github.io/technicolor/media/before-after.mp4)

Arrastrá una foto o un video, comparalo con el original, elegí 1935, 1950 o 1955 y guardalo. No se instala nada y no se sube nada. Todo el programa es un solo archivo, [`index.html`](index.html), y también anda sin internet.

## Qué era Technicolor

Technicolor no grababa el color. Desde 1932, su cámara dividía la luz y exponía **tres negativos en blanco y negro** a la vez: uno para el rojo, uno para el verde y uno para el azul. El laboratorio convertía cada negativo en un relieve de gelatina, lo cargaba con **tinta** cian, magenta o amarilla, y apretaba los tres sobre una misma película en blanco, uno después del otro, parecido a imprimir un afiche.

Por eso se ve así. Las tintas las elegía el laboratorio, no se formaban dentro de la película, y podían ser profundas y limpias.

*Foxfire* (1954) fue la última película estadounidense filmada con esas cámaras. La copia con tintas siguió unos veinte años más, con películas filmadas en negativo color común; el laboratorio de Hollywood la cerró en 1975 y el italiano, el último, en 1980 ([George Eastman Museum](https://eastman.org/technicolor/technology/dye-transfer-printing)).

## Qué hace esto

Repite el proceso, paso por paso, en cada píxel:

1. **Luz.** El RGB de la imagen se convierte en un espectro posible.
2. **Tres negativos.** Ese espectro expone tres películas en blanco y negro a través de los filtros de la cámara.
3. **Grano.** Cada punto de cada negativo recibe una cantidad al azar de granos de plata. El grano *es* la imagen; no se le pone ruido encima.
4. **Tintas.** Los negativos pasan a ser tinta cian, magenta y amarilla, con la absorción medida en copias reales. Las tintas se corren un poco y las tres capas quedan desalineadas unas micras, como se midió en película original.
5. **Proyección.** La luz de arco atraviesa las tintas, longitud de onda por longitud de onda, hasta la pantalla.

Technicolor también dependía de personas, así que dos de sus trabajos están acá:

- **El que elegía la luz.** El laboratorio decidía la luz de copiado toma por toma. Una red neuronal chica encuentra las caras y la luz se elige para que la piel se vea bien.
- **El maquillaje.** Los actores usaban un maquillaje que [evitaba los colores extremos](https://www.eastman.org/sites/default/files/technicolor/pdfs/CameraDept_TechnicolorCinematography.pdf) (Winton Hoch, de Technicolor, 1942). La gente de tus fotos no lo usa, así que se saca el exceso de rojo de la piel.

## Qué tan cerca está

Está cerca, y todavía se distingue de lo real.

- **Contra copias reales.** En 27 medidas de tono y color, la distancia a fotografías de copias de 25 películas es 2,2. La de las fotos sin tocar es 2,8. Una película real suele estar a 2,1 de las demás.
- **El grano y la nitidez** se midieron en escaneos de película original. La cantidad de grano erra un 22 % en promedio; las copias reales difieren entre sí mucho más.
- **Todavía no lo juzgó ninguna persona.** Las comparaciones a ciegas hasta ahora las votaron dos modelos de IA.

**Fallas conocidas**

- Los cielos pálidos del atardecer se van al violeta. Bajar *Calidez* ayuda.
- Una imagen que ya viene amarillenta o violeta queda más amarilla o más violeta.
- Los negros al lado de una cara a contraluz pueden quedar algo grises.
- Los colores que ningún objeto real tiene, como el neón y las luces LED, son una estimación.
- Algunas decisiones, como el contraste y la calidez, se ajustaron hasta acercarse a las copias. No son una práctica documentada del laboratorio.
- Solo en color, un buen LUT podría hacer casi lo mismo. El grano, la suavidad de cada capa y la luz elegida para cada imagen son lo que un LUT no puede hacer.
- Se probó en Chrome en una Mac. Falta Safari, Firefox, Windows y teléfonos. Si te falla, [avisá acá](https://github.com/igorriti/technicolor/issues).

## Fuentes

- Tintas de copias reales: [Timeline of Historical Film Colors](https://filmcolors.org/timeline-entry/1301/), mediciones del proyecto ERC FilmColors
- Películas de la cámara: Ashton y Jenkins, *The Cine-Technician*, enero-febrero de 1953
- Negativos y copias originales escaneados: [Film Atlas](https://www.filmatlas.com/)
- Máscaras de las matrices: patente de EE. UU. 2.413.468 (G. F. Rackett para Technicolor)
- Detección de caras: [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet), de Shiqi Yu, MIT ([licencia](licenses/YuNet.txt))

Otros ya pasaron por acá: *A Spectrally Based Method for the Emulation of the Technicolor Process on Digital Images*, de T. Edwards; [spektrafilm](https://github.com/andreavolpato/spektrafilm), de A. Volpato; y el programa comercial Nx 3-Strip.

## Películas del video

| Película | Licencia |
|---|---|
| [*Tears of Steel*](https://mango.blender.org/) (2012), Ian Hubert | (CC) Blender Foundation, mango.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); con los colores cambiados |
| [*The Terror*](https://commons.wikimedia.org/wiki/File:The_Terror_%281963%29.webm) (1963), Roger Corman | dominio público en Estados Unidos, según Wikimedia Commons |
| [*Charade*](https://commons.wikimedia.org/wiki/File:Charade_%28Stanley_Donen,_1963%29.webm) (1963), Stanley Donen | dominio público en Estados Unidos, según Wikimedia Commons |
| [*Santa Claus Conquers the Martians*](https://commons.wikimedia.org/wiki/File:Santa_Claus_Conquers_the_Martians_%281964%29_by_Nicholas_Webster.webm) (1964), Nicholas Webster | dominio público en Estados Unidos, según Wikimedia Commons |

El "antes" es cada película como circula hoy. Ninguna se filmó con la cámara de tres tiras; el "después" muestra cómo se podrían haber visto. Las de 1963 y 1964 pueden seguir protegidas en otros países.

La foto de ejemplo de la página es de la Kodak Lossless True Color Image Suite.

---

Es el estudio de un aficionado sobre un proceso histórico. No tiene relación con la empresa Technicolor ni su aval; el nombre es su marca y acá solo se usa para decir de qué proceso se trata.
