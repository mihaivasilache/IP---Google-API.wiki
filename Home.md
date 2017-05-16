
**TEAM 3 - IDENTIFICATION OF LOCAL POINTS OF INTEREST **

***
**1. BOUNDARIES OF MICROSERVICE:**
  1. The current application is represented by three microservices, each of them having a specific functionality:
     The first microservice concerns the part of returning the points of interest in a certain area, defined by longitude and latitude. The response is formatted as a Json and it contains further information about the POIs (availability, contact, address). The user can choose to view only a specific POI, by adding the id of the POI to the URL.
     The second microservice concerns the part of maps rendering. This returns a html, which can be seen as a map, containing all the POIs from a specific area (defined by longitude and latitude). A user can see on the map further information about a particular POI, by pointing to it. 
     The third microservice concerns the part of transportation. The result is a Json containing a list of taxis and other transportation vehicles, defined on a particular longitude and latitude.  
     A dispatcher redirects the request of the user to the needed microservice, offering both independence and consistency to the three microservices. 

  2. This application will be integrated with the whole project by including the dispatcher containing the collection of microservices.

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

  
![ARCHITECTURE DIAGRAM](https://github.com/mihaivasilache/IP---Google-API/blob/master/ARCHITECTURE%20OF%20APPLICATION.png?raw=true)

  ![USE CASES DIAGRAM](https://raw.githubusercontent.com/mihaivasilache/IP---Google-API/0af82320895728ae843c550819a7e441124fa575/Copy%20of%20Untitled%20Diagram.png)


***
**5. SYSTEM REQUIREMENTS:**
  
***
**5. MICROSERVICES LIST:**














 



