# Report of the GIS Laboratory

## Introduction
 
During the autumn semester 2015 our group consisting of three members (Jérôme Leibacher, Ken Tsay & Shuang Wu) take part in the course GIS Laboratory. During this course, an Android App is developed. The app should use geospatial data provided by the opendata Zurich project. The goal of this course is to learn basic Android programming and get used to geospatial data and how they can be integrated into a mobile app. After an introduction of the assistants, most of the time was used to plan and develop the app. A milestone presentation was given in the 6th week of the semester and the final result was presented in the last week of the semester.
 

## Requirements
* The app should fulfill the following requirements:
* meaningful integration of >= 4 datasets
* Sound user interface
* Map functionality (e.g. Open Street Map)
* User Location Tracking
* Routing

## Design & Tasks
In the first two weeks of the semester, a first project analysis is made. We discuss the needs of our apps and possible challenges we have to handle. We decide to implement an app for cyclists. In our app, different route should be accessible and a routing service should be available. According to the requirements, we include the layer “Übersichtsplan” as a base map, the rental stations and its real-time information and the routing service. On an additional page, the maximal length and the maximum elevation gain can be set and the resulting routes are displayed. Thereby it will be possible to find the routes to the user’s demands.
We developed first doodles of our app and set everything together on [Mockup](https://popapp.in/w/projects/560d4312afde789108c11025/mockups/560e490fd9ebc955166d803c). Also, a first draft for the logo was done and after a short evaluation a final logo was created. It can be seen below.
 

## Implementation
This chapter describes the implementation steps and the confronted problems and how they are solved.
### GitHub
For developing our app as a team, we decide to use the portal GitHub. We can work on the same code simultaneously and efficient working is possible. After a few starting difficulties, it is possible for us to share and merge code together to the current code and can be requested by all members for debugging. For a fast and efficient development, this portal helps a lot! We decide to set up an app template together and everyone can work on its own module. The modular structure makes it possible to test the app for each member of the group independently up to a certain step. Later the modules are set combined to one big app.
 
### Android Studio
For developing the app, we use Android studio of Google. This software development kit (SDK) can be downloaded for free and allows programming and debugging Android apps for smartphone, tablets, watches, etc.
The starting page
We decide to keep the starting page as simple as possible. Four big buttons are present to select a predefined set of bike-routes. A selection of “easy”, “mountain”, “distant” or “random” can be done. From the upper left button, a sidebar can be opened to navigate to the filter page, the user-defined favorites or back to the starting page.
The Python Query for bikemap.net
Unfortunately, a database for bike routes in the canton of Zurich is not available by opendata Zurich. So we search for another source and have found a huge variety of routes on bikemap.net. Querying the database itself is not possible, so we write a script to query all routes which contain the tag “Zurich”. Name, URL of the thumbnail, distance, elevation gain and URL of the KML data is stored in the database for each route. Later, this database is introduced into the app and shown in the listing page. For each route, the name, the distance, the elevation and the thumbnail is shown. When clicking the route in the listing, the KML is downloaded and displayed on the map.

### The Google Maps API
As we have to work with geospatial data, a development environment should be used. We decide to use the Google Maps API. It is well documented and a lot of sample code is presented in the reference manual and can be adapted to our needs. Also, an import and display of geospatial data is easy to implement. It is the most commonly used API for maps in the Android market and is well established. A nice tutorial is given on the Google Maps API website to set up an initial map. After registration with the Gmail-account, a development key can be requested. This key has to be written in the manifest file of the code to use the app. Please consider requesting your own key and insert it into the manifest before running our app.
 
### The base map layer “Übersichtsplan”
For a detailed view of the city of Zurich, we download an overlay within the app and put it over the simple Google map. We query the map through a WMS (Web Map Service) of the opendata Zurich portal and display the returned image. For several reasons, an asynchronous thread had to be implemented to avoid freezing the GUI (its thread respectively). We use the library AsyncTask, which is integrated in Android, to do so. The screen corners of the phone are transformed into WGS84 latitude and longitude and used to query the WMS. The bounding box for the WMS is prepared on the fly and inserted into the request URL. A camera change listener is implemented to request a new map overlay if the map is panned. After 3 overlays are loaded, the oldest one is deleted due to memory-efficiency.
During the semester we decide to change the layer to the Stadtplan instead of the Übersichtsplan.
 
### The rental stations & real-time information (“Züri rollt”)
We are using the volley library to download the geojson of the rental stations. The are displayed with little markers on the map. With the gained real-time information downloaded on opening the app, one can click the marker and see the available bikes. Due to winter time, several stations are closed and do not provide information during the development phase. The ones which are operating show feasible information. We assume, that all stations would provide information if operating.

Since one of the datasets doesn't have unique keys for the rental stations, we have to match the data by checking the coordinate values. Another problem is that the location of "Züri rollt Bürkliplatz" and "Züri rollt HB Süd" are inconsistent in 2 datasets (Probably because the stations have moved but the dataset is not updated).
 

### The routing service
A routing between two points can be requested via an ArcGIS Server. This server is also part of the opendata Zurich initiative. As we have to query this service with Swiss coordinates (CH1903/LV03), we have to transform the coordinates from WGS84 to CH1903/LV03 and vice versa. The conversion library can be downloaded at the website of SwissTopo (Swiss Federal Office of Topography). The received information are in WGS84 coordinates, so no further conversion is needed. XXX.
 
### Alpha-Testing
During the development phase in this semester, the new code was tested and debugged on the fly. The app is successively tested on two physical phones (Sony XPeria Z3 Compact and Google Nexus 4 XXX.) and with the emulator in Android Studio.
 
### Beta-Testing
Due to time-shortness, we are not able to handout the app to our colleagues for a beta-test. Further testing and debugging is planned before publishing our app on the opendata Zurich portal (publishing on Google Play Store is also preferred).
 
## Final Result
Our app fulfills the minimal requirements of the course and is thereby finished. It contains the following functionalities:
* Pre-defined selection of bike-routes
* User-defined selection depending on length and elevation gain
* Adding/Removing routes as personal favorites
* Base map overlay in the city of Zurich
* Rental stations of “Züri rollt” and the availability of rental bikes (real-time information
* Routing service to the route or to the next rental station
 
 