Back to [[Home]].

***

# Create an own manifest.json

To create an own manifest the java project <a href="https://github.com/HuygensING/iiif-presentation-api" target="_blank">iiif-presentation-api</a> was downloaded.

To get it running, the following steps were performed: 
* <a href="https://maven.apache.org/" target="_blank">Maven</a> was installed into the directory `C:\mvn`. 
 
* The project was compiled with the following commands in the directory in which `iiif-presentation-api` was extracted:
 ``` 
set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_152\
"C:\mvn\bin\mvn" clean install
 ``` 
 
* The compilation created the file `iiif-presentation-frontend-impl-commandline-0-SNAPSHOT-jar-with-dependencies.jar`. This file was copied into a new directory where the following command was executed:
 ```java -cp iiif-presentation-frontend-impl-commandline-0-SNAPSHOT-jar-with-dependencies.jar de.digitalcollections.iiif.presentation.frontend.impl.commandline.v2_0_0.ManifestGenerator -d C:\Apache24\img -o manifest.json -u http://localhost:9090/ -x tif ``` 

A short description of the parameters:  
 * Absolute path to the directory with the images: `-d C:\Apache24\img` 
 * Output file: `-o manifest.json` 
 * Prefix for the path where the files are hosted: `-u http://localhost:9090/` 
 * Filetype filter: `-x tif` 
  
As output the following json file has been created:
```json
{
  "label" : "Manifest for img",
  "sequences" : [ {
    "canvases" : [ {
      "height" : 828,
      "images" : [ {
        "motivation" : "sc:painting",
        "on" : "http://localhost:9090/img/canvas/canvas-1",
        "resource" : {
          "service" : {
            "profile" : "http://iiif.io/api/image/2/level1.json",
            "@context" : "http://iiif.io/api/image/2/context.json",
            "@id" : "http://localhost:9090/img/PalaisDuLouvre.tif?"
          },
          "height" : 828,
          "width" : 4000,
          "@id" : "http://localhost:9090/img/PalaisDuLouvre.tif",
          "@type" : "dctypes:Image"
        },
        "@type" : "oa:Annotation"
      } ],
      "label" : "p-1",
      "width" : 4000,
      "@type" : "sc:Canvas",
      "@id" : "http://localhost:9090/img/canvas/canvas-1"
    }, {
      "height" : 2723,
      "images" : [ {
        "motivation" : "sc:painting",
        "on" : "http://localhost:9090/img/canvas/canvas-2",
        "resource" : {
          "service" : {
            "profile" : "http://iiif.io/api/image/2/level1.json",
            "@context" : "http://iiif.io/api/image/2/context.json",
            "@id" : "http://localhost:9090/img/test.tif?"
          },
          "height" : 2723,
          "width" : 2037,
          "@id" : "http://localhost:9090/img/test.tif",
          "@type" : "dctypes:Image"
        },
        "@type" : "oa:Annotation"
      } ],
      "label" : "p-2",
      "width" : 2037,
      "@type" : "sc:Canvas",
      "@id" : "http://localhost:9090/img/canvas/canvas-2"
    } ],
    "label" : "Current page order",
    "@type" : "sc:Sequence",
    "@id" : "http://localhost:9090/img/sequence/normal"
  } ],
  "@type" : "sc:Manifest",
  "@id" : "http://localhost:9090/img/manifest.json",
  "@context" : "http://iiif.io/api/presentation/2/context.json"
}
```

As there were two TIF files in the specified directory a file with two image references (`test.tif` and `PalaisDuLouvre.tif`) has been generated. For simplicity and to make it easier to get it running,the json content was reduced to serve only the image `test.tif`. Additionally the following replacements were made:

 * The link to the manifest `http://localhost:9090/img/manifest.json` was replaced by the real link thatwas finally used: `http://localhost:9090/manifests/manifest.json`

 * The links to the images `http://localhost:9090/img/test.tif` have been replaced by the linkswhere the images are reachable: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=test.tif`

 * In the canvas and sequence links the part `http://localhost:9090/img/` has been replaced by`http://localhost:9090/fcgi-bin/`.
```json
{
  "label" : "Manifest for img",
  "sequences" : [ {
    "canvases" : [ {
      "height" : 2723,
      "images" : [ {
        "motivation" : "sc:painting",
        "on" : "http://localhost:9090/fcgi-bin/canvas/canvas-1",
        "resource" : {
          "service" : {
            "profile" : "http://iiif.io/api/image/2/level1.json",
            "@context" : "http://iiif.io/api/image/2/context.json",
            "@id" : "http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=test.tif"
          },
          "height" : 2723,
          "width" : 2037,
          "@id" : "http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=test.tif",
          "@type" : "dctypes:Image"
        },
        "@type" : "oa:Annotation"
      } ],
      "label" : "p-1",
      "width" : 2037,
      "@type" : "sc:Canvas",
      "@id" : "http://localhost:9090/fcgi-bin/canvas/canvas-1"
    } ],
    "label" : "Current page order",
    "@type" : "sc:Sequence",
    "@id" : "http://localhost:9090/fcgi-bin/sequence/normal"
  } ],
  "@type" : "sc:Manifest",
  "@id" : "http://localhost:9090/manifests/manifest.json",
  "@context" : "http://iiif.io/api/presentation/2/context.json"
}
```

