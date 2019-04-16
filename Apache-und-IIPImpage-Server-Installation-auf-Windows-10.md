Zurück zur [Startseite der Dokumentation über den Universalviewer](Home).

***

Diese Anleitung basiert auf der Dokumentation [How-to install IIPImageServer on your Windows computer using Apache 2.2 in 11 easy steps!](http://iipimage.sourceforge.net/2008/06/how-to-install-iipimageserver-on-your-windows-computer-using-apache-22-in-11-easy-steps/). Da diese Anleitung aber schon aus dem Jahr 2008 stammt, muss man auch die Kommentare dazu bzw. die Readme-Dateien, die bei den zip-Dateien mitgeliefert werden, berücksichtigen.

# Installation von Apache

Für die Installation wurde die 32 Bit Version von Apache 2.4.37 von der [Apache Lounge](https://www.apachelounge.com/download/) heruntergeladen. Die 32 bit Version habe ich gewählt, weil der IIPImage Server ebenfalls in der 32 Bit Version zur Verfügung gestanden ist.

* `httpd-2.4.37-win32-VC15.zip` runterladen und den Inhalt in das Verzeichnis `C:\Apache24` entpacken.
* Weil eine andere Server Installation (IIS) bereits auf den Port 80 schaut, musste in der Datei `conf\httpd.conf` der Port umgestellt werden. In meinem Fall habe ich in der Zeile 60 das Attribut Listen auf 9090 gesetzt:
    `Listen 9090`

Zum Starten des Servers waren danach folgende Schritte notwendig:

* Commandline Fenster öffnen und in Verzeichnis `C:\Apache24\bin` wechseln und `httpd.exe` ausführen.
* Browser öffnen und `http://localhost:9090` aufrufen.

Im Browser sollte danach eine Seite mit "It works!" angezeigt werden. (Offensichtlich war daher laut der Readme-Datei des Apache Servers Visual C++ Redistributable for Visual Studio 2017 x86 auf meinem Rechner bereits installiert.)

# Installation von mod_fcgid

Für die Installation habe ich die Datei `mod_fcgid-2.3.9-win32-VC15.zip` von der [Apache Lounge](https://www.apachelounge.com/download/) heruntergeladen.

* `mod_fcgid-2.3.9-win32-VC15.zip` entpacken.
* Die Datei `mod_fcgid.so` in das Verzeichnis `C:\Apache24\modules` kopieren.
* Am Ende der Datei `conf/httpd.conf` folgende Zeilen einfügen:

    `#mod_fcgid`

    `LoadModule fcgid_module modules/mod_fcgid.so`
* Apache Server neu starten.

# Installation von IIPImage Server

Die Datei `iipsrv-1.0-win32.zip` von der Seite [Download-Seite des IIPImage Servers](http://iipimage.sourceforge.net/download/) herunterladen.

* `iipsrv-1.0-win32.zip` entpacken.
* Das entpackte Verzeichnis `fcgi-bin` muss in das Verzeichnis `C:\Apache24` kopiert werden.
* Im Verzeichnis `C:\Apache24\conf\extra` die Datei `httpd-iipimage.conf` generieren und folgenden Inhalt reingeben:
```
            # Settings for user home directories
            #
            # Required module: mod_fcgid
            # Create a directory for the iipsrv binary
            ScriptAlias /fcgi-bin/ "C:/Apache24/fcgi-bin/"
            # Set the options on that directory
            <directory "C:/Apache24/fcgi-bin">
            Header set Access-Control-Allow-Origin "*"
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
```

* In der Datei `conf\httpd.conf` muss unter der Zeile `<Directory "${SRVROOT}/htdocs">` folgende Zeile eingefügt werden:
`Header set Access-Control-Allow-Origin "*"`
Dies ist notwendig für den Fall dass `manifest.json` Dateien im Verzeichnis `htdocs` des Apache servers gehostet werden. Andernfalls kommt es zu Fehlern in der Anzeige beim Universalviewer aufgrund von blockierten Cross origin requests.

* Am Ende der Datei `conf\httpd.conf` folgenden Text hinzufügen: 
```
   <IfModule fcgid_module>
    # IIPImageServer configuration directory
    Include conf/extra/httpd-iipimage.conf
   </IfModule>
```
* Apache neu starten, was etwas dauern kann.
* Den Link `http://localhost:9090/fcgi-bin/iipsrv.fcgi` im Browser öffnen.

Nun sollte man eine Webseite sehen, auf der die Version des IIPImage Servers und ein Link zur Projekt-Homepage angezeigt werden.

Log-Messages des IIPImage Servers werden in der Datei `C:\Apache24\logs\IIPImageServer.log` gespeichert. 

***
Zurück zur [Startseite der Dokumentation über den Universalviewer](Home).
