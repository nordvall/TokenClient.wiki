# Preparations

For information about obtaining management credentials and registering clients, see [[ACS administration]].

# OAuth Flows

## 1. Authorization code grant

ACS has support for playing the Authorization Server role in the OAuth 2 Authorization code flow. Because ACS has no knowledge of your users passwords and what data to approve access to, you need to implement the Resource Server parts in your own application. 

When users give permission for an app, the Resource Server register a so called Delegation in ACS. The delegation consist of:

* The user id and identity provider of the user that has given permission
* The Client that is given permission to
* The Resource Server given permission to
* Optionally, an arbitrary permission string, mostly called "scope" in OAuth 

After the delegation is in place ACS can generate authorization codes that your Resource Server hand off to your clients. The clients then procees with the authorization codes as a normal OAuth flow.

### 1.1 Request permissions from users

The **Resource Server** need to implement an *OAuth 2 authorization endpoint* in its web site. The endpoint address is, according to the OAuth specification, in following form: ?response_type=code&client_id=abc&redirect_uri=def&scope=ghi

Here are the steps that needs to be performed when a user arrives at the endpoint:

#### 1.1.1 Resource Server: Ensure that the user is logged in
This is done by your ordinary login mechanism.

#### 1.1.2 Resource Server: Check if the delegation is already created in ACS
The delegation needs to have these attribues:
* user: the logged in user id
* identity provider: the identity provider claim of the logged in user
* client: the Int64 id of the client found in client_id parameter
* resource: the Int64 id of the relying party realm of the Resource Server, as registered in ACS
* Permission: the permission level found in the scope parameter.

First you need to get the ACS Int64 Id of the Client:

Request:

    GET /v2/mgmt/service/ServiceIdentities?$filter=Name eq 'clientname' HTTP/1.1
    Authorization: Bearer *token*
    Host: xxx.accesscontrol.windows.net
    Accept: application/json

Response:

    HTTP/1.1 200 OK

    { "d" : { "results": [
        { "Id": "20628923", "Name": "clientname", "Description": "test", "RedirectAddress": http://client.com,  "SystemReserved": false, "Version": "AAAAAAAvj4c=" }
        ] } }

The ServiceIdentityId is 20628923.

Then you need to get the ACS Int64 Id of the Resource:

Request:

    GET /v2/mgmt/service/RelyingParties?$filter=Name eq 'ResourceName' HTTP/1.1
    Authorization: Bearer *token*
    Host: xxx.accesscontrol.windows.net
    Accept: application/json

Response:

    HTTP/1.1 200 OK

    { "d" : {"results": [
            { "Id": "20629044", "Name": "ToDoApp", "DisplayName": null, "Description": null, "TokenType": "JWT", "TokenLifetime": 600, "AsymmetricTokenEncryptionRequired": false, "SystemReserved": false }
        ] } }

The RelyingPartyId is 20629044.

Then you can query for the delegation:

    GET /v2/mgmt/service/Delegations?$filter=RelyingPartyId eq 20629044 and ServiceIdentityId eq 20628923 and NameIdentifier eq 'username' and IdentityProvider eq 'identityrealm' and Permissions eq 'Read' HTTP/1.1
    Authorization: Bearer *token*
    Host: xxx.accesscontrol.windows.net
    Accept: application/json

Delegation exists:

    HTTP/1.1 200 OK

    { "d" : { "results": [
        { "Id": "20000164", "ServiceIdentityId": "20628923", "RelyingPartyId": "20629044", "IdentityProvider": "identityrealm", "NameIdentifier": "username", "Permissions": "Read", "AuthorizationCode": "YvKqykniq2hj7hxhp7pFjQ==" }
        ] } } 

The Authorization code is YvKqykniq2hj7hxhp7pFjQ==

Delegation does not exist:

    HTTP/1.1 200 OK

    { "d" : { "results": [] } }

#### 1.1.3 Resource Server: Ask the user for permission

Show an UI dialog that ask the user to give permission for the Client to access the data.

#### 1.1.4 Resource Server: Create the delegation

If the user approve permission, the Resource Server creates the delegation in ACS.

Request:

    POST /v2/mgmt/service/Delegations HTTP/1.1
    Authorization: Bearer *token*
    Host: xxx.accesscontrol.windows.net
    Accept: application/json
    Content-Type: application/json

    { "ServiceIdentityId": "20628923", "RelyingPartyId": "20629044", "IdentityProvider": "identityrealm", "NameIdentifier": "username", "Permissions": "Read" }

Response:

    HTTP/1.1 201 Created

    { "d" : { "Id": "20000171", "ServiceIdentityId": "20628923", "RelyingPartyId": "20629044", "IdentityProvider": "identityrealm", "NameIdentifier": "username", "Permissions": "Read", "AuthorizationCode": "OBt8lExB8ZMMXsonQi6hRg==" } } }


The authorization code is OBt8lExB8ZMMXsonQi6hRg==

## 1.2 Return authorization code to Client
Now the Resource Server can redirect the user to the address found in redirect_uri, with the UrlEncoded Authorization Code appended. By OAuth definition the url is in the following format: 

?code=OBt8lExB8ZMMXsonQi6hRg%3D%3D

## 1.3 Client: Ask ACS for an access token
The client extracts the access code from the returned URL and builds the following token request:

    POST /v2/oauth2-13/ HTTP/1.1
    Host: xxx.accesscontrol.windows.net
    Content-Type: application/x-www-form-urlencoded
    Accept: application/json
    Content-Length: 193

    grant_type=authorization_code&client_id=abc&client_secret=123&redirect_uri=http://&code=OBt8lExB8ZMMXsonQi6hRg%3D%3D&scope=http%3A%2F%2Ftodoapp.com%2F

