Welcome to the process-centric-services wiki!

Process centric services is a gateway for receiving requests and sending responses from and to LifeFit web application. It passes the requests to either business logic services or directly to storage services. Below is the list of URI for all resources that exist in process centric services which can be accessed by other applications/services.

1. GET /lifefit-pcs/person/{personId} HTTP/1.1  
   Accept: application/json

2. GET /lifefit-pcs/{email}/{password} HTTP/1.1  
   Accept: application/json

3. GET /lifefit-pcs/{personId}/goal/status HTTP/1.1  
   Accept: application/json

