The [setup instructions](/IsraelHikingMap/Site/blob/master/README.md#setting-up-the-project-for-development) are enabling the build of the project and some debugging. Full debugging of the site requires additional settings.

For easy nesting of file in Visual Studio follow the changes describe in the [following comment](https://github.com/aspnet/Tooling/issues/889#issuecomment-326766217).

## Contents

* [Map Tiles](#map-tiles)
  * [External Tiles](#external-tiles)
  * [Local Tiles](#local-tiles)
* [Graphhopper and Elastic Search](#graphhopper-and-elastic-search)
* [Angular web UI](#angular)
* [Tests](#tests)
## Map Tiles
The tiles are external to this repository. Therefore, without additional setup, only Google Earth imagery can be seen. If needed, the Hiking and Biking tiles can be setup using external or local sources.

### External Tiles
External map sources added as new layers, just as done by users of the site. For example:

| Map Source     | Tiles Address                                                          |
|----------------|------------------------------------------------------------------------|
| Hebrew Hiking  | `https://IsraelHiking.osm.org.il/Hebrew/Tiles/{z}/{x}/{y}.png`         |
| Hebrew MTB     | `https://IsraelHiking.osm.org.il/Hebrew/mtbTiles/{z}/{x}/{y}.png`      |
| English Hiking | `https://IsraelHiking.osm.org.il/English/Tiles/{z}/{x}/{y}.png`        |
| English MTB    | `https://IsraelHiking.osm.org.il/English/mtbTiles/{z}/{x}/{y}.png`     |
| Marked Trails  | `https://IsraelHiking.osm.org.il/English/OverlayTiles/{z}/{x}/{y}.png` |

![](https://user-images.githubusercontent.com/3269297/28435878-803fa344-6d9d-11e7-8f1a-23058fedc228.png)

*Note:* Some features of the site, such as changing the map language, are not available when using external tile sources.

### Local Tiles
Local tiles take about 35Gb of disk space! They are expected at `IsrealHiking.Web\wwwroot\Hebrew`, `IsrealHiking.Web\wwwroot\English`, and `IsrealHiking.Web\wwwroot\OverlayTiles`. 

If the tiles exist in some other location, such as the `Map` project, it is advised to create a symbolic link to the existing location, rather than a physical copy. For example if `Site` and `Map` repositories are located under the same parent folder:

    cd IsrealHiking.Web
    mklink /D Hebrew ..\..\Map\Hebrew
    mklink /D English ..\..\Map\English
    mklink /D OverlayTiles ..\..\Map\Hebrew\OverlayTiles

An alternative way to create the symbolic links is the excellent [Link Shell Extension](http://schinagl.priv.at/nt/hardlinkshellext/hardlinkshellext.html) for Windows' File Explorer. It allows you to pick a directory and drop it as a symbolic link, just like copy-paste.

![](http://schinagl.priv.at/nt/hardlinkshellext/picklinksource.png)

![](http://schinagl.priv.at/nt/hardlinkshellext/submenue.png)

The extension also supports Hardlinks, Junctions, Volume Mountpoints, and several ways of using them for copying directory trees.

## Graphhopper and Elastic Search

* Open Visual Studio
* Open `IsraelHiking.sln`. You may use _File &rarr; Recent Projects and Solutions_
* In Package Manager Console (at the bottom pane)
  * Type the following commands at the `PM>` prompt to start the search and routing servers. Alternatively, you may set them as a service
  ```
  cd IsraelHiking.Web\bin\Debug\netcoreapp2.0
  Start-Process -WindowStyle Minimized ElasticSearch\bin\Elasticsearch.bat
  Start-Process -WindowStyle Minimized GraphHopper\GraphHopper.cmd
  ```
## Angular

In order to regenerate the client code on every change use the following command inside `IsraelHiking.Web` folder:
`npm run-script build -- -w`
This will keep the `wwwroot` typescript transpiled files up-to-date so you can change the code and instantly see the changes.
Do not run it inside Visual Studio as package manager can't stop this process and the terminal will become unusable.

## OSM data update

* Press F5 to start the server. A browser window will be opened for you
* Surf to `localhost:<port>/swagger/` and you should be presented with the API of the site
  * Expand the POST under Update
  * Select the relevant configuration and click try it out!
  * An error will be returned after a while but this is due to timeout, the update of the database will be running for about 20 minutes
  * Once completed (can be seen in the logs under `IsraelHiking.Web\Debug\...\Logs\Site-<date>`) the server is ready!

## Tests

* To run UI tests use `npm run-script test` in `IsraelHiking.Web` folder
* To run server tests use Visual Studio's Test Explorer window.

