Back to [[home]].

***

# Host a test image

The test image file `PalaisDuLouvre.tif` with the correct format is provided on the [IIPImage Server page](http://iipimage.sourceforge.net/documentation/images/#TIFF).

* In the directory `C:\Apache24` I created the folder `img` and copied the file `PalaisDuLouvre.tif` into it.
* Restart the Apache server. 
* Open the link `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=PalaisDuLouvre.tif&JTL=3` in your browser.

In the file `httpd-iipimage.conf`, which is located in the directory `C:\Apache24\conf\extra`, we made the setting `FcgidInitialEnv FILESYSTEM_PREFIX "c:/Apache24/img/"`. This is the reason why only the image name has to be specified in the URL and no longer the whole path for the image. 

When checking the correct link for the image, I observed the following errors: 
* An invalid path is used: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=c:\PalaisDuLouvre.tif&JTL=3`
    Error: c:/Apache24/img/c:\PalaisDuLouvre.tif is not a regular file and no glob support enabled
* No tile is specified: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=PalaisDuLouvre.tif`
    No page is shown.



# Host an arbitrary image

To host your own image on the server, it must be converted into the correct image format. A TIF format is requested, that contains an image pyramide represantation of the picture. This can be realized with several tools. 

The following list shows tools for that task, which I rejected: 

* With GIMP the correct TIF format can be created, but I saved an example file as TIF and it could not be used by the server. I could not find an instruction how to create the correct TIF format with GIMP. 
* The command `vips` can convert the image into the correct format, but this command is not directly available for Windows: 
  * The library `libtiff` for cygwin could not be installed. 
  * The library `libvips` is available on [Github](https://github.com/libvips/libvips) but it has to be built after downloading the file `libvips-master.zip`.

Finally I installed [ImageMagick](http://www.imagemagick.org/script/download.php). 

The command 
`magick convert test.jpg -define tiff:tile-geometry=256x256 -compress jpeg ptif:test.tif`
converted the file `test.jpg` into the correct TIF format. 

After copying the file `test.tif` into the folder `C:\Apache24\img`, I could see the image by opening the URL `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=3` in the browser. 

On the search for the correct URL to display the image, the following errors were observed: 

* An invalid tile has been specified: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=2` - Error: Asked for non-existent tile: 2
* An invalid image resolution was specified: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?FIF=test.tif&JTL=7` - Error:     TPTImage :: Asked for non-existent resolution: 7

Consequently I asked myself how the Universalviewer creates the correct requests to the IIPImage server. The solution is that the IIPImage server provides an image description in a JSON format with the URL `http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=test.tif/info.json`. 

# IIPImage Server URL Parameters

On [this page](http://iipimage.sourceforge.net/documentation/protocol/) I found more information about the URL parameters of the IIPImage server. The page included also the following table: 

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
Back to [[home]].

