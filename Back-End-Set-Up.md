## OSRM
To host the back end routing we used a wrapper to OSM called Open Source Routing Machine : https://github.com/Project-OSRM/osrm-backend
This came with built in algorithms, but the edge weights needed to be rewritten to account for elevation.

## Elevation Data
First we needed to get the elevation data for each edge. This was done using the tool OSRM slope: https://github.com/perliedman/osm-slope. It requires the Open Street Map data and a folder of HGT files that contain elevation data for the OSM map. The OSM data was found using the website, http://www.geofabrik.de/data/download.html and the HGT files were found using the website, http://viewfinderpanoramas.org/Coverage%20map%20viewfinderpanoramas_org3.htm . We restricted the data to just Massachusetts because of low server specs for the host server. After running the OSRM slope script on the data, a JSON file is created that contains a dictionary. The keys are OSM way id's and the value is a list of various elevation related values including elevation gain. 

## Lua Profiles
Next the data needs to be used to rewrite the edge weights for each way. OSRM uses a pre-processing step that uses Lua scripts called profiles to determine the edge weights. https://github.com/Project-OSRM/osrm-backend/blob/master/docs/profiles.md . The scripts used are in the profile folder in the git repo. Both of these were modified versions of the deafult car.lua profile. The modified scripts were made with help from this guide http://www.liedman.net/2015/04/13/add-elevation-data-to-osrm/ . 

## Edge Weights
For min-elevation.lua the edge weights were rewritten to be the elevation gain over the way. For max-elevation.lua the edge weights was ((1/eg)^3) * 1000000000 where eg is the elevation gain over the way. This weight is first the inverse of the elevation to make higher elevation gain routes cost less. This ended up being not enough and the path was often just the shortest route anyway. To fix this the number was cubed to increase the benifits of taking high elevation ways. Lastly the number had to be multiplied by a big number to remove the decimal points. OSRM only works up to a few decimal points so whole numbers are better. 

## Preprocessing
Once the scripts were made, the OSRM preprocessing steps had to be run on them. To get OSRM back end running locally we followed this guide: https://github.com/Project-OSRM/osrm-backend/wiki/Building-OSRM . Next to preprocess we followed the guide https://github.com/Project-OSRM/osrm-backend/wiki/Running-OSRM . There is a choice of algorithms to use, but MLD (Multi-Level Dijkstra) provides the most functionality. Running the pre-processing for each profile creates many files needed to running the routing service. These 