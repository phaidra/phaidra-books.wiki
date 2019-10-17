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

In those sections I added the following locale for German: 
```json
{"name":"ge-GE","label":"Deutsch"}
```

Finally those sections looked like this: 
```json
"locales":[{"name":"ge-GE","label":"Deutsch"}, {"name":"cy-GB","label":"Cymraeg"},{"name":"en-GB","label":"English (GB)"},{"name":"fr-FR","label":"Français (FR)"},{"name":"sv-SE","label":"Svenska"}]
```
After restarting the UniversalViewer and clearing the cache of the browser the German language was available in the settings dialog. 

## Defining the German labels

For the support of the German labels the following files must be available in the lib folder of the UniversalViewer installation:

 * `uv-av-extension.ge-GE.config.json`
 * `uv-default-extension.ge-GE.config.json`
 * `uv-mediaelement-extension.ge-GE.config.json`
 * `uv-pdf-extension.ge-GE.config.json`
 * `uv-seadragon-extension.ge-GE.config.json`
 * `uv-virtex-extension.ge-GE.config.json`

The files I created for my installation can be downloaded here: https://github.com/phaidra/phaidra-books/tree/master/UniversalViewerLabels/target

I also wrote a program to create those files automatically from the English base files. The program (https://github.com/phaidra/phaidra-books/tree/master/UniversalViewerLabels/) consists of the following components: 


 * **TranslationTable.csv**: This file can be maintained in Microsoft Excel or Libre Office Calc (TranslationTable.ods), but must be saved in the CSV format (TranslationTable.csv) so that the program can work with it. It contains the German labels that should be used.

    In more detail it contains four columns:
   * `Parent`: The parent element, in which the label is used. (Mostly panels.)
   * `Property`: The property for which the label is defined. Please pay attention that the same property can appear several times, but only once under the same parent.
   * `English`: The English label for the property that I found in the file uv-seadragon-extension.en-GB.config.json.
   * `German`: The German label that should be applied for this property. **This is also the only column that should be edited!**
    
 * **The folder `source`**: The folder should contain all English configuration files (`*.en-GB.config.json` files) that can be found in the lib folder of the UniversalViewer installation.
    
 * **The folder `target`**:  In this folder the German label files (`*.ge-GE.config.json` files) are saved by the program.
    
 * **The folder `src`**: The Java source code files.
    
 * **The folder `build`**: The Java class files.
    
 * **build.bat**: Script to compile the program.
   
 * **run.bat**: Script to run the program.


The functionality of the program is as follows:

 * The translation table (`TranslationTable.csv`) is read.
 * The following steps are performed for each English label source file:
  * File is loaded from the `source` folder.
  * Labels are replaced - Three steps for each entry of the translation table:
    * Find the parent.
    * Find the property in the parent.
    * Set the German label for this property in that parent.
  * File is saved as German version in the `target` folder.


## Removing unsupported languages

To have the German language selectable in the settings for all supported languages, the German entry for the locales must be available in all `*.config.json` property files.

But as I can only support the English and the German language, I removed all other languages by proceeding according to the following steps:

 * I created a folder `unsupportedLanguages` in the `lib` folder and moved all `*.config.json` files except those that are ending with `*.en-GB.config.json` and `*.ge-GE.config.json` into this folder.
 * Then I modified the `locales` section in all remaining property files in the `lib` folder to look like this:

```json	
"locales":[{"name":"en-GB","label":"English (GB)"},{"name":"ge-GE","label":"Deutsch"}]
```

***

Back to [[Home]].