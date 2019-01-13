Apache und IIPImpage Server Installation auf Windows 10
Diese Anleitung basiert auf der Dokumentation How-to install IIPImageServer on your Windows computer using Apache 2.2 in 11 easy steps! Da diese Anleitung aber schon aus dem Jahr 2008 stammt, muss man auch die Kommentare dazu bzw. die Readme-Dateien, die bei den zip-Dateien mitgeliefert werden, berücksichtigen.

Installation von Apache

Für die Installation wurde die 32 Bit Version von Apache 2.4.37 von der Apache Lounge heruntergeladen. Die 32 bit Version habe ich gewählt, weil der IIPImage Server ebenfalls in der 32 Bit Version zur Verfügung gestanden ist.

    httpd-2.4.37-win32-VC15.zip runterladen und den Inhalt in das Verzeichnis C:\Apache24 entpacken.
    Weil eine andere Server Installation (IIS) bereits auf den Port 80 schaut, musste in der Datei conf\httpd.conf der Port umgestellt werden. In meinem Fall habe ich in der Zeile 60 das Attribut Listen auf 9090 gesetzt:
    Listen 9090

Zum Starten des Servers waren danach folgende Schritte notwendig:

    Commandline Fenster öffnen und in Verzeichnis C:\Apache24\bin wechseln und httpd.exe ausführen.
    Browser öffnen und http://localhost:9090 aufrufen.

Im Browser sollte danach eine Seite mit "It works!" angezeigt werden. (Offensichtlich war daher laut der Readme-Datei des Apache Servers Visual C++ Redistributable for Visual Studio 2017 x86 auf meinem Rechner bereits installiert.)

Installation von mod_fcgid

Für die Installation habe ich die Datei mod_fcgid-2.3.9-win32-VC15.zip von der Apache Lounge heruntergeladen.

    mod_fcgid-2.3.9-win32-VC15.zip entpacken.
    Die Datei mod_fcgid.so in das Verzeichnis C:\Apache24\modules kopieren.
    Am Ende der Datei conf/httpd.conf folgende Zeilen einfügen:
    #mod_fcgid
    LoadModule fcgid_module modules/mod_fcgid.so
    Apache Server neu starten.

Installation von IIPImage Server

Die Datei iipsrv-1.0-win32.zip von der Seite Download-Seite des IIPImage Servers herunterladen.

    iipsrv-1.0-win32.zip entpacken.
    Das entpackte Verzeichnis fcgi-bin muss in das Verzeichnis C:\Apache24 kopiert werden.
    Im Verzeichnis C:\Apache24\conf\extra die Datei httpd-iipimage.conf generieren und folgenden Inhalt reingeben:

    # Settings for user home directories
    #
    # Required module: mod_fcgid
    # Create a directory for the iipsrv binary
    ScriptAlias /fcgi-bin/ "C:/Apache24/fcgi-bin/"
    # Set the options on that directory
    <directory "C:/Apache24/fcgi-bin">
    AllowOverride None
    Options None
    Require all granted
    # Set the module handler
    AddHandler fcgid-script .fcgi
    </directory>
    # Set our environment variables for the IIP server
    #Logging is OFF
    #DefaultInitEnv VERBOSITY "0"
    #full logging
    #DefaultInitEnv VERBOSITY "10"
    #DefaultInitEnv LOGFILE "C:/Apache24/logs/IIPImageServer.log"
    #DefaultInitEnv MAX_IMAGE_CACHE_SIZE "10"
    #DefaultInitEnv JPEG_QUALITY "50"
    #DefaultInitEnv MAX_CVT "3000"
    #DefaultInitEnv FILESYSTEM_PREFIX "c:/Apache24/img/"

    FcgidInitialEnv VERBOSITY "10"
    FcgidInitialEnv LOGFILE "C:/Apache24/logs/IIPImageServer.log"
    FcgidInitialEnv MAX_IMAGE_CACHE_SIZE "10"
    FcgidInitialEnv JPEG_QUALITY "50"
    FcgidInitialEnv MAX_CVT "3000"
    FcgidInitialEnv FILESYSTEM_PREFIX "c:/Apache24/img/"


    # Define the idle timeout as unlimited and the number of processes we want
    #IdleTimeout -1


    # Define the idle timeout as unlimited and the number of
    # processes we want
    FcgidIdleTimeout 0
    FcgidMaxProcessesPerClass 1
    Am Ende der Datei conf\httpd.conf folgenden Text hinzufügen: <IfModule fcgid_module>
    # IIPImageServer configuration directory
    Include conf/extra/httpd-iipimage.conf
    </IfModule>
    Apache neu starten, was etwas dauern kann.
    Den Link http://localhost:9090/fcgi-bin/iipsrv.fcgi im Browser öffnen.

