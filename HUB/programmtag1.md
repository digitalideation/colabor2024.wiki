# Löchrige Bilder 
<a href="2010_Original_Rosa-Menkman-Glitch-Studies-Manifesto.pdf" target="_blank">
Glitch Manifesto, Rosa Menkman</a><br/><br/>


## Miro Boards 
* https://miro.com/app/board/uXjVKJ01e6k=/ (Gruppe 1)
* https://miro.com/app/board/uXjVKJ0_PZE=/ (Gruppe 2)
* https://miro.com/app/board/uXjVKJ068K4=/ (Gruppe 3)
* https://miro.com/app/board/uXjVKJ0j4BE=/ (Gruppe 4)


## Software
* Gimp: https://www.gimp.org/downloads/
* Audacity: https://www.audacityteam.org/download/


## Sonification, Databending 
Arbeite durch <a href="Sonification_databending_RAW_files.pdf" target="_blank">das Tutorial von Rosa Menkman</a>. Darin zeigt sie, wie man Bilder als Raw Data speichert, mit einem Sound Algorithmus komprimiert und wieder als Bild öffnet. 

### Tools Glitching
* https://snorpey.github.io/jpg-glitch/ Quellcode: https://github.com/snorpey/jpg-glitch
* P5 Glichting Library https://github.com/ffd8/p5.glitch 
* Text Editor für Bilder https://download.cnet.com/0xED/3000-2247_4-92701.html

*** 

## Copy!

(Basis Kenntnisse in p5.js von Vorteil)<br/>
* <a href="https://p5js.org/reference/#/p5.Image/copy" target="_blank">copy auf der p5 Referenz</a>

* Ein einfaches p5.js Beispiel zu copy findest du <a href="https://editor.p5js.org/hzuellig/sketches/58wu8M8pt" target="_blank">hier </a> 
* Mehr Beispiele <a href="http://www.generative-gestaltung.de/2/" target="_blank">Generative Gestaltung, Sektion Bild (Anfang)</a> 
* Arbeite dich durch das Tutorial zu der <a href="https://timrodenbroeker.de/shiffman-copy/" target="_blank">Copy Function von Daniel Shiffman </a>
<br/>

*** 

## Pixel, Pixel

(Basis Kenntnisse in p5.js von Vorteil)<br/>
* Ein einfaches p5.js Beispiel https://editor.p5js.org/hzuellig/sketches/dCWv-IqKI
* <a href="https://www.youtube.com/watch?v=nMUMZ5YRxHI&list=RDCMUCvjgXvBlbQiydffZU7m1_aw" target="_blank">Tutorial</a>
* Mehr Beispiele <a href="http://www.generative-gestaltung.de/2/" target="_blank">Generative Gestaltung, Sektion Bild (ab P_4_3_1_01)</a> 

*** 

## Dithering (Floyd-Steinberg)
(Gute Kenntnisse in p5.js/javascript von Vorteil)<br/>
Der Floyd-Steinberg-Dithering-Algorithmus basiert auf der Fehlerdispersion. Die Technik der Fehlerdispersion ist sehr einfach zu beschreiben: Suchen Sie für jeden Punkt im Bild zunächst die nächstgelegene verfügbare Farbe.  Berechnen Sie die Differenz zwischen dem Wert im Bild und der Farbe, die Sie haben.  Teilen Sie nun diese Fehlerwerte auf und verteilen Sie sie auf die benachbarten Pixel, die Sie noch nicht besucht haben.  Wenn Sie zu diesen späteren Pixeln gelangen, addieren Sie einfach die verteilten Fehler aus den früheren Pixeln, beschneiden die Werte bei Bedarf auf den zulässigen Bereich und fahren dann wie oben fort.

* https://de.wikipedia.org/wiki/Floyd-Steinberg-Algorithmus
* https://www.youtube.com/watch?v=0L2n8Tg2FwI (Daniel Shiffmann)
* https://editor.p5js.org/hzuellig/sketches/5cVszaGAJ

