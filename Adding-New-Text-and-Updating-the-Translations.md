### Adding new text to the site
In order to enable translation of the site to different languages, text that appears on the screen should never be hard coded.

The following steps are required for every new text:

1. Add a new variable to the `ResourcesService` class in `IsraelHiking.Web\sources\application\services\resources.service.ts`. Try adding it to the closest related group.    
For example:
    ```javascript
    public about: string;
    ```

2. Add an assignment of text to the new variable in the `setLanguage` method in `ResourcesService`. Use `gettextCatalog` with a representative English text to get the language-dependent value for this variable.    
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
    toastService.error(this.resources.about);
    ````
### Translate in Zanata

Important Note: Make sure you have a secrets.json file that contains the following fields (See the [readme](https://github.com/IsraelHikingMap/Site#setting-up-the-project-for-development) on how to find/open the file):
```
{
        ...
	"zanataUserName": "your-zanata-user-name",
	"zanataApiKey": "api-key-from-zanata"
}
```

1. Open Visual Studio's Package Manager and type `npm run 1-upload` - this will extract the translations, upload a pot file and open the browser in the zanata project address. Note: make sure to run `npm install prior to this run` and make sure you are in the `IsraelHiking.Web` folder.

2. When translation is complete type `npm run 2-download` - this will download the needed files and convert them to JSON.

3. Commit these files to Github (.pot, .json) and/or upload them to the site.

## ONLY IN CASE OF FAILURE

### Translate in Zanata

1. Go to the [project Setting page on Zanata](https://translate.zanata.org/iteration/view/IsraelHiking/Main/settings/documents), login if needed, open the "Documents" list,

    <img width="581" src="https://cloud.githubusercontent.com/assets/1304610/22400398/25ddbcba-e5bc-11e6-83f3-a5370ddbf0eb.png">

2. Add the updated ```IsraelHiking.Web\translations\IsraelHiking.pot``` file,

    <img width="321" src="https://cloud.githubusercontent.com/assets/1304610/22791418/f857aaf0-eef1-11e6-8d96-4f985b97e817.png">

    and upload it.

    <img width="320" src="https://cloud.githubusercontent.com/assets/1304610/22791708/fb780c92-eef2-11e6-9ee2-ae26f894987e.png">

3. The new texts can now be translated using Zanata UI. You may want to select the _Incomplete_ checkbox to view just that texts that were not translated yet.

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