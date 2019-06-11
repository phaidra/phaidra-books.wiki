Back to [[Home]].

***

# Preconditions

 
* The Apache server and the IIPImage server needs to be setup as outlined on the pages [[Installation of Apache and IIPImpage Server on Windows 10]] and [[Host an image on IIPImage server]]. 
 
* The Universalviewer needs to be setup as outlined on the page [[Installation of Universalviewer]]. 
 
* Beside the installation of Node.js also the module `xml2js` needs to be installed as outlined on the page [[A webpage that saves XML files]]. 
 
* The images of the book pages have to be distributed to the image folder on the Apache server. The images must be in a folder that is named as the book and need to have the file type extension .tif. (An example will be given below.) 
 (For this path where all the images are stored the Apache configuration `Header set Access-Control-Allow-Origin "*"` must be set, otherwise a cross origin request from the Universalviewer might get blocked.) 
 
* The book data has to be exported as xml into a folder where the application can pick it up. For each book a separate folder has to be generated. In this folder the following xml files have to be placed:  
* `bookstructure.xml`: Contains `book:page` elements for each page of the book holding the attributes `filename` and `abspagenum`. 
 
* For each page there should be an xml file with a file name of the format `XXXXXXXXX_<abspagenum>.xml`, where `XXXXXXXXX` is an arbitrary alphanumerical value and where `<abspagenum>` must be a numerical value that can contain leading zeroes, but which must be convertable into an integer matching the `abspagenum` of the image file in the `bookstructure.xml`. 
  
 
* Finally the program files have to be placed in a folder. 
# Configuration

 Before starting the application the following configuration settings can be made in the file `configuration.js`:  
* `manifestUrl`: The base url where the manifests can be reached on the Apache server. 
 
* `manifestPath`: The path to the directory where the manifests should be stored so that they are hosted on the Apache server. (For this path the Apache configuration `Header set Access-Control-Allow-Origin "*"` must be set, otherwise a cross origin request from the Universalviewer might get blocked.) 
 
* `bookPath`: The path to the directory where the book folders are stored, for which the manifest files should be generated. 
 
* `bookStructureFileName`: The file name of the bookstructure file. By default set to `bookstructure.xml`. 
 
* `imageUrl`: The base url that allows the Universalviewer to query the `info.json` from the Apache server for the specific image. 
 
* `canvasUrl`: The base url that is used to create the canvas urls. 
 # Execution

When the preconditions are given and the configuration has been done, the program can be executed withthe command `node main.js`.

For each folder in the directory specified by the `bookPath` configuration thefollowing steps are done: 
* The folder name is taken as book name. 
 
* A manifest with the filename `manifest_<book name>.json` is created and stored in the directory specified by the `manifestPath` configuration. 
 
* All images that are listed in the `bookstructure.xml` are added to the manifest. 
# An example

For the example the following assumptions are made: 
* In the directory specified by `bookPath` configuration there is a folder called `book1`. 
 
* The file `bookstructure.xml` specifies 3 `book:page` elements with the followig attributes:  
* filename: image1.jpg, abspagenum: 1 
 
* filename: arbitraryFileName.jpg, abspagenum: 2 
 
* filename: XYZ.jpg, abspagenum: 3 
  
To make the process and the program work the following preconditions must be fulfilled: 
* In the Apache file structure where the images are hosted, there must be a folder named `book1`. 
 
* In this folder the images must be saved as `image1.tif`, `arbitraryFileName.tif` and `XYZ.tif` in the correct tif format so that it can be hosted by the IIPImage server. 
 
* In the folder book folder where the `bookstructure.xml` is stored, also the files `XXXXXXXXX_000000001.xml`, `XXXXXXXXX_000000002.xml` and `XXXXXXXXX_000000003.xml` must be stored, which specify more information. 
The program creates the file `manifest_book1.xml` in the directory specified by the`manifestPath` configuration.


# Next things to realize

## Phase 2

 * console.log in eine Datei ausgeben lassen (pro Buch eine eigene Datei)

 * Thumbnail-Problem: .htaccess so einstellen, dass zweites ? abgeschnitten wird (Siehe https://github.com/UniversalViewer/universalviewer/issues/537)

 * Einlesen von mehreren Büchern realisieren / main.js aufräumen

 * Metadaten auf json hinzufuegen: Titel, Lizenz, ...(https://fedora.phaidra.univie.ac.at/fedora/objects/o:912811/methods/bdef:Book/view#)

 * Doppelseitenanzeige (http://access.bl.uk/item/viewer/ark:/81055/vdc_00000004216E)

 * Inhaltsverzeichnis

 * Mehrschprachige oeberflaeche?

## Phase 3

 * Docker-Image erstellen?

 * Finden und Markieren von Texten

***

Back to [[Home]].