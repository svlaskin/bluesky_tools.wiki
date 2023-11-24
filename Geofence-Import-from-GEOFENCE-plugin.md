# GEOFENCE Plugin integration of EnvImport

The GEOFENCE plugin implements the standard geofence class in BlueSky. In this quick tutorial, we will see how to import building geofences for a certain area.

## Loading GEOFENCE plugin, and syntax
Firstly, open a BlueSky GUI window. In the stack console, import the GEOFENCE plugin, like so:
`plugin load geofence`

Now, we need to decide on what out cutoff height for buildings is - let us take 50 meters. Our city is Amsterdam. Now, type the following:
The stack command to call EnvImport and import geofences is structured like 
`IMPORTGEOFENCES cutoff_height, city_bounds` where city_bounds is either the city name or a bounding box in the form Lat_min Lon_min Lat_max Lon_max.

## Importing Amsterdam building geofences
Now, let us import the relevant geofences for Amsterdam. Begin by typing the following into stack:

`IMPORTGEOFENCES 50, Amsterdam`

In out Python console, we should see the following:

`City name specified is amsterdam`

`Corrected to Amsterdam for Overpass`\
`<Response [200]>`\
`52.2781742`\
`50.0`\
`('52.2781742', '4.7287563', '52.4310638', '5.0791622'`\

whereas in the BlueSky stack, the output looks like 

`Created geofence GEOF40`\
`Created geofence GEOF41`\
`...`

Now, type `drawgeofence` into stack to visualize the geofences that have been loaded.
The will look as follows:

![image](https://github.com/svlaskin/bluesky_tools/assets/36501119/457235f8-a3c6-46be-8859-882622f42d9c)
![image](https://github.com/svlaskin/bluesky_tools/assets/36501119/0f62f3b5-c567-401b-83ab-933849451750)
![image](https://github.com/svlaskin/bluesky_tools/assets/36501119/c12eaeb0-a7c2-4747-93a2-f17000a80490)

To implement this in a plugin yourself, and use the Overpass API within BlueSky to import hospital locations and addresses for parcel delivery, refer to the Jupyter notebook for EnvImport that explains the data structure




