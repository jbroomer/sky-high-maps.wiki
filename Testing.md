125 strong street, Amherst MA  ->  401 East Pleasant St, Amherst MA
92 Highview street, Westwood MA -> 1457 High Street, Westwood MA
289 Triangle street, Amherst MA -> 758 North Pleasant Street, Amherst MA
440 Pine street, Amherst MA -> 24 Pine street, Amherst MA
266 Federal street, Belchertown MA -> 205 Jabish Street, Belchertown MA
401 East Pleasant St, Amherst MA -> 125 strong street, Amherst MA
1457 High Street, Westwood MA -> 92 Highview street, Westwood MA
758 North Pleasant Street, Amherst MA -> 289 Triangle street, Amherst MA
24 Pine street, Amherst MA -> 440 Pine street, Amherst MA
205 Jabish Street, Belchertown MA -> 266 Federal street, Belchertown MA


Steps to testing:

Input start and end location into our web app and select the shortest path route
Input start and end location into https://bikeroll.net/
On bikeroll, right click to add midpoints until the route matches the route from our web app
Open the elevation graph on our web app
Compare elevation graphs and save the elevation gain number
Repeat for minimum elevation gain and for maximum elevation

Make sure the following things are true during the process
The route is displayed on the map
The directions match the route
Elevation graph matches the bikeroll elevation graph
Min-elevation’s elevation gain <= shortest path’s elevation gain <= Max-elevation’s elevation gain
