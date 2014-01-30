## Preparations

For information about obtaining management credentials and registering clients, see [[ACS administration]].

## OAuth Flows

### Authorization code grant

ACS has support for playing the Authorization Server role in the OAuth 2 Authorization code flow. Because ACS has no knowledge of your users passwords and what data to approve access to, you need to implement the Resource Server parts in your own application. 

When users give permission for an app, the Resource Server register a so called Delegation in ACS. The delegation consist of:

* The user id and identity provider of the user that has given permission
* The Client that is given permission to
* The Resource Server given permission to
* Optionally, an arbitrary permission string, mostly called "scope" in OAuth 

After the delegation is in place ACS can generate authorization codes that your Resource Server hand off to your clients. The clients then procees with the authorization codes as a normal OAuth flow.

