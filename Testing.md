1. 125 strong street, Amherst MA  -\&gt;  401 East Pleasant St, Amherst MA
2. 92 Highview street, Westwood MA -\&gt; 1457 High Street, Westwood MA
3. 289 Triangle street, Amherst MA -\&gt; 758 North Pleasant Street, Amherst MA
4. 440 Pine street, Amherst MA -\&gt; 24 Pine street, Amherst MA
5. 266 Federal street, Belchertown MA -\&gt; 205 Jabish Street, Belchertown MA
6. 401 East Pleasant St, Amherst MA -\&gt; 125 strong street, Amherst MA
7. 1457 High Street, Westwood MA -\&gt; 92 Highview street, Westwood MA
8. 758 North Pleasant Street, Amherst MA -\&gt; 289 Triangle street, Amherst MA
9. 24 Pine street, Amherst MA -\&gt; 440 Pine street, Amherst MA
10. 205 Jabish Street, Belchertown MA -\&gt; 266 Federal street, Belchertown MA



Steps to testing:

1. Input start and end location into our web app and select the shortest path route
2. Input start and end location into [https://bikeroll.net/](https://bikeroll.net/)
3. On bikeroll, right click to add midpoints until the route matches the route from our web app
4. Open the elevation graph on our web app
5. Compare elevation graphs and save the elevation gain number
6. Repeat for minimum elevation gain and for maximum elevation

Make sure the following things are true during the process

- The route is displayed on the map
- The directions match the route
- Elevation graph matches the bikeroll elevation graph
- Min-elevation&#39;s elevation gain \&lt;= shortest path&#39;s elevation gain \&lt;= Max-elevation&#39;s elevation gain