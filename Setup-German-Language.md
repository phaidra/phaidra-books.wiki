Back to [[Home]].

***

# Setup German Language

In this section it is explained how to setup the German language for the example UniversalViewer application. 

## Adding the German Language to the settings selection

In the example UniversalViewer when the settings are opened the following locales are available:

 * English (GB)
 * Cymraeg
 * Francais (FR)
 * Svenska
 * English GB (xx-XX)

In the `lib` folder of the UniversalViewer installation the following files are available: 

 * `uv-av-extension.en-GB.config.json`
 * `uv-default-extension.en-GB.config.json`
 * `uv-mediaelement-extension.en-GB.config.json`
 * `uv-pdf-extension.en-GB.config.json`
 * `uv-seadragon-extension.en-GB.config.json`
 * `uv-virtex-extension.en-GB.config.json`

In those files there are sections for the locales with the following content: 

```json
"locales":[{"name":"cy-GB","label":"Cymraeg"},{"name":"en-GB","label":"English (GB)"},{"name":"fr-FR","label":"Français (FR)"},{"name":"sv-SE","label":"Svenska"}]
```

***

Back to [[Home]].