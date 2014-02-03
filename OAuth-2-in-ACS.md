## Capabilities
ACS plays the **Authorization Server** role in OAuth 2 terms.

### Supported flows
ACS supports these flows:

OAuth grant | ACS support
------------|------------
Authorization Code | [[Supported|OAuth 2 Authorization Code grant in ACS]]
Implicit | [[Not supported|OAuth 2 Implicit Grant in ACS]]
Client credentials | [[Supported|OAuth 2 Client Credentials grant in ACS]]
Resource owner password credentials | [[Not supported|OAuth 2 Resource Owner Password Credentials grant in ACS]]


### Endpoints

Token endpoint: https://abc.accesscontrol.windows.net/v2/oauth2-13/

No authorization endpoint.

## Glossary

OAuth 2 term | ACS name
-------------|----------------
Resource Server | Relying party
Client | Service identity

The granted permissions, that means the combination of client, user, resource, and permission scope, are stored in ACS as a **Delegation**-object.

## External references

* [[ACS Management Service API Reference|http://msdn.microsoft.com/en-us/library/windowsazure/hh278947.aspx]]