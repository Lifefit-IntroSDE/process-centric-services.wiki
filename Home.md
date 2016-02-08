Welcome to the process-centric-services wiki!

Process centric services is a gateway for receiving requests and sending responses from and to LifeFit web application. It passes the requests to either business logic services or directly to storage services. Below is the list of URI for all resources that exist in process centric services which can be accessed by other applications/services.

1. GET /lifefit-pcs/person/{personId}   HTTP/1.1  
   Accept: application/json

2. GET /lifefit-pcs/person/{email}/{password}   HTTP/1.1  
   Accept: application/json

3. GET /lifefit-pcs/person/{personId}/goal/status   HTTP/1.1  
   Accept: application/json

4. GET /lifefit-pcs/person/{personId}/measurehistory/{measureType}   HTTP/1.1  
   Accept: application/json

5. PUT /lifefit-pcs/person/{personId}/goal/{measureType}   HTTP/1.1  
   Accept: application/json  
   Content-Type: application/json  
   {    
     "goalTarget":3000  
   }

6. POST /lifefit-pcs/person/{personId}/hp/{measureType}   HTTP/1.1  
   Accept: application/json  
   Content-Type: application/json  
   {  
      "value":180  
   }

7. GET /lifefit-pcs/measureTypes   HTTP/1.1  
   Accept: application/json

8. GET /lifefit-pcs/measureTypes/goal/list   HTTP/1.1  
   Accept: application/json


