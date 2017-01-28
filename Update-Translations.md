All text that appears on the screen must not be hard coded in order to able its translation.

The following steps are needed for every new text:

1. Add a new variable to the ```ResourcesService``` class in [services/ResourcesService.ts](https://github.com/IsraelHikingMap/Site/blob/master/IsrealHiking.Web/services/ResourcesService.ts). Try adding it to the closest related group.    
For example:
  ```javascript
  public about: string;
  ```

2. Add an assignment of text to the new variable in the ```setLanguage``` method in [services/ResourcesService.ts](https://github.com/IsraelHikingMap/Site/blob/master/IsrealHiking.Web/services/ResourcesService.ts). Use ```gettextCatalog``` with a representative English text to get the language-dependent value for this variable.    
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

4. Open Visual Studio's Task Runner Explorer (Ctrl+Alt+Bkspce) and run the "extract_to_pot" Gulp task in order to update the [IsrealHiking.Web/translations/IsraelHiking.pot](https://github.com/IsraelHikingMap/Site/blob/master/IsrealHiking.Web/translations/IsraelHiking.pot) file.

5. Go to the [project Setting page on Zanata](https://translate.zanata.org/iteration/view/IsraelHiking/Main/settings/documents), login if needed, open the "Documents" list, and upload the updated [IsrealHiking.Web/translations/IsraelHiking.pot](https://github.com/IsraelHikingMap/Site/blob/master/IsrealHiking.Web/translations/IsraelHiking.pot) file:  
<img width="581" alt="2017-01-29 00_43_38-zanata_ version - israelhiking_main" src="https://cloud.githubusercontent.com/assets/1304610/22400398/25ddbcba-e5bc-11e6-83f3-a5370ddbf0eb.png">

6. Translate using Zanata UI and download the .po file to the same translations folder with the relevant language as the file name (i.e. en-US.po for English and he.po as Hebrew).

7. Run "compile_translations" Gulp task which will create a counter .json file for .po files. upload these files to the site and/or to github.
