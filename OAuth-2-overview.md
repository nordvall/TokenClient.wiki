## Participants
Here are the participants in OAuth 2.

### Resource Server
Is a web application containing user data. 

Prerequisities:

* The resource server needs to be registered as a relying party in ACS,
* The resource server needs to be configured for federated authentication with ACS. 
* The resource server needs to have a Management Credetial registered in ACS, to be able to register its clients and delegations.

### The Resource Owner
Is an end user of the web application. Has some data stored in the Resource server.

In this flow you need:

* The nameidentifier claim of the user
* The identityprovider claim

### The Client
The Client is a third party application that wants to access the user data at the Resource Server.

The Client needs to be registered as a Service Identity in ACS, and have these attributes set:

* The name
* The redirect url
* A password

### The Authorization Server
The role of the authorization server is played by ACS in this case
