Every work that appears on the screen should not be hard coded in order to be able to supply translation.
So the following steps are needed for every new word:

1. Add a variable to ```ResourcesService``` class, try adding it to the closest related group.

2. Use ```gettextCatalog``` to get the relevant string for this variable (see other variables in this class).  

3. Use this variable in the code (usually the HTML file) with angular: ```{{resources.newWord}}```

4. With Visual Studio's task runner use the Gulp task called: "extract_to_pot", this will update the .pot file in the translations folder under the ```IsraelHiking.Web``` project.

5. Upload the updated .pot file to [Zanata](https://translate.zanata.org/iteration/view/IsraelHiking/Main)

6. Translate using Zanata UI and download the .po file to the same translations folder with the relevant language as the file name (i.e. en-US.po for English and he.po as Hebrew).

7. Run "compile_translations" Gulp task which will create a counter .json file for .po files. upload these files to the site and/or to github.
