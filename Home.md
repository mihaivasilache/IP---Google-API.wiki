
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
         * _request_:
         * _result_:
   * _/pointsofinterest/(place_id)/(key)_
      * method: **GET**
      * input parameters
         * **place_id** specifies the id of the point of interest found in Google APIs from which details about that specific poi will be retrieved(parameter mandatory)
         * **key** represents what attribute to be retrieved from the details of that points of interest, only the value will be returned
      * result:
         * 200 OK will return a point of interest as a JSON dictionary
         * 500 Internal Server Error if any error occurs in the retrieval of data

2. Transportation
   * _/taxis?lat=&lng=&radius=_
      * method: **GET**
      * input parameters(all parameters are required):
         * **lat** and **lng** specify the GPS coordinates
         * **radius** determines the area of coverage for nearby taxi services
      * result:
         * 200 OK will return a JSON formatted list of taxis objects
         * 500 Internal Server Error if any error occurs in the retrieval of data
   * _/route/(travel_mode)_
      * method: **POST**
      * input parameters:
         * **travel_mode** represents how to travel between points of interest; possible values are: walking, driving, transit.
      * request body:
         * a list of two points of interest in JSON format between which the route will be created
      * result:
         * 200 OK will return a list of RouteStep objects as JSON
         * 500 Internal Server Error if any error occurs in the retrieval of data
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
         * 200 OK will return a string representing a html page containing javascript code and styling which allow to display a beautiful map for which the user can view the route between all the route steps, interact with the map and move from one route step to the next one.
         * 500 Internal Server Error if any error occurs in the retrieval of data
