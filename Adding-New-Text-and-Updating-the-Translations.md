### Adding new text to the site
In order to enable translation of the site to different languages, text that appears on the screen should never be hard coded.

The following steps are required for every new text:

1. Add a new variable to the ```ResourcesService``` class in [services/ResourcesService.ts](https://github.com/IsraelHikingMap/Site/blob/master/IsrealHiking.Web/wwwroot/services/ResourcesService.ts). Try adding it to the closest related group.    
For example:
    ```javascript
    public about: string;
    ```

2. Add an assignment of text to the new variable in the ```setLanguage``` method in [services/ResourcesService.ts](https://github.com/IsraelHikingMap/Site/blob/master/IsrealHiking.Web/wwwroot/services/ResourcesService.ts). Use ```gettextCatalog``` with a representative English text to get the language-dependent value for this variable.    
For example:
    ```javascript
    this.about = this.gettextCatalog.getString("About");
    ```

3. Use this variable rather than the text itself in the code.   
For example, using angular in an HTML file:
    ```html
    {{resources.about}}
    ```
    or in TypeScript:
    ```javascript
    toastr.error($scope.resources.unableToLoadFromFile);
    ````
### Uploading texts for translation to Zanata

1. Open Visual Studio's Task Runner Explorer (Ctrl+Alt+Bkspce), right-click "extract_to_pot" Gulp task and choose _Run_ in order to update the [IsrealHiking.Web/wwwroot/translations/IsraelHiking.pot](https://github.com/IsraelHikingMap/Site/blob/master/IsrealHiking.Web/wwwroot/translations/IsraelHiking.pot) file:

    <img width="157" src="https://cloud.githubusercontent.com/assets/1304610/22791243/60a9abea-eef1-11e6-93ec-d51fb564e6bc.png">

2. Go to the [project Setting page on Zanata](https://translate.zanata.org/iteration/view/IsraelHiking/Main/settings/documents), login if needed, open the "Documents" list,

    <img width="581" src="https://cloud.githubusercontent.com/assets/1304610/22400398/25ddbcba-e5bc-11e6-83f3-a5370ddbf0eb.png">

3. Add the updated ```IsraelHiking.Web\translations\IsraelHiking.pot``` file,

    <img width="321" src="https://cloud.githubusercontent.com/assets/1304610/22791418/f857aaf0-eef1-11e6-8d96-4f985b97e817.png">

    and upload it.

    <img width="320" src="https://cloud.githubusercontent.com/assets/1304610/22791708/fb780c92-eef2-11e6-9ee2-ae26f894987e.png">

4. The new texts can now be translated using Zanata UI. You may want to select the _Incomplete_ checkbox to view just that texts that were not translated yet.

### Translating and updating texts on Zanata

1. Go to the [Languages list on Zanata](https://translate.zanata.org/iteration/view/IsraelHiking/Main/documents?docId=IsraelHiking)

2. Select the language you want to update and login, if needed.

3. Select the `IsraelHiking` document.

4. For untranslated text mark the "Incomplete" checkbox, or use the search box to find the text to be translated.

5. Type the translated text and save it with Ctrl-Enter.

### Downloading translated texts from Zanata

1. Go to Zanata's _Main_ page and select _Languages_ and download the.po file of each language to the ```IsrealHiking.Web\translations``` folder.

    <img width="554" src="https://cloud.githubusercontent.com/assets/1304610/22792691/437e10a6-eef6-11e6-8168-909ce1d9bd4b.png">

    Save the English translation to ```en-US.po``` and the Hebrew translation to ```he.po```.

9. Run "compile_translations" Gulp task which will create new ```en-US.json``` and ```he.json``` files.

    <img width="157" src="https://cloud.githubusercontent.com/assets/1304610/22793227/e54f6c4e-eef7-11e6-8354-0e8b6097630b.png">

10. Commit these files to Github and/or upload them to the site.