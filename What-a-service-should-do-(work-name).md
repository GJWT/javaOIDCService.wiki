#Services
Something generic about the services

##Authentication Service

### Service description
The Authorization Endpoint performs Authentication of the End-User. This is done by sending the User Agent to the Authorization Server’s Authorization Endpoint for Authentication and Authorization, using request parameters defined by OAuth 2.0 and additional parameters and parameter values defined by OpenID Connect.

### Pre request work
Any request parameter value may be set as an argument to getRequestParameters in Map<String, Object> request paramer map. Following parameters may be left out of request parameter map:

* **client_id**, If not set as request argument the value is automatically located from ServiceContext.  
