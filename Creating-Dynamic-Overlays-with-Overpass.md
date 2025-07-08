Israel Hiking Map allows defining custom layers with data provided by an Overpass query. The layer is defined using a URL to [Maplibre Style](https://maplibre.org/maplibre-style-spec/) JSON file.

Here is one way to create such a layer

### Create an overpass query using [Overpass Turbo](https://overpass-turbo.eu) and get a permanent link for it
  
  ![image](https://github.com/user-attachments/assets/e1ae0f95-df28-45c6-8735-43ffc87a0378)

### Copy the `/s/...` part of the produced link
  
  ![image](https://github.com/user-attachments/assets/dcaf828c-585e-4428-a78c-668a19de611a)   

### Open [GitHub Gist](https://gist.github.com/), login or create a new account, and create a new gist for the `.json` style file
For example:
~~~json
{
  "version": 8,
  "name": "Overpass-overlay-example",
  "sources": {
    "overpass-points": {
      "type": "geojson",
      "data": "overpass://s/27rG"
    }
  },
  "layers": [
    {
      "id": "overpass-point",
      "type": "circle",
      "metadata": {"IHM:overlay": true},
      "source": "overpass-points",
      "paint": {
        "circle-radius": 10,
        "circle-color": "#f22",
        "circle-stroke-width": 2,
        "circle-opacity": 0.3,
        "circle-stroke-color": "#d0f",
        "circle-stroke-opacity": 0.7
      }
    }
  ]
}
~~~

- Modify the layer style as you see fit
- Save the gist

### Create an overlay and save it
- Copy the link of the "Raw" button
- Create a new overlay in Israel Hiking Map
- Paste the link in the "Address" field
- Save the new overlay
- Create a new share for the map to save this layer in the cloud and potentially share with others

## Notes:
- Do not use [Overpass-Turbo shortcuts](https://wiki.openstreetmap.org/wiki/Overpass_turbo/Extended_Overpass_Turbo_Queries) such as `{{bbox}}`.
- There is a new "Raw" link for every version of the gist. Don't forget to update the link in the overlay definition and update the cloud share after any change to the gist.
- The overpass query is run once every time the overlay becomes visible.