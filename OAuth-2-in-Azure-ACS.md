
### Authorization code grant

ACS has support for OAuth 2 Authorization code flow. But because ACS has no knowledge of your users passwords and what data to approve access to, you need to implement the first steps in your own resource application. 
When users give permission for an app, the resource server register a so called Delegation in ACS. The delegation consist of:

* The user id and identity provider of the user that has given permission
* The Client that is given permission to
* The Resource given permission to
* Optionally, an arbitrary permission string, mostly called "scope" in OAuth 

After the delegation is in place your resource server can use it to provide authorization codes that you hand off to your clients. The clients then procees with the authorization codes as a normal OAuth flow.

