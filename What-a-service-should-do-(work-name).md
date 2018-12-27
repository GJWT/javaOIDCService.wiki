#Services
Something generic about the services

##Authentication Service

### Service description
The Authorization Endpoint performs Authentication of the End-User. This is done by sending the User Agent to the Authorization Server’s Authorization Endpoint for Authentication and Authorization, using request parameters defined by OAuth 2.0 and additional parameters and parameter values defined by OpenID Connect.

### Pre request work
Any request parameter value may be set as an argument to getRequestParameters in Map<String, Object> request parameter map. Following parameters may be left out of request parameter map:

* **client_id**: If not set as request argument the value is located from ServiceContext.  
* **state**: If not set as request argument the value is created automatically.
* **redirect_uri**: If not set as request argument the value is located from ServiceContext. If ServiceContext has no per response mode / response type callback map defined we use first generally listed redirect uri is picked. If there is per response mode / response type callback map available we apply it in following order. 1) If response_mode is form_post, we use redirect uri value mapped for it if it exists. 2) If response_type is code, we use redirect uri value mapped for it if it exists. 3) For other respoinse types we use redirect uri value mapped for response_type implicit if it exists. This evaluation may end in not setting redirect_uri value and thus leading to error as it is mandatory parameter.
* **response_type**: If not set as request argument the value is located from ServiceContext.getBehavior() as the first item of array claim 'response_types'. 
