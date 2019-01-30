Zurück zur [Startseite der Dokumentation über den Universalviewer](Home).

***

# Ein Testbild hosten

Auf der [IIPImage Server Seite](http://iipimage.sourceforge.net/documentation/images/#TIFF) kann man sich die Datei `PalaisDuLouvre.tif` herunterladen, die bereits das richtige Bildformat aufweist.

* Im Verzeichnis `C:\Apache24` habe ich einen Ordner `img` angelegt und dort die Datei `PalaisDuLouvre.tif` hineinkopiert.
* Starten des Apache Servers.
* Aufruf des Links `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=PalaisDuLouvre.tif&JTL=3`

Da in der Datei `httpd-iipimage.conf` im Verzeichnis `C:\Apache24\conf\extra` die Einstellung `FcgidInitialEnv FILESYSTEM_PREFIX "c:/Apache24/img/"` gesetzt wurde, muss beim Aufruf des Bilds nicht mehr der gesamte Pfad zum Bild verwendet werden, sondern nur mehr der Bildname.

Folgende Fehler sind mir dabei untergekommen:

* Es wird ein ungültiger Pfad verwendet: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=c:\PalaisDuLouvre.tif&JTL=3`
    Fehlermeldung: c:/Apache24/img/c:\PalaisDuLouvre.tif is not a regular file and no glob support enabled
* Es wurde kein Tile spezifiziert: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=PalaisDuLouvre.tif`
    Es wird keine Seite angezeigt.



# Ein beliebiges Bild hosten

Um ein beliebiges Bild auf den Server zu hosten, muss es in das richtige Format gebracht werden. Es sollte ein TIF-Format sein, das eine Bildpyramiden-Repräsentation des Bildes beinhaltet. Dies kann mit mehreren Tools realisiert werden.

Hier eine kurze Aufstellung von verworfenen Tools:

* Mit GIMP kann man das gewünschte TIF-Format erstellen, allerdings habe ich eine Testdatei als Standard TIF abgespeichert und diese konnte vom Server nicht verarbeitet werden. Eine entsprechende Anleitung das richtige TIF-Format einzustellen, habe ich nicht gefunden.
* Mit dem Befehl vips kann man eine Konversion des Bildes erstellen, allerdings ist dieser Befehl für Windows nicht so ohne weiteres verfügbar:
  * Die Library `libtiff` in cygwin ließ sich nicht installieren.
  * Die Library `libvips` ist zwar auf [Github](https://github.com/libvips/libvips) verfügbar, aber sie muss nach dem Download von `libvips-master.zip` erst gebaut werden.

Im Endeffekt habe ich ImageMagick installiert.

Mit dem Befehl
`magick convert test.jpg -define tiff:tile-geometry=256x256 -compress jpeg ptif:test.tif`
konnte ich die Datei `test.jpg` in das richtige TIF-Format konvertieren.

Nachdem ich die Datei `test.tif` in das Verzeichnis `C:\Apache24\img` kopiert habe, konnte ich die Datei mit der URL `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=3` auf dem Server sehen.

Allerdings haben sich beim Finden eines funktionierenden Links einige Fehlversuche eingeschlichen:

* Aufruf eines ungültigen Tiles: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=2` - Fehler: Asked for non-existent tile: 2
* Aufruf einer ungültigen Bildauflösung: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=7` - Fehler:     TPTImage :: Asked for non-existent resolution: 7

Daraus ergab sich für mich die Frage, wie der Universalviewer, die richtigen Aufrufe an den IIPImage Server stellen soll. Die Lösung dafür ist, dass der IIPImage Server mit der URL `http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=test.tif/info.json` Informationen zu dem Bild im JSON-Format zur Verfügung stellt.

# IIPImage Server URL Parameters

Auf [dieser Seite](http://iipimage.sourceforge.net/documentation/protocol/) habe ich mehr Informationen über die URL Parameter des IIPImage Servers gefunden. Darunter auch folgende Tabelle:

* **FIF:** Image path [FIF=/path/image.tif]
* **JTL:** Return a tile in JPEG format with index n at resolution level r [JTL=r,n]
* **CVT:** Export the full image or a region (only JPEG format currently supported) [CVT=jpeg]
* **WID:** Requested export image width in pixels for CVT requests [WID=w]
* **HEI:** Requested export image height in pixels for CVT requests [HEI=h]
* **RGN:** Define a region of interest starting at relative coordinates x,y with width w and height h. All values should be in ratios 0-1.0 [RGN=x,y,w,h]
* **CNT:** Contrast – multiplication of pixel values by factor [CNT=c]
* **ROT:** Rotate (and flip) image by given number of degrees. Only 90, 180 and 270 supported [ROT=r]. If angle is prefixed by an exclamation mark !, the image is flipped horizontally before rotation (ex: ROT=!90). Vertical flipping can be achieved by combining horizontal flipping and 180° rotation. (iipsrv version 1.0 and later)
* **GAM:** Apply gamma correction [GAM=g] (iipsrv version 1.0 and later)
* **SHD:** Simulated hill-shading for image normal data. The argument is the angle of incidence of the light source in the horizontal plane (from 12 o’clock) comma-separated with the vertical angle of incidence with 0 representing a horizontal direction and -1 vertically downwards.
* **CMP:** Generate colormap using one of the standard colormap schemes (GREY, JET, COLD, HOT, RED, GREEN and BLUE). [CMP=s] (iipsrv version 1.0 and later)
* **PFL:** Export profile at resolution r from position x1,y1 to x2, y2. Only horizontal or vertical profiles are currently supported [PFL=r:x1,y1-x2,y2]. (iipsrv version 1.0 and later)

Folgende Links zeigen ein paar Beispiele für die Anwendung dieser URL-Parameter. (Vorallem nach einem Neustart des Servers war es bei Firefox öfters notwendig den Cache zu leeren, damit die richtige Anzeige funktionierte.)

* `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&WID=400&CVT=jpeg` 
Das Bild wird im JPG-Format mit einer Breite von 400 Pixel angezeigt.

* `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=3,4` 
Vom Bild wird in der Auflösungs-Stufe 3 der 4. Teil angezeigt.

* `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&WID=400&RGN=0.25,0.25,0.5,0.5&CVT=jpeg` Eine bestimmte Region des Bilds wird im JPG-Format mit einer Breite von 400 Pixeln angezeigt.

***
Zurück zur [Startseite der Dokumentation über den Universalviewer](Home).

