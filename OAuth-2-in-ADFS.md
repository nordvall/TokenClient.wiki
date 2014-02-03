For the basics, see [[OAuth 2 overview]].

## Capabilities
ADFS plays the **Authorization Server** role in OAuth 2 terms.

ADFS versions **prior to 3.0** (Windows Server 2012 R2) have **no support** for OAuth.

### Supported flows
ADFS 3.0 supports these flows:

OAuth grant | AzureAD support
------------|------------
Authorization Code | [[Supported|OAuth 2 Authorization Code grant in ADFS]]
Implicit | [[Not supported|OAuth 2 Implicit Grant in ADFS]]
Client credentials | [[Not supported|OAuth 2 Client Credentials grant in ADFS]]
Resource owner password credentials | [[Not supported|OAuth 2 Resource Owner Password Credentials grant in ADFS]]

### Endpoints

Token endpoint: https://youradfsserver/adfs/oauth2/token

Authorization endpoint: https://youradfsserver/adfs/oauth2/authorize


## Glossary

OAuth 2 term | ADFS name
-------------|----------------
Resource Server | Relying Party
Client | AdfsClient

## External references

* [[Securing a Web API with Windows Server 2012 R2 ADFS and Katana|http://www.cloudidentity.com/blog/2013/07/30/securing-a-web-api-with-windows-server-2012-r2-adfs-and-katana/]] - cloudidentity.com