Nun sollte man eine Webseite sehen, auf der die Version des IIPImage Servers und ein Link zur Projekt-Homepage angezeigt werden.

Log-Messages des IIPImage Servers werden in der Datei C:\Apache24\logs\IIPImageServer.log gespeichert. 

Bild auf IIPImage Server hosten
Ein Testbild hosten

Auf der IIPImage Server Seite kann man sich die Datei PalaisDuLouvre.tif herunterladen, die bereits das richtige Bildformat aufweist.

    Im Verzeichnis C:\Apache24 habe ich einen Ordner img angelegt und dort die Datei PalaisDuLouvre.tif hineinkopiert.
    Starten des Apache Servers.
    Aufruf des Links
    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=PalaisDuLouvre.tif&JTL=3

Da wir in der Datei httpd-iipimage.conf im Verzeichnis C:\Apache24\conf\extra die Einstellung FcgidInitialEnv FILESYSTEM_PREFIX "c:/Apache24/img/" gesetzt wurde, muss beim Aufruf des Bilds nicht mehr der gesamte Pfad zum Bild verwendet werden, sondern nur mehr der Bildname.

Folgende Fehler sind mir dabei untergekommen:

    Es wird ein ungültiger Pfad verwendet:
    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=c:\PalaisDuLouvre.tif&JTL=3
    Fehlermeldung: c:/Apache24/img/c:\PalaisDuLouvre.tif is not a regular file and no glob support enabled
    Es wurde kein Tile spezifiziert:
    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=PalaisDuLouvre.tif
    Es wird keine Seite angezeigt.



Ein beliebiges Bild hosten

Um ein beliebiges Bild auf den Server zu hosten, muss es in das richtige Format gebracht werden. Es sollte ein TIF-Format sein, das eine Bildpyramiden-Repräsentation des Bildes beinhaltet. Dies kann mit mehreren Tools realisiert werden.

Hier eine kurze Aufstellung von verworfenen Tools:

    Mit GIMP kann man das gewünschte TIF-Format erstellen, allerdings habe ich eine Testdatei als Standard TIF abgespeichert und diese konnte vom Server nicht verarbeitet werden. Eine entsprechende Anleitung das richtige TIF-Format einzustellen, habe ich nicht gefunden.
    Mit dem Befehl vips kann man eine Konversion des Bildes erstellen, allerdings ist dieser Befehl für Windows nicht so ohne weiteres verfügbar:
        Die Library libtiff in cygwin ließ sich nicht installieren.
        Die Library libvips ist zwar auf Github verfügbar, aber sie muss nach dem Download von libvips-master.zip erst gebaut werden.

Im Endeffekt habe ich ImageMagick installiert.

Mit dem Befehl
magick convert test.jpg -define tiff:tile-geometry=256x256 -compress jpeg ptif:test.tif
konnte ich die Datei test.jpg in das richtige TIF-Format konvertieren.

Nachdem ich die Datei test.tif in das Verzeichnis C:\Apache24\img kopiert habe konnte ich die Datei mit der URL http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=3 auf dem Server sehen.

Allerdings haben sich beim Finden eines funktionierenden Links einige Fehlversuche eingeschlichen:

    Aufruf eines ungültigen Tiles:
    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=2
    Fehler: Asked for non-existent tile: 2
    Aufruf einer ungültigen Bildauflösung:
    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=7
    TPTImage :: Asked for non-existent resolution: 7

