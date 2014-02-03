## Protocol support
### OAuth 2.0

For the basics, see [[OAuth 2 overview]].

                                 | ADFS 3.0 | Azure AD | Azure ACS | Microsoft.Owin.Security.OAuth
---------------------------------|----------|----------|-----------|------------------------------
Authorization Code Grant |     yes    |     yes    |  partly   | partly
Implicit Grant      |     no    |     no    |   no  | partly
Resource Owner Credentials Grant  |    no    |     no    |  no| partly
Client Credentials Grant        |    no     |    yes   |  yes | partly

For the details, see: 

* [[OAuth 2 in ACS]]
* [[OAuth 2 in AzureAD]]
* [[OAuth 2 in ADFS]]
* [[OAuth 2 in Microsoft.Owin.Security.OAuth]]

### OAuth Wrap

This is a deprecated protocol, and is only supported by ACS. Some other Azure services use this protocol though, for example Azure Service Bus.

For more information, see [[The OAuth Wrap Protocol]].


                                 | ADFS 3.0 | Azure AD | Azure ACS
---------------------------------|----------|----------|----------
Client Account and Password Profile |     no    |     no    |  yes
Assertion Profile      |     no    |     no    |   ?
Username and Password Profile  |    no    |     no    |  no
Web App Profile        |    no     |    no   |  ?
Rich App Profile    |  no   |   no    |   ?

For the details, see: 

* [[OAuth Wrap in ACS]]
