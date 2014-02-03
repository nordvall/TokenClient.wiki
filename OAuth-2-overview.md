OAuth 2.0 is the successor of OAuth 1.0 and OAuth Wrap, and the currently preferred protocol.

For all possible details, see the protocol specification: http://tools.ietf.org/html/rfc6749

## Participants
Here are the participants in OAuth 2.

### Resource Server
Is a web application containing user data. 

### The Resource Owner
Is an end user of the web application. Has some data stored in the Resource server.

### The Client
The Client is a third party application that wants to access the user data at the Resource Server. The Client needs to be registered in the Authorization server, and issued an identity and secret, before any protocol flows can take place.

### The Authorization Server
The Authorization Server asks users to give permissions for the Client to access some data at the Resource Server. The Authorization Server then generates authorization codes that the Client can use to obtain access tokens to the protected data.

## OAuth in reality
In most public OAuth implementeations, for example Facebook and LinkedIn, plays both the roles of Resource Server and Authorization Server. 

The Microsoft offerings, like ACS and ADFS, are just Authorization Servers and you implement the Resource Server yourself. That is quite natural - users do not store any data in ACS or ADFS.
