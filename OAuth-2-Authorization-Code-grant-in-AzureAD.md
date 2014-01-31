The Authorization Code grant is halfways supported by AzureAD. You can get the authorization codes, but it seems not to be possible to exchange an authorization code for an access token.

### 1. Client visits the authorization endpoint

Request

    GET instanceid/oauth2/authorize?api-version=1.0&response_type=code&client_id=16caf492-f9b9-4feb-bce1-3a4d8bcf04eb&resource=https%3A%2F%2Fgraph.windows.net HTTP/1.1
    Host: login.windows.net

Response:

    HTTP 302 Found
    Location: https://login.microsoftonline.com/login.srf?wa=wsignin1.0&wtrealm=https%3a%2f%2flogin.windows.net%2f&wreply=https%3a%2f%2flogin.windows.net%2finstanceid%2fwsfederation&wctx=value&wp=MBI_FED_SSL

The client browser is redirected to the Microsoft Online login page.

### 2. User logs in

User logs in, but does not need to give any approval. After the user is authenticated, the Client browser is tricked to make a POST request back to Azure AD.

Request

    POST instanceid/wsfederation HTTP/1.1
    Content-Type: application/x-www-form-urlencoded
    Host: login.windows.net
    
    wctx=value&wresult=*saml 1.1 assertion*&wa=wsignin1.0

Response:

    HTTP 302 Found
    Location: https://redirecturi/?code=abc123&session_state=ed693add-1a5f-490b-a44b-a9df1a44bf5c

Here the Client browser get the Authorization code delivered to its redirect url.

### 3. Client request access token (fail)

Request:

    POST instanceid/oauth2/token?api-version=1.0
    Content-Type: application/x-www-form-urlencoded
    Host: login.windows.net
    Content-Length: 624

    grant_type=authorization_code&client_id=16caf492-f9b9-4feb-bce1-3a4d8bcf04eb&client_secret=password&resource=https%3A%2F%2Fgraph.windows.net&code=abc123

Response:

    HTTP/1.1 400 Bad Request
    Content-Type: application/json; charset=utf-8

    {
        "error":"unsupported_grant_type",
        "error_description":"ACS70003: The access grant \u0027authorization_code\u0027 is not supported."
    }

