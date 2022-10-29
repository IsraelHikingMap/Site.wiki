The [setup instructions](https://github.com/IsraelHikingMap/Site/blob/main/README.md#setting-up-the-project-for-site-development-to-setup-ios-and-android-follow-the-cordova-guide) are enabling the build of the project and some debugging. Full debugging of the site requires additional settings.

For easy nesting of file in Visual Studio follow the changes describe in the [following comment](https://github.com/aspnet/Tooling/issues/889#issuecomment-326766217).

## Contents

* [Graphhopper and Elastic Search](#graphhopper-and-elastic-search)
* [Angular web UI](#angular)
* [Tests](#tests)

## Graphhopper and Elastic Search
* Open powershell or any command prompt in the root folder - this will make sure the following services are always up and running, even after restart.
* Run `gh-update.ps1` to create a routing database
* Run `docker-compose up -d graphhopper`
* Run `docker-compose up -d elasticsearch`

## Angular
In order to regenerate the client code on every change use the following command inside `IsraelHiking.Web` folder:
`npm run build:watch`
This will keep the `wwwroot` typescript transpiled files up-to-date so you can change the code and instantly see the changes.
You can run it inside Visual Studio using the NPM Task Runner extension.

## OSM data update

* Press F5 to start the server. A browser window will be opened for you
* Surf to `localhost:<port>/swagger/` and you should be presented with the API of the site
  * Expand the POST under Update
  * Select the relevant configuration and click try it out!
  * The update of the database will be running for about 20 minutes and can be seen in the logs (can be seen in the logs under `IsraelHiking.Web\Debug\...\Logs\Site-<date>`)
  * Once completed the server is ready!

## Tests

* To run UI tests use `npm run test` in `IsraelHiking.Web` folder
* To run server tests use Visual Studio's Test Explorer window.

