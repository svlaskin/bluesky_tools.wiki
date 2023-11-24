# GEOFENCE Plugin integration of EnvImport

The GEOFENCE plugin implements the standard geofence class in BlueSky. In this quick tutorial, we will see how to import building geofences for a certain area.

Firstly, open a BlueSky GUI window. In the stack console, import the GEOFENCE plugin, like so:
`plugin load geofence`

Now, we need to decide on what out cutoff height for buildings is - let us take 50 meters. Our city is Amsterdam. Now, type the following:
The stack command to call EnvImport and import geofences is structured like 
`IMPORTGEOFENCES cutoff_height, city_bounds`

so we type

`IMPORTGEOFENCES 50, Amsterdam`

In out Python console, we should see the following:

`City name specified is amsterdam`

`Corrected to Amsterdam for Overpass`

`<Response [200]>`

`52.2781742`

`50.0`

`('52.2781742', '4.7287563', '52.4310638', '5.0791622'`

whereas in the BlueSky stack, the output looks like 

`Created geofence GEOF40`

`Created geofence GEOF41`

`...`