This `manifest.json` was copied into the directory `C:\Apache24\htdocs\manifests`. After starting the Apache server and the Universalviewer the file `test.tif` could be watched by opening the URL `http://localhost:4444/examples/uv/uv.html#?manifest=http://localhost:9090/manifests/manifest.json`

## Pitfalls on the way to host the own manifest

When I attempted to open the the URL `http://localhost:4444/examples/uv/uv.html#?manifest=http://localhost:9090/manifests/manifest.json` for the first time I got the error message: 

`Your log-in attempt did not appear to be successful. Please try again.`

In the console of the browser there was the following error message visible:

`Cross origin request blocked: The cross origin rule prohibits the reading of the external resource http://localhost:9090/manifests/manifest.json (Reason: CORS attack failed).`

To solve this I had to follow <a href="https://enable-cors.org/server_apache.html" target="_blank">this instruction</a>:
 * In the file `conf\httpd.conf` of the Apache installation underneath the line 
```<Directory "${SRVROOT}/htdocs">``` 
the following line needs to be added:
```Header set Access-Control-Allow-Origin "*"```
as discussed in the section [[Installation of Apache and IIPImpage Server on Windows 10]].

* Restart the Apache server.
* Clear browser cache.
* Open the URL `http://localhost:4444/examples/uv/uv.html#?manifest=http://localhost:9090/manifests/manifest.json`in a new browser tab.

Then I received the error in the console:
```Cross origin request blocked: The cross origin rule prohibits the reading of the external resource http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=test.tif/info.json (Reason: CORS attack failed).```


* In the file `C:\Apache24\conf\extra\httpd-iipimage.conf` underneath the line
```<directory "C:/Apache24/fcgi-bin">``` 
the following line needs to be added:
```Header set Access-Control-Allow-Origin "*"```
as discussed in the section [[Installation of Apache and IIPImpage Server on Windows 10]].
* Restart the Apache server.
* Clear browser cache.
* Open the URL `http://localhost:4444/examples/uv/uv.html#?manifest=http://localhost:9090/manifests/manifest.json`in a new browser tab.

**Then it worked!**

## Further features

### Single page and two page view

To show the icons `Single page view` and `Two page view` in the right upper corner beside the `Gallery` the property `"viewingHint":	"paged"` has to be added to the `sequence` object. 



