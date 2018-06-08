# Welcome to the ConnorPanel wiki!

In this wiki I will explain all the points that the web has, all classes, files, etc. that i'm adding, even the structure of the BBDD.

I'll try to explain all the points, methods, params, args that the code contains for your.

## External Libraries
### MapBoxGL
The main page of the site is a map on the background for displaying data on that map. This map os using MapBox Libraries for showing the markers, for LonLat the objects, for projecting and unprojecting those LonLat to Pixels and vice versa.

**HTML**

`<script src="https://api.mapbox.com/mapbox.js/v3.1.1/mapbox.js"></script>`

`
var map = new mapboxgl.Map({
     container: 'map',
     style: CONF.mapa.mapbox.style,
     center: start,
     zoom: 5
});
`

The **'map'** name described in **'container'** inside the instance of the MapBox is the **id of the map's div** on the HTML.

`
> <body>
> 	<div id='map'></div>
> </body>
`

**HTML**

`
var map = new mapboxgl.Map({
     container: 'map',
     style: CONF.mapa.mapbox.style,
     center: start,
     zoom: 5
});
`

### jQuery
