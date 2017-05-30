
**TEAM 3 - IDENTIFICATION OF LOCAL POINTS OF INTEREST**

***
**1. BOUNDARIES OF MICROSERVICE:**
  1. The current application is represented by three microservices, each of them having a specific functionality:
     The first microservice concerns the part of returning the points of interest in a certain area, defined by longitude and latitude. The response is formatted as a Json and it contains further information about the POIs (availability, contact, address). The user can choose to view only a specific POI, by adding the id of the POI to the URL.
     The second microservice concerns the part of maps rendering. This returns a html, which can be seen as a map, containing all the POIs from a specific area (defined by longitude and latitude). A user can see on the map further information about a particular POI, by pointing to it. 
     The third microservice concerns the part of transportation. The result is a Json containing a list of taxis and other transportation vehicles, defined on a particular longitude and latitude.  
     A dispatcher redirects the request of the user to the needed microservice, offering both independence and consistency to the three microservices. 

  2. This application will be integrated with the whole project by including the dispatcher containing the collection of microservices.
  
![ARCHITECTURE DIAGRAM](https://github.com/mihaivasilache/IP---Google-API/blob/master/ARCHITECTURE%20OF%20APPLICATION.png?raw=true)
   
  3. The impacting limit of the API will be the geographic location for which the data is collected, the location being the one requested by the user. It can be chosen from any part of the world.

***
**2. FINDING THE CLIENT:**
  1. The user of this API is any developer that needs a convenient way of retrieving information about some particular points of interest from any part of the world. 

  2. The directly affected persons will be the users of the application, by being provided with a practical way of retrieving data. By integrating this microservice in an application, further information is provided to the user, making it more convenient and simple for usage.

  3. For any clarifications, the users can send reports to the developers and also provide feedback for further improvement of the API.

***
**3. INTEGRATING THE MODULE:**
  1. This module is part of a 4-module integrated API and it provides information gathered throughout Google Maps API and Google Places API, in order to provide useful data to the client, which can further be filtered.
  2. Possible issues encountered:
     * The impossibility of retrieving data because of temporarily unavailable sources;
     * The ambiguity of client's requirements, in case useful feedback and metrics are not accurately provided;
     * Limited number of maps provided in a particular amount of time by Google Maps API;
     * The possibility of too much data retrieved that cannot be stored in memory;
  3. Overcoming the issues:
     With a view to fulfilling the requirements of the client, the communication is elementary during the development process. Considering that, meetings and discussions with the client will be scheduled periodically, during which there will be provided use cases and data flow diagrams as well as documentation. This will provide developers with the flexibility of doing the necessary changes according to the client updates. 

***
**4. CONSISTENCY CHECKING:**
  1. Short description:
     The information provided by our microservices are reliant on APIs owned by Google, which have a small response time and are highly reliable.  
  2. Service data retrieval:
     The request of the user is redirected to the right microservice. There is sent a particular request to one of the Google API's and the response is Json formatted. This ensures the service to always return a valid response.

***
**5. REQUIREMENTS ENGINEERING USE CASES:**

**3. USE CASES:**	
   
  1. As a user, I will be able to see all the points of interest from a certain area, defined relative to a center point, which has a latitude and a longitude, on a particular radius. 
  2. As a user, I will be able to see further information about a chosen point of interest.
  3. As a user, I will be able to filter the information I see about a particular point of interest.
  4. As a user, I will be able to see a list of all the transportation methods in a particular area, defined relative to a center point, which has a latitude and a longitude, on a particular radius.
  5. As a user, I will be able to see further information about the transportation methods.
  6. As a user, I will be able to see on a map all the points of interest from a certain area, defined relative to a center point, which has a latitude and a longitude, on a particular radius.
  7. As a user, I will be able to see further information about a POI on the map, only by pointing to it.
  8. As a user, I will be able to see routes with intermediate chosen points of interest.

![USE CASES DIAGRAM](https://raw.githubusercontent.com/mihaivasilache/IP---Google-API/0af82320895728ae843c550819a7e441124fa575/Copy%20of%20Untitled%20Diagram.png)
   	
  1. If the user wants to get information about a particular POI, the associated software application will make a POST 
request to our service, in which there will be integrated the necessary information formatted as a JSON. There will be further identified the particular POI, by name, type and geolocation, which are contained in the input JSON. There will be sent back a JSON that contains all the details about that POI. 

  2. If the user wants to get a list of POIs in a specific area, the associated software application will make a POST request to our service in which there will be integrated the necessary information formated as a JSON. This will contain the location and optionally the POI and the output type (IFRAME with a map or a JSON). There will be sent back a JSON that contains all the details about that POIs or an IFRAME with a map.

  3. If the user wants to get a route between multiple points, the associated software application will make a POST request to our service in which there will be provided a JSON that identifies the particular points. This will contain the geolocation and the transportation type (by foot, by car (taxi, rented or personal), public transportation) and the output type (IFRAME / JSON) . There will be sent back a JSON with the desired information or an IFRAME with the required route. 


***
**5. ACTORS AND OBJECTIVES:**

  1. The main actors are the software applications, which retrieve information about local points of interests and available vehicles for travelling between them, with further options of passing through intermediate checkpoints.
  2. Objectives:	
     * a software application should receive details about a specific POI, when needed;
     * a software application should receive details about POIs in a specific area as a JSON or as a map, when needed;
     * a software application should receive a route passing through multiple points, when needed;
     * a software application should receive a list with transportation options and further information about them, when 
       needed;

***
**6. SYSTEM REQUIREMENTS:**

  1. Audit:
     Our module will be under audit due to the fact that part of it is being tracked internally by a git system and each microservice has its own folder in which the corresponding subteam uploads the sources. This approach of working with microservices provides a useful way of auditing who has done changes and when. Consequently, there will always be known the person who is the most appropriate for solving breaking changes.
     
  2. Availability:
     The module will almost always be available as it will be hosted on a server maintained by other authority that will guarantee the uptime and will manage the possible downtimes. 
  
  3. Performance:
     The system will be able to scale because of the division of the load between the microservices. Eventually, further microservices can be done. This provides clients with reliability even if the the number of the request is growing. 

  4. Reliability:
     Our information is being provided by Google Places API and Google Maps API, which are highly reliable. 

  5. Interfacing:
     Each service is represented as a RESTful API which can be either called directly or eventually mapped to a central dispatcher.

  6. Data Format:
     All of our data will be formatted in the general accepted and widely recognized format, JSON.   
  
![](https://raw.githubusercontent.com/mihaivasilache/IP---Google-API/master/ClassDiagram.png)

***
**7. LIST OF MICROSERVICES**

1. Points of interest
   * _/pointsofinterest?lat=&lng=&radius=_
      * method: **GET**
      * input parameters(all parameters are required):
         * **lat** and **lng** specify the GPS coordinates of the point from where to search nearby points of interests
         * **radius** determines the area of coverage from which the nearby poi's will be retrieved
      * headers:
         * **types** headers(optional) contains a list of types of points of interests to be retrieved in CSV format; an available list of possible values can be found [here](https://developers.google.com/places/supported_types).
      * result:
         * 200 OK will return a JSON formatted list of points of interest
         * 500 Internal Server Error if any error occurs in the retrieval of data
      * _example_:
         * _request_: [http://localhost:5110/pointsofinterest?lng=-121.8614281070052&lat=37.30749868231293&radius=20000](http://localhost:5110/pointsofinterest?lng=-121.8614281070052&lat=37.30749868231293&radius=20000)
         * _result_: `[`

    `{`
        `"formattedNumber": null,`
        `"website": null,`
        `"types": [`
            `"locality",`
            `"political"`
        `],`
        `"address": null,`
        `"icon": "https://maps.gstatic.com/mapfiles/place_api/icons/geocode-71.png",`
        `"rating": 0,`
        `"description": null,`
        `"url": null,`
        `"reference": null,`
        `"reviews": [ ],`
        `"locationId": "ChIJT608vzr5sUARKKacfOMyBqw",`
        `"name": "Bucharest",`
        `"vicinity": null,`
        `"location": {`
            `"x": 44.4267674,`
            `"y": 26.1025384`
        `},`
        `"id": null`
    `},`
    `{`
        `"formattedNumber": null,`
        `"website": null,`
        `"types": [`
            `"premise",`
            `"point_of_interest",`
            `"establishment"`
        `],`
        `"address": null,`
        `"icon": "https://maps.gstatic.com/mapfiles/place_api/icons/geocode-71.png",`
        `"rating": 0,`
        `"description": null,`
        `"url": null,`
        `"reference": null,`
        `"reviews": [ ],`
        `"locationId": "ChIJDXy4APf-sUARIKGzyMmCGBc",`
        `"name": "Asmita Gardens",`
        `"vicinity": null,`
        `"location": {`
            `"x": 44.4063869,`
            `"y": 26.1245288`
        `},`
        `"id": null`
    `},`
    `{`
        `"formattedNumber": null,`
        `"website": null,`
        `"types": [`
            `"premise",`
            `"point_of_interest",`
            `"establishment"`
        `],`
        `"address": null,`
        `"icon": "https://maps.gstatic.com/mapfiles/place_api/icons/geocode-71.png",`
        `"rating": 0,`
        `"description": null,`
        `"url": null,`
        `"reference": null,`
        `"reviews": [ ],`
        `"locationId": "ChIJ27eWmZYBskART3J5Oodz1lk",`
        `"name": "20th Residence",`
        `"vicinity": null,`
        `"location": {`
            `"x": 44.4472549,`
            `"y": 26.0433836`
        `},`
        `"id": null`
    `}, ...`
`]`
   * _/pointsofinterest/(place_id)/(key)_
      * method: **GET**
      * input parameters
         * **place_id** specifies the id of the point of interest found in Google APIs from which details about that specific poi will be retrieved(parameter mandatory)
         * **key** represents what attribute to be retrieved from the details of that points of interest, only the value will be returned
      * result:
         * 200 OK will return a point of interest as a JSON dictionary
         * 500 Internal Server Error if any error occurs in the retrieval of data
      * _example_:
         * _request_: [http://localhost:5110/pointsofinterest/ChIJ57yPkib_sUARYysoMtnFzt8](http://localhost:5110/pointsofinterest/ChIJ57yPkib_sUARYysoMtnFzt8)
         * _result_:
`{`

    `"formattedNumber": "+40 21 650 5555",`
    `"website": "http://www.hotelmoxaro.bestnorthernhotels.com/",`
    `"types": [`
        `"lodging",`
        `"point_of_interest",`
        `"establishment"`
    `],`
    `"address": "129 Calea Victoriei crossroads, 2-4 Mihail Moxa Street, 010962,, BucureÈ™ti, Romania",`
    `"icon": "https://maps.gstatic.com/mapfiles/place_api/icons/lodging-71.png",`
    `"rating": 4.3,`
    `"description": "GOOGLE",`
    `"url": "https://maps.google.com/?cid=16127044852300393315",`
    `"reference": "CmRSAAAAtmq-aSdnqstfVOOxr2f-zXkFyDb_5Ysp4TL6ct3O7WM4Rff-uGl8jpi2CjXKh65wsk_lFtrnS1Bj-an8M2ot0YbC3OzBQJCuDZ4jsS1Fgzbf-mbAkV_BjpUIMba19gPQEhBoNXYr8HN0yH0p0oxZ95KtGhSZfBwn5OxbPzmA5wEYCCjucnPFqA",`
    `"reviews": [ ],`
    `"locationId": "ChIJ57yPkib_sUARYysoMtnFzt8",`
    `"name": "Le Boutique Hotel Moxa",`
    `"vicinity": "129 Calea Victoriei crossroads, 2-4 Mihail Moxa Street, 010962,, BucureÈ™ti",`
    `"location": {`
        `"x": 44.4465865,`
        `"y": 26.0896299`
    `},`
    `"id": null`

`}`
   * _/pointsofinterest/byaddress
      * method: **POST**
      * body
         * a list of strings in json format; example:
            `["1600+Amphitheatre+Parkway,+Mountain+View,+CA"]`
            * the strings in the array must be valid addresses and if there are more results with one address, it will be retrieved only the first result
      * result:
         * 200 OK will return a list of points of interest as a JSON
         * 500 Internal Server Error if any error occurs in the retrieval of data
      * _example_:
         * _request_: [http://localhost:5110/pointsofinterest/byaddress](http://localhost:5110/pointsofinterest/byaddress) with body:
`["1600+Amphitheatre+Parkway,+Mountain+View,+CA"]` and header: `"Content-Type": "application/json"`
         * _result_:
`[`
  `{`
    `"formattedNumber": null,`
    `"website": null,`
    `"types": [`
      `"premise"`
    `],`
    `"address": "Google Bldg 41, 1600 Amphitheatre Pkwy, Mountain View, CA 94043, USA",`
    `"icon": "https://maps.gstatic.com/mapfiles/place_api/icons/geocode-71.png",`
    `"rating": 0,`
    `"description": "GOOGLE",`
    `"url": "https://maps.google.com/?q=Google+Building+41&ftid=0x808fba02f3d60bc5:0x6bc3b76cb42de9de",`
    `"reference": "CmRbAAAAVzve6uaYJGVAeipsCNGUIPCt0mKDCT9Tm9ha0sIZZGRPmATr-AYnncUx8XqBlLGE_DS68uRaBQzUfSDvyC96E0IlJWV6jr8DZ8i6nu6hVK-tjCzekHgPdPThARU1SWAoEhC7gIFs8kOb3JCQLDTePm8IGhQM7DrXmtXt1HLKXDgHxLsZgyJpfA",`
    `"reviews": [],`
    `"locationId": "ChIJxQvW8wK6j4AR3ukttGy3w2s",`
    `"name": "Google Building 41",`
    `"vicinity": "Mountain View",`
    `"location": {`
      `"x": 37.4224082,`
      `"y": -122.0856086`
    `},`
    `"id": null`
  `}`
`]`
2. Transportation
   * _/taxis?lat=&lng=&radius=_
      * method: **GET**
      * input parameters(all parameters are required):
         * **lat** and **lng** specify the GPS coordinates
         * **radius** determines the area of coverage for nearby taxi services
      * result:
         * 200 OK will return a JSON formatted list of taxis objects
         * 500 Internal Server Error if any error occurs in the retrieval of data
      * _example:_
         * _request:_ [http://localhost:5110/taxis?lng=26.096306&lat=44.439663&radius=20000](http://localhost:5110/taxis?lng=26.096306&lat=44.439663&radius=20000)
         * _response:_
`[`

    `{`
        `"phnoeNumber": "0767 917 795",`
        `"city": "",`
        `"price": 0,`
        `"rating": 0,`
        `"location": {`
            `"x": 44.56310679999999,`
            `"y": 25.9486176`
        `},`
        `"taxiName": "Taxi Buftea"`
    `},`
    `{`
        `"phnoeNumber": "0720 242 242",`
        `"city": "",`
        `"price": 0,`
        `"rating": 0,`
        `"location": {`
            `"x": 44.551118,`
            `"y": 26.070543`
        `},`
        `"taxiName": "Otopeni Taxi"`
    `}`

`]`
   * _/route/(travel_mode)_
      * method: **POST**
      * input parameters:
         * **travel_mode** represents how to travel between points of interest; possible values are: walking, driving, transit.
      * request body:
         * a list of two points of interest in JSON format between which the route will be created
      * result:
         * 200 OK will return a list of RouteStep objects as JSON
         * 500 Internal Server Error if any error occurs in the retrieval of data
      * _example:_
         * _request:_ [http://localhost:5110/route/walking](http://localhost:5110/route/walking) _**with body**_ `[`
	`{`

    `"formattedNumber": null,`
    `"website": null,`
    `"types": [`
        `"premise",`
        `"point_of_interest",`
        `"establishment"`
    `],`
    `"address": null,`
    `"icon": "https://maps.gstatic.com/mapfiles/place_api/icons/geocode-71.png",`
    `"rating": 0,`
    `"description": null,`
    `"url": null,`
    `"reference": null,`
    `"reviews": [ ],`
    `"locationId": "ChIJDXy4APf-sUARIKGzyMmCGBc",`
    `"name": "Asmita Gardens",`
    `"vicinity": null,`
    `"location": {`
        `"x": 44.4063869,`
        `"y": 26.1245288`
    `},`
    `"id": null`

`},`
`{`

    `"formattedNumber": null,`
    `"website": null,`
    `"types": [`
        `"premise",`
        `"point_of_interest",`
        `"establishment"`
    `],`
    `"address": null,`
    `"icon": "https://maps.gstatic.com/mapfiles/place_api/icons/geocode-71.png",`
    `"rating": 0,`
    `"description": null,`
    `"url": null,`
    `"reference": null,`
    `"reviews": [ ],`
    `"locationId": "ChIJ27eWmZYBskART3J5Oodz1lk",`
    `"name": "20th Residence",`
    `"vicinity": null,`
    `"location": {`
        `"x": 44.4472549,`
        `"y": 26.0433836`
    `},`
    `"id": null`

`}`
`]`
         * _result:_
`[`
  `{`
    `"duration": "1 min",`
    `"instructions": "Head <b>west</b><div style=\"font-size:0.9em\">Restricted usage road</div>",`
    `"startLocation": {`
      `"x": 44.4063587,`
      `"y": 26.124514`
    `},`
    `"distance": "27 m",`
    `"endLocation": {`
      `"x": 44.4064439,`
      `"y": 26.1241983`
    `},`
    `"travelMode": "WALKING"`
  `},`
  `{`
    `"duration": "1 min",`
    `"instructions": "Turn <b>right</b> toward <b>Strada GlÄƒdiÈ›ei</b>",`
    `"startLocation": {`
      `"x": 44.4064439,`
      `"y": 26.1241983`
    `},`
    `"distance": "55 m",`
    `"endLocation": {`
      `"x": 44.4067848,`
      `"y": 26.1240627`
    `},`
    `"travelMode": "WALKING"`
  `},`
  `{`
    `"duration": "1 min",`
    `"instructions": "Turn <b>right</b> toward <b>Strada GlÄƒdiÈ›ei</b>",`
    `"startLocation": {`
      `"x": 44.4067848,`
      `"y": 26.1240627`
    `},`
    `"distance": "16 m",`
    `"endLocation": {`
      `"x": 44.4069174,`
      `"y": 26.1241336`
    `},`
    `"travelMode": "WALKING"`
  `},`
  `...` 
`]`
3. Maps
   * _/maps/points_
      * method: **POST**
      * request body:
         * a list of points of interest as JSON
      * result:
         * 200 OK will return a string representing a html page containing javascript code and styling that creates a beautiful map in which the given points of interests are displayed and the user can interact with it
         * 500 Internal Server Error if any error occurs in the retrieval of data

   * _/maps/route_
      * method: **POST**
      * request body:
         * a list of RouteStep objects as JSON
      * result:
         * 200 OK will return a string representing a html page containing javascript code and styling which allow to display a beautiful map for which the user can view the route between all the route steps, interact with the map and move ffrom one route step to the next one.
         * 500 Internal Server Error if any error occurs in the retrieval of data

**************************************************************************************************************************
                                REAL USE CASES FOR THE ENTIRE APPLICATION
                                         ***** OUR MODULE ******
1. As users, large groups of students can use the application during trips; they would experience a more easier way of establishing their routes;
2. As users, students at the Faculty of Geography can use the application to visualize and learn interactively;
3. As users, people who want to develop personalized car navigators can use the application and further add functionalities;
4. As a user, I can design my route, taking into account intermediate points, knowing each possibility of public transport, at any time;
5. As a user, a tourism company can use the application in order to design more routes and send them to the large group of tourists who benefit from the services provided by the company;
6. As users, people can use the module for organizing marches and protests, by designing the routes before;
7. As a user, I can check the program of institutions before going there, so that I save time;
8. As a user, I can get in contact with persons from different institutions, for asking questions by phone, this way saving time;
9. As users, the one who organize events can use the application because they can check the points of interests, as well as their contact information and program. 

                                            ******* PROJECT *******
1. The information provided regarding the points of interest makes it easier for the tourists who want to visit a certain 
area and wish to have a portable, persistent and trustworthy source of interest. 
2. The information provided by the local agencies is useful also for the residents to keep evidence of some parameters, like pollution, transportation and diseases rate. 
3. The service can be used by the persons who work in the tourism field, in order for them to be the ones who provide the necessary information to the ones who want to visit the country.
4. The information can be consulted by anyone who wants to develop a service in the field of local administration. The fact that all the information is gathered together represents a great advantage. For example, if a person wants to develop a software with which to monitor the public transport and send live information to people, then he can first consult the information provided by our application, in order to check what is already existing.
5. Any user who wants a diversity of suggestion for POIs like restaurants or places to visit in the nearby can use the application and on the basis of user profiling, he will get further more suggestions that he didn't consider yet.
6. The application can be further developed, so that it support a feedback system, through which people offer feedback to the different administration issues. Then, it might also be used by the ones who work in the administration field, to prioritize their activity, so that they answer to people's suggestions. 
7. The application can be used by anyone who wants a service from a public institution and can do this by phone or by checking the information provided by the application, this way saving time; 







