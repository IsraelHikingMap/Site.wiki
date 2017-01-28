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

4. Open Visual Studio's Task Runner Explorer (Ctrl+Alt+Bkspce) and run the Gulp task called: "extract_to_pot", this will update the .pot file in the translations folder under the ```IsraelHiking.Web``` project.

5. Upload the updated .pot file to [Zanata](https://translate.zanata.org/iteration/view/IsraelHiking/Main)

6. Translate using Zanata UI and download the .po file to the same translations folder with the relevant language as the file name (i.e. en-US.po for English and he.po as Hebrew).

7. Run "compile_translations" Gulp task which will create a counter .json file for .po files. upload these files to the site and/or to github.