![Icons single page view and two page view](https://wanderinformatiker.at/knowledgebase/img/universalviewer/twoPageView.png)

**Picture 1:** icons `Single page view` and `Two page view` 

The following json snippet shows an example. 

```json
... 
  "sequences": [ {
        "label": "Current page order",
        "@type": "sc:Sequence",
        "@id": "http://localhost:9090/fcgi-bin/sequence/normal",
        "viewingHint": "paged",
... 
```

### Further downloads

In the lower left corner of the Universalviewer page there is a download symbol that allows the Download of the current page in the JPG format.

To specify alternative Download options the property `rendering` has to be added to the `sequence` object. The following code shows an example. 

```json
...
"sequences": [ {
    "label": "Current page order",
    "@type": "sc:Sequence",
    "@id": "http://localhost:9090/fcgi-bin/sequence/normal",
    "rendering": [
      {
        "@id": "http://my.pdf.link",
        "format": "application/pdf",
        "label": "Download as PDF"
      },
      {
        "@id": "http://my.txt.link",
        "format": "text/plain",
        "label": "Download raw text"
      }
    ],
    "viewingHint": "paged",
    ...
```

In this example `http://my.pdf.link` represents a link to a PDF download for the book and `http://my.txt.link` represents a link to a text file. Adding this to the `sequence` objects leads to the the following download view. 

![Alternative Downloads in the Download dialog ](https://wanderinformatiker.at/knowledgebase/img/universalviewer/download.png)

**Picture 2:** Alternative Downloads in the Download dialog

### Filling the "more information" panel

On the right side of the Universalviewer page there is a panel with the title "more information", which can be expanded and collapsed.

To fill this panel with data a `metadata` property has to be added to the root of the manifest. This `metadata` property is an array containing objects with a `label` and a `value` property. The `label` is represented as heading and the `value` as paragraph below this heading. The `value` section may contain some HTML markup. For example links (`<a href=''>`) and line breaks (`<br/>`) are interpreted. Markups for lists (`<ul>`, `<li>`) were shown as text.

The following code snippet shows an example: 

```json
  ...
"label": "Beitrag zur deutschen Mythologie und Sittenkunde aus dem Volksleben der Deutschen in Ungern",
"@type": "sc:Manifest",
"@id": "http://localhost:9090/manifests/manifest_AHB-01-AC15148377-0.json",
"@context": "http://iiif.io/api/presentation/2/context.json",
"metadata": [
  {
    "label": "Title",
    "value": "Beitrag zur deutschen Mythologie und Sittenkunde aus dem Volksleben der Deutschen in Ungern"
  },
  {
    "label": "Further information",
    "value": "als Aufmunterung zu größeren Sammlungen in den deutschen Gegenden Ungerns. Presburg, Wigand in Comm. 1855. 40 S. bibliografische Angaben"
  },
  {
    "label": "Author(s)",
    "value": "Unknown author"
  },
  {
    "label": "Publication date",
    "value": "1980"
  },
  {
    "label": "Permalink zum Buch",
    "value": "<a href="http://phaidra.univie.ac.at/o:912811">http://phaidra.univie.ac.at/o:912811</a>"
  },
  {
    "label": "Permalink zur aktuellen Seite",
    "value": "<a href="http://phaidra.univie.ac.at/o:912812">http://phaidra.univie.ac.at/o:912812</a>"
  }
],
"sequences": [
  ...
```

This example renders as follows in the "more information" panel: 

![A filled more information panel  ](https://wanderinformatiker.at/knowledgebase/img/universalviewer/moreInformation.png)

**Picture 3:** A filled "more information" panel  

### The license of the shown content

It is possible to link a license for the shown content at the bottom of the "more information" panel. To achieve this a `license` property has to be set in the root of the manifest. The value of this property is immediately rendered as link, so it is necessary to specify a valid link to a license.

The following code snippet shows an example: 

```json
...
"label": "Beitrag zur deutschen Mythologie und Sittenkunde aus dem Volksleben der Deutschen in Ungern",
"@type": "sc:Manifest",
"@id": "http://localhost:9090/manifests/manifest_AHB-01-AC15148377-0.json",
"@context": "http://iiif.io/api/presentation/2/context.json",
"license": "https://creativecommons.org/licenses/by-nc/4.0/",
"metadata":
  ...
```

Finally a picture how this `license` property renders in the "more information" panel. 

![The license section in the more information panel](https://wanderinformatiker.at/knowledgebase/img/universalviewer/license.png)

**Picture 4:** The license section in the "more information" panel  

### Copyright information

It is possible to show copyright information in the "more information" panel as well as in an initial popup window when opening the resource. This popup window can be closed. To achieve this a `attribution` property has to be set in the root of the manifest.

The following code snippet shows an example: 

```json
...
"license": "https://creativecommons.org/licenses/by-nc/4.0/",
"attribution": "My copyright text",
"metadata": [
  ...
```

![The attribution popup and the attriution section in the more information panel](https://wanderinformatiker.at/knowledgebase/img/universalviewer/attribution.png)

**Picture 5:** The attribution popup and the attriution section in the "more information" panel 


### Logo image

It is possible to specify a logo image that should be referenced with the resource. This might also be a logo representing the organization that is responsible for the shown content. It is recommended that the logo image is also hosted on an IIIF Server to provide operations like resizing, but it is also possible to use a link to a static image.

To integrate this small image in the "more information" panel a `logo` property has to be set in the root of the manifest. The following code snippet shows an example: 

```json
...
"license": "Lizenz Information: CC BY-NC 2.0 AT - Creative Commons Namensnennung - Keine kommerzielle Nutzung 2.0 Österreich",
"logo": "http://localhost:9090/favicon.png",
"attribution": "My copyright text",
"metadata": [
 ...
```

![The logo in the more information panel ](https://wanderinformatiker.at/knowledgebase/img/universalviewer/logo.png)

**Picture 6:** The logo in the "more information" panel


Table of contents

It is possible to introduce an index tab in the content panel, which represents the table of contents. Each entry is a link to the page of the book that represents the start of the chapter. The thumbnails of the book pages are still available in a separate thumbnail tab.

To achieve this a `structures` array has to be introduced. Each entry represents an entry in the table of contents. It consists of an unique `id`, the `type`, a `label` (ie. the text of the table of content entry) and the link to the `canvas` object that represents the first page.

The following snippet shows an example, which finally renders as shown in picture 7. 

```json
...
"sequences": [
...
],
"structures": [
    {
      "@id": "http://localhost:9090/fcgi-bin/range/r-0",
      "@type": "sc:Range",
      "label": "Buchdeckel vorne.",
      "canvases": [
        "http://localhost:9090/fcgi-bin/canvas/canvas-1"
      ]
    },
    {
      "@id": "http://localhost:9090/fcgi-bin/range/r-1",
      "@type": "sc:Range",
      "label": "Beitrag zur deutschen Mythologie und Sittenkunde. Aus dem Volksleben der Deutschen in Ungern. Mitgeteilt durch K.J. Schröer.",
      "canvases": [
        "http://localhost:9090/fcgi-bin/canvas/canvas-3"
      ]
    },
    ...
  ]
 ...
```

![The table of context as index tab in the content panel  ](https://wanderinformatiker.at/knowledgebase/img/universalviewer/tableOfContents.png)

**Picture 7:** The table of context as index tab in the content panel  

***

Back to [[Home]].