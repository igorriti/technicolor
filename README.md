# technicolor

[Español](README.es.md)

**Your photo or video, printed like a Technicolor film of the 1930s to 50s. In the browser, on your own graphics chip.**

### [Open the film lab](https://igorriti.github.io/technicolor/)

[![Before and after on real films](media/before-after.webp)](https://igorriti.github.io/technicolor/media/before-after.mp4)

[Watch it in full quality](https://igorriti.github.io/technicolor/media/before-after.mp4)

Drop a picture or a clip and watch it being made: three black-and-white negatives, then dye on dye. Tap any step to see it large, compare the result with the original, choose 1935, 1950 or 1955, turn the grain off if you prefer it clean, and save it. Nothing is installed and nothing is uploaded. The whole program is one file, [`index.html`](index.html), and it also works offline.

## What Technicolor was

Technicolor did not record colour. From 1932 its camera split the light and exposed **three black-and-white negatives** at once: one for red, one for green and one for blue. The lab turned each negative into a relief of gelatin, soaked it in cyan, magenta or yellow **dye**, and pressed the three onto one blank film, one after the other, much like printing a poster.

That is why it looks the way it does. The dyes were chosen by the lab instead of being formed inside the film, so they could be deep and clean.

*Foxfire* (1954) was the last American film shot with those cameras. The dye printing went on for some twenty years more, with films shot on ordinary colour negative; the Hollywood lab closed that line in 1975 and the Italian one, the last, in 1980 ([George Eastman Museum](https://eastman.org/technicolor/technology/dye-transfer-printing)).

## What this does

[See it drawn, with the curves and the measurements](https://igorriti.github.io/technicolor/#made): the camera, the three negatives, the dyes, the misplaced layers and what had to be searched for.

It repeats the process, step by step, for every pixel:

1. **Light.** The RGB of the picture is turned into a plausible spectrum.
2. **Three negatives.** That spectrum exposes three black-and-white films through the filters of the camera.
3. **Grain.** Each spot of each negative gets a random number of silver grains. The grain *is* the picture; no noise is laid on top.
4. **Dyes.** The negatives become cyan, magenta and yellow dye, with the absorption measured on real prints. The dyes spread a little, and the three layers are a few microns out of line, as measured on original film.
5. **Projection.** Arc light goes through the dyes, wavelength by wavelength, onto the screen.

Technicolor also depended on people, so two of their jobs are here too:

- **The timer.** The lab chose the printing light shot by shot. A small neural network finds the faces, and the light is chosen so that skin looks right. If the light of the picture is tinted (a yellow bulb, a faded slide), most of the tint is taken out before printing. If there is a face, its skin says how much is left to take out.
- **The make-up.** Actors wore make-up that [kept colours from going to extremes](https://www.eastman.org/sites/default/files/technicolor/pdfs/CameraDept_TechnicolorCinematography.pdf) (Winton Hoch of Technicolor, 1942). People in your photos do not, so the excess of red in skin is taken out.

## How close it is

It is near, and you can still tell it from the real thing.

### The benchmark

150 ordinary photos went through each method. The results were compared with photographs of real Technicolor prints from **14 films that had never been used in this project** (80 frames). The rules were written before opening those pages, nobody looked at the frames, and nothing was adjusted afterwards. Less is closer.

| | Colour distance | Margin (90%) | Nearly black |
|---|---:|---:|---:|
| *Real prints of 13 other films, for scale* | *0.09* | | |
| **This film lab** | **0.12** | 0.12–0.20 | 1.7% |
| The untouched photo | 0.24 | 0.21–0.35 | 0.1% |
| [Channel mix](https://github.com/mitkunz/resolve_DCTLs) | 0.24 | 0.22–0.35 | 0.1% |
| [SweetFX Technicolor 2](https://github.com/CeeJayDK/SweetFX) | 0.29 | 0.26–0.40 | 0.0% |
| [SweetFX Technicolor](https://github.com/CeeJayDK/SweetFX) | 0.29 | 0.25–0.41 | 0.0% |

- It is the closest of the methods tried, and the margins do not touch. There may be better ones that I did not try.
- Small samples add an error of their own. Without it, real prints are at 0.05 and this film lab at 0.09: there is still a way to go.
- The plan had 16 films. *Gone with the Wind* and *The Great Mr. Handel* were taken out because other material of theirs had been used here before. With all 16 it is 0.11, and real prints are at 0.08.
- Those two were the only ones shot with the three-strip camera. The other 14 were printed with Technicolor's dyes from ordinary colour negative.
- One of the films planned for the test, *Rogues of Sherwood Forest*, was left out: its page has only two sample frames.
- Its weak spot is the last column: it closes the shadows more than the others.
- The scenes are not the same, and the prints are old and were photographed by archives.

**The earlier, smaller test**, with 50 of those photos and one frame from each of 8 other films:

| | Colour distance | Distance in 25 measures | A program picks the real one |
|---|---:|---:|---:|
| **This film lab** | **0.30** | **2.05** | **82%** |
| SweetFX Technicolor 2 | 0.37 | 2.77 | 87% |
| The untouched photo | 0.38 | 2.27 | 91% |
| Channel mix | 0.38 | 2.37 | 92% |
| SweetFX Technicolor | 0.45 | 2.57 | 96% |

These numbers are larger because 8 frames are very few: real prints of other films get 0.26 there. "25 measures" is what the lab was tuned on, and some of these photos were looked at while the correction for tinted light was made.

On the 21 examples that the paid product Nx 3-Strip publishes, the colour distance is 0.25 here and 0.32 there; their pictures may include other grading.

### Other measurements

- **Against real prints.** On 27 measures of tone and colour, the distance to photographs of prints from 25 films is 1.9. For untouched pictures it is 2.8. One real film is typically 2.1 from the others. These films were used for tuning.
- **Grain and sharpness** were measured on scans of original film. The amount of grain misses by about 22% on average; real prints differ among themselves by much more.
- **Tinted light.** On 14 photos given a yellow light, the print used to show 1.2 times the tint of the source; now it shows 0.5. Old film that turned pink is corrected less: from 1.1 to 0.9. Blue light is not corrected, because it cannot be told from a blue sky.
- **No people have judged it yet.** The blind comparisons so far were voted by two AI models.

**Known faults**

- Sky blues lean towards violet. Real prints do too, and more: the typical blue has a hue of 257° in ordinary photos, 280° here and 301° in real prints.
- A picture taken under blue light gets bluer.
- Blacks next to a backlit face can look slightly gray.
- Colours that no real object has, such as neon and LED light, are a guess.
- Some choices, such as contrast and warmth, were tuned until pictures came near to the prints. They are not documented lab practice.
- For colour alone, a good LUT could do nearly the same. The grain, the softness of each layer and the light chosen for each picture are what a LUT cannot do.
- HEIC photos from an iPhone do not open in Firefox. The page says so.
- Tested on a Mac in Chrome, Firefox and Safari's engine, also at phone size. Not yet on a real phone, Windows or Edge. If it fails for you, [open an issue](https://github.com/igorriti/technicolor/issues).

## Sources

- Dyes of real prints: [Timeline of Historical Film Colors](https://filmcolors.org/timeline-entry/1301/), measurements by the ERC FilmColors project
- Camera films: Ashton & Jenkins, *The Cine-Technician*, January–February 1953
- Original negatives and prints under the scanner: [Film Atlas](https://www.filmatlas.com/)
- Matrix masks: US patent 2,413,468 (G. F. Rackett for Technicolor)
- Face detection: [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) by Shiqi Yu, MIT ([licence](licenses/YuNet.txt))

Others have been here before: T. Edwards' *A Spectrally Based Method for the Emulation of the Technicolor Process on Digital Images*, [spektrafilm](https://github.com/andreavolpato/spektrafilm) by A. Volpato, and the commercial Nx 3-Strip.

## Films in the video

| Film | Rights |
|---|---|
| [*Royal Wedding*](https://archive.org/details/royal-wedding-1951-by-stanley-donen) (1951), Stanley Donen | Public domain in the United States: the copyright was not renewed ([Wikipedia](https://en.wikipedia.org/wiki/Royal_Wedding)) |
| [*Charade*](https://archive.org/details/charade-1963-cary-grant-audrey-hepburn-walter-matthau-1080p-reup) (1963), Stanley Donen | Public domain in the United States: released without a valid copyright notice ([Wikipedia](https://en.wikipedia.org/wiki/Charade_(1963_film))) |
| [*The Little Princess*](https://archive.org/details/the-little-princess-1939-by-walter-lang) (1939), Walter Lang | Public domain in the United States: the copyright was not renewed ([Wikipedia](https://en.wikipedia.org/wiki/The_Little_Princess_(1939_film))) |
| [*McLintock!*](https://archive.org/details/mclintock-1963-by-andrew-v.-mclaglen) (1963), Andrew V. McLaglen | Public domain in the United States: the copyright was not renewed ([US government brief, 1999](https://www.justice.gov/sites/default/files/osg/briefs/1998/01/01/98-1426.resp.pdf)) |
| [*Tears of Steel*](https://mango.blender.org/) (2012), Ian Hubert | (CC) Blender Foundation, mango.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); colours changed |

The first four may still be protected in other countries. The video has no sound, because the music of some of them is protected.

The "before" is each film as it circulates today, not an original print, and the "after" is not an official restoration. *Royal Wedding* and *The Little Princess* come from the years of the three-strip camera; the copy of *The Little Princess* had turned pink. *Charade* and *McLintock!* are later, and *Tears of Steel* was shot on a digital camera: there the "after" shows how they might have looked.

The sample picture and the portrait on the page are from the Kodak Lossless True Color Image Suite.

---

A fan's study of a historical process. Not related to, or endorsed by, the Technicolor company; the name is its trademark and is used here only to say which process this is about.
