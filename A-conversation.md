This section will walk you through what might happen when a user wants to use OIDC to authenticate/authorize and the Relying Party (RP) has never seen the OpenID Connect Provider (OP) before. This is an example of how dynamic the interaction between an RP and an OP can be using OIDC.

We start from knowing absolutely nothing, having to use WebFinger to find the OP. Then follows dynamic provider info discovery and client registration before the user can be brought in and do the authentication/authorization bit. And lastly the RP will ask for an access token and after that information about the user.

# Initial setup

# Webfinger
We will use WebFinger (RFC7033) to find out where we can learn more about the OP. What we have to start with is an user identifier provided by the user. The identifier we got was: foobar@example.com. With this information we can do:

    Map<String, Object> requestParams = new HashMap<>();
    requestParams.put(Constants.WEBFINGER_RESOURCE, "foobar@example.com");
    Service webfinger = getService(ServiceName.WEBFINGER, opConfiguration.getServiceContext());
    HttpArguments httpArguments =  webfinger.getRequestParameters(requestArguments)

getService(ServiceName.WEBFINGER, opConfiguration.getServiceContext()) will return the WebFinger service instance and running the method getRequestParameters will return the information necessary to do a HTTP request. In this case the value of httpArguments.getUrl() will be:

    'https://example.com/.well-known/webfinger?resource=acct%3Afoobar%40example.com&rel=http%3A%2F%2Fopenid.net%2Fspecs%2Fconnect%2F1.0%2Fissuer'

as you can see the get_request_parameters constructed a URL that can be used to get the wanted information.
Doing HTTP GET on this URL will return a JSON document that looks like this:

    {
    "subject": "acct:foobar@example.com",
    "links": [{"rel": "http://openid.net/specs/connect/1.0/issuer",
               "href": "https://example.com"}],
    "expires": "2018-02-04T11:08:41Z"}

To parse and use it I can run another method provide by the service instance:

    HttpEntity entity = response.getEntity() 
    Message message = service.parseResponse(EntityUtils.toString(entity), null);
    webfinger.updateServiceContext(message, stateKey);

It’s assumed that message contains the JSON document mentioned above. parseResponse only parses the response. So apart from that method we also need to invoke updateServiceContext:

    webfinger.updateServiceContext(message, null);

The result of this is that the information in opConfiguration.getServiceContext() will change. We now have this:

opConfiguration.getServiceContext().getIssuer(): "https://example.com"

And that is all we need to fetch the provider info

# Provider info discovery

# Client registration

# Authorization

# Access token

# User info
