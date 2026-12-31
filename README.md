# technicolor

[Español](README.es.md)

**Your photo or video, printed like a Technicolor film of the 1930s to 50s. In the browser, on your own graphics chip.**

### [Open the film lab](https://igorriti.github.io/technicolor/)

[![Before and after on real films](media/before-after.webp)](https://igorriti.github.io/technicolor/media/before-after.mp4)

[Watch it in full quality](https://igorriti.github.io/technicolor/media/before-after.mp4)

Drop a picture or a clip, compare it with the original, choose 1935, 1950 or 1955, and save it. Nothing is installed and nothing is uploaded. The whole program is one file, [`index.html`](index.html), and it also works offline.

## What Technicolor was

Technicolor did not record colour. From 1932 its camera split the light and exposed **three black-and-white negatives** at once: one for red, one for green and one for blue. The lab turned each negative into a relief of gelatin, soaked it in cyan, magenta or yellow **dye**, and pressed the three onto one blank film, one after the other, much like printing a poster.

That is why it looks the way it does. The dyes were chosen by the lab instead of being formed inside the film, so they could be deep and clean.

*Foxfire* (1954) was the last American film shot with those cameras. The dye printing went on for some twenty years more, with films shot on ordinary colour negative; the Hollywood lab closed that line in 1975 and the Italian one, the last, in 1980 ([George Eastman Museum](https://eastman.org/technicolor/technology/dye-transfer-printing)).

## What this does

It repeats the process, step by step, for every pixel:

1. **Light.** The RGB of the picture is turned into a plausible spectrum.
2. **Three negatives.** That spectrum exposes three black-and-white films through the filters of the camera.
3. **Grain.** Each spot of each negative gets a random number of silver grains. The grain *is* the picture; no noise is laid on top.
4. **Dyes.** The negatives become cyan, magenta and yellow dye, with the absorption measured on real prints. The dyes spread a little, and the three layers are a few microns out of line, as measured on original film.
5. **Projection.** Arc light goes through the dyes, wavelength by wavelength, onto the screen.

Technicolor also depended on people, so two of their jobs are here too:

- **The timer.** The lab chose the printing light shot by shot. A small neural network finds the faces, and the light is chosen so that skin looks right.
- **The make-up.** Actors wore make-up that [kept colours from going to extremes](https://www.eastman.org/sites/default/files/technicolor/pdfs/CameraDept_TechnicolorCinematography.pdf) (Winton Hoch of Technicolor, 1942). People in your photos do not, so the excess of red in skin is taken out.

## How close it is

It is near, and you can still tell it from the real thing.

- **Against real prints.** On 27 measures of tone and colour, the distance to photographs of prints from 25 films is 2.2. For untouched pictures it is 2.8. One real film is typically 2.1 from the others.
- **Grain and sharpness** were measured on scans of original film. The amount of grain misses by about 22% on average; real prints differ among themselves by much more.
- **No people have judged it yet.** The blind comparisons so far were voted by two AI models.

**Known faults**

- Pale dusk skies lean towards violet. Lowering *Warmth* helps.
- A picture that already leans to yellow or violet gets more of it.
- Blacks next to a backlit face can look slightly gray.
- Colours that no real object has, such as neon and LED light, are a guess.
- Some choices, such as contrast and warmth, were tuned until pictures came near to the prints. They are not documented lab practice.
- For colour alone, a good LUT could do nearly the same. The grain, the softness of each layer and the light chosen for each picture are what a LUT cannot do.
- Tried in Chrome on a Mac. Not yet in Safari, Firefox, Windows or a phone. If it fails for you, [open an issue](https://github.com/igorriti/technicolor/issues).

## Sources

- Dyes of real prints: [Timeline of Historical Film Colors](https://filmcolors.org/timeline-entry/1301/), measurements by the ERC FilmColors project
- Camera films: Ashton & Jenkins, *The Cine-Technician*, January–February 1953
- Original negatives and prints under the scanner: [Film Atlas](https://www.filmatlas.com/)
- Matrix masks: US patent 2,413,468 (G. F. Rackett for Technicolor)
- Face detection: [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) by Shiqi Yu, MIT ([licence](licenses/YuNet.txt))

Others have been here before: T. Edwards' *A Spectrally Based Method for the Emulation of the Technicolor Process on Digital Images*, [spektrafilm](https://github.com/andreavolpato/spektrafilm) by A. Volpato, and the commercial Nx 3-Strip.

## Films in the video

| Film | Licence |
|---|---|
| [*Tears of Steel*](https://mango.blender.org/) (2012), Ian Hubert | (CC) Blender Foundation, mango.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); colours changed |
| [*The Terror*](https://commons.wikimedia.org/wiki/File:The_Terror_%281963%29.webm) (1963), Roger Corman | public domain in the United States, according to Wikimedia Commons |
| [*Charade*](https://commons.wikimedia.org/wiki/File:Charade_%28Stanley_Donen,_1963%29.webm) (1963), Stanley Donen | public domain in the United States, according to Wikimedia Commons |
| [*Santa Claus Conquers the Martians*](https://commons.wikimedia.org/wiki/File:Santa_Claus_Conquers_the_Martians_%281964%29_by_Nicholas_Webster.webm) (1964), Nicholas Webster | public domain in the United States, according to Wikimedia Commons |

The "before" is each film as it circulates today. None of them was shot with the three-strip camera; the "after" shows how they might have looked. The 1963 and 1964 films may still be protected in other countries.

The sample picture on the page is from the Kodak Lossless True Color Image Suite.

---

A fan's study of a historical process. Not related to, or endorsed by, the Technicolor company; the name is its trademark and is used here only to say which process this is about.
