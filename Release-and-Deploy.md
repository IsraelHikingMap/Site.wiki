In order to create a release version the following steps are required:
1. Create a local git tag - this can be done with visual studio in the following screen:
![](https://user-images.githubusercontent.com/3269297/42418803-9c8c2ce2-82b0-11e8-89c9-f1c463783ccd.png)
2. Push the tag to remote repository (Push all button)
3. An Appveyor build will start and publish the artifacts to a draft in GitHub
4. Edit the draft to contain all the issues resolved in this release

In order to deploy the artifacts to the production server:
1. Go to the server and run `deploy.ps1` as administrator from base site folder