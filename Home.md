# Back End set Up

To host the back end routing we used a wrapper to OSM called Open Source Routing Machine : https://github.com/Project-OSRM/osrm-backend
This came with built in algorithms, but the edge weights needed to be rewritten to account for elevation.

First we needed to get the elevation data for each edge. This was done using the tool OSRM slope: https://github.com/perliedman/osm-slope. It requires the Open Street Map data and a folder of HGT files that contain elevation data for the OSM map. The OSM data was found using the website, http://www.geofabrik.de/data/download.html and the HGT files were found using the website, http://viewfinderpanoramas.org/Coverage%20map%20viewfinderpanoramas_org3.htm . We restricted the data to just Massachusetts because of low server specs for the host server. After running the OSRM slope script, a JSON file is created that contains a dictionary. The keys are OSM way id's and the value is a list of various elevation related values including elevation gain. 

Next the data needs to be used to rewrite the edge weights for each way. OSRM uses a pre-processing step that uses Lua scripts called profiles to determine the edge weights. https://github.com/Project-OSRM/osrm-backend/blob/master/docs/profiles.md . 