Daraus ergab sich für mich die Frage, wie der Universalviewer, die richtigen Aufrufe an den IIPImage Server stellen soll. Die Lösung dafür ist, dass der IIPImage Server mit der URL http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=test.tif/info.json Informationen zu dem Bild im JSON-Format zur Verfügung stellt.

IIPImage Server URL Parameters

Auf dieser Seite habe ich mehr Informationen über die URL Parameter des IIPImage Servers gefunden. Darunter auch folgende Tabelle:

FIF	Image path [FIF=/path/image.tif]
JTL	Return a tile in JPEG format with index n at resolution level r [JTL=r,n]
CVT	Export the full image or a region (only JPEG format currently supported) [CVT=jpeg]
WID	Requested export image width in pixels for CVT requests [WID=w]
HEI	Requested export image height in pixels for CVT requests [HEI=h]
RGN	Define a region of interest starting at relative coordinates x,y with width w and height h. All values should be in ratios 0-1.0 [RGN=x,y,w,h]
CNT	Contrast – multiplication of pixel values by factor [CNT=c]
ROT	Rotate (and flip) image by given number of degrees. Only 90, 180 and 270 supported [ROT=r]. If angle is prefixed by an exclamation mark !, the image is flipped horizontally before rotation (ex: ROT=!90). Vertical flipping can be achieved by combining horizontal flipping and 180° rotation. (iipsrv version 1.0 and later)
GAM	Apply gamma correction [GAM=g] (iipsrv version 1.0 and later)
SHD	Simulated hill-shading for image normal data. The argument is the angle of incidence of the light source in the horizontal plane (from 12 o’clock) comma-separated with the vertical angle of incidence with 0 representing a horizontal direction and -1 vertically downwards.
CMP	Generate colormap using one of the standard colormap schemes (GREY, JET, COLD, HOT, RED, GREEN and BLUE). [CMP=s] (iipsrv version 1.0 and later)
PFL	Export profile at resolution r from position x1,y1 to x2, y2. Only horizontal or vertical profiles are currently supported [PFL=r:x1,y1-x2,y2]. (iipsrv version 1.0 and later)
Folgende Links zeigen ein paar Beispiele für die Anwendung dieser URL-Parameter. (Vorallem nach einem Neustart des Servers war es bei Firefox öfters notwendig den Cache zu leeren, damit die richtige Anzeige funktionierte.)

    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&WID=400&CVT=jpeg
    Das Bild wird im JPG-Format mit einer Breite von 400 Pixel angezeigt.
    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=3,4
    Vom Bild wird in der Auflösungs-Stufe 3 der 4. Teil angezeigt.
    http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&WID=400&RGN=0.25,0.25,0.5,0.5&CVT=jpeg
    Eine bestimmte Region des Bilds wird im JPG-Format mit einer Breite von 400 Pixeln angezeigt.

Installation von Universalviewer
Für die Installation des Universalviewer bin ich dieser Anleitung gefolgt.

    Node.js muss installiert werden. (Download)
    Git installieren (Download)
    Grunt installieren: In der Commandozeile npm install -g grunt-cli ausführen.
    Das Universalviewer Repository und das Beispiel-Module klonen:
    In der Commandozeile
    git clone https://github.com/UniversalViewer/universalviewer.git --recursive
    ausführen.
    UniversalViewer installieren: In der Commandozeile in das eben erstellt universalviewer Verzeichnis wechseln und npm install ausführen.

Nach der Installation muss der Universalviewer gestartet werden.

    Commandline öffnen und in das Verzeichnis des universalviewers wechseln.
    Server starten: npm run server

Jetzt sollte man unter http://localhost:4444/examples/index.html eine Beispiel-Anwendung sehen, bei der man unterschiedliche Bücher ansehen kann.

Eine Standard-Seite für den Universalviewer ist auf http://localhost:4444/examples/uv/uv.html zu finden. 
