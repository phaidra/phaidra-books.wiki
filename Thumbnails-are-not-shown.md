Back to [[Home]].

***

# Thumbnails are not shown

## Problem description

In my initial setup the thumbnails that represent the pages of the book were not shown, although the big versions in the main view were represented correctly. 

![Thumbnails are not shown.](https://wanderinformatiker.at/knowledgebase/img/universalviewer/thumbnailsNotShown.png)

**Picture 8:** Thumbnails are not shown.
Picture 8: 



The reason for this is, that links to the thumbnails contained two ? characters, because the universal viewer adds a parameter that looks like this: `?t=1572936590803`. In total the link to retreive the thumbnail looks like this: `http://localhost:9090/fcgi-bin/iipsrv.fcgi?IIIF=AHB-01-AC15148377-0/AHB-01000-AC15148377-image-001-00.tif/full/90,/0/default.jpg?t=1572936590803`

Although the link would just work fine without this additional parameter, the reason for this issue as it is described in [this bug report](https://github.com/UniversalViewer/universalviewer/issues/537), is that the base url "is not considered an IIIF Image API url, where the iiif parameters must be stored in the path, and not in the query (where order is not important). No query parameters should be present in an url like that."

In the ongoing discussion [a feature](https://github.com/UniversalViewer/universalviewer/pull/585) was introduced that allows to configure the UniversalViewer so that the parameter is not added to the thumbnail url. To achieve this for the property `thumbsCacheInvalidation` the setting of `enabled` must be set to `false` in all config files. 

## Solution

The solution in detail means that all config files have to be edited, so that the section 

```json
"thumbsCacheInvalidation":{"enabled":true,"paramType":"?"}
```
 is changed to

```json
"thumbsCacheInvalidation":{"enabled":false,"paramType":"?"}
```

As outlined in the section [[Setup German Language]] the following config files must be modified for each language: 

 * `uv-av-extension.<language>.config.json`
 * `uv-default-extension.<language>.config.json`
 * `uv-mediaelement-extension.<language>.config.json`
 * `uv-pdf-extension.<language>.config.json`
 * `uv-seadragon-extension.<language>.config.json`
 * `uv-virtex-extension.<language>.config.json`


***
Back to [[Home]].