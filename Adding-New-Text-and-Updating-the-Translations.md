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

Important Note: Make sure you have a secrets.json file that contains the following fields (See the [readme](https://github.com/IsraelHikingMap/Site/blob/main/README.md#setting-up-the-project-for-site-development-to-setup-ios-and-android-follow-the-cordova-guide) on how to find/open the file):
```
{
        ...
	"zanataUserName": "your-zanata-user-name",
	"zanataApiKey": "api-key-from-zanata"
}
```

1. Open command prompt and change to the `IsraelHiking.Web` folder. 

2. Run `npm install` 

3. Run `npm run upload` to extract the required translations and upload an updated pot file to the [IsraelHiking Zanata project](https://translate.zanata.org/iteration/view/IsraelHiking/Main/documents?docId=IsraelHiking).

4. After a successful upload, your browser will show two new tabs containing the untranslated words in Hebrew and English.

5. Translate the remaining phrases in both languages and save each one with Ctrl-Enter. 

6. You may also improve the existing translations by clearing the "Incomplete" checkbox. Specific phrases can be found using the search box.

7. When translation is complete type `npm run download` - this will download the needed files and convert them to JSON.

8. Commit the translation files to Github (`IsraelHiking.pot`, `he.json`, and `en-US.json` in teh `IsraelHiking.Web\sources\translations` folder).

### Manually uploading a pot file to Zanata

This is mainly for documentation or in case the upload of the pot file fails for some reason. It shouldn't be done when everything is working as expected.

1. Go to the [project Setting page on Zanata](https://translate.zanata.org/iteration/view/IsraelHiking/Main/settings/documents), login if needed, open the "Documents" list,

    <img width="581" src="https://cloud.githubusercontent.com/assets/1304610/22400398/25ddbcba-e5bc-11e6-83f3-a5370ddbf0eb.png">

2. Add the updated ```IsraelHiking.Web\translations\IsraelHiking.pot``` file,

    <img width="321" src="https://cloud.githubusercontent.com/assets/1304610/22791418/f857aaf0-eef1-11e6-8d96-4f985b97e817.png">

    and upload it.

    <img width="320" src="https://cloud.githubusercontent.com/assets/1304610/22791708/fb780c92-eef2-11e6-9ee2-ae26f894987e.png">

3. The new texts can now be translated using Zanata UI. You may want to select the _Incomplete_ checkbox to view just that texts that were not translated yet.

4. Follow the instructions above to complete the translation and updates.

