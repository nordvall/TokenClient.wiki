This grant type is **not supported** in AzureAD. Although it would be technically possible to implement. AzureAD does not have the same problem as ACS, in that it has no knowledge of end user passwords.

Example request:

    POST /instanceid/oauth2/token?api-version=1.0 HTTP/1.1
    Content-Type: application/x-www-form-urlencoded
    Host: login.windows.net
    Content-Length: 93

    grant_type=password&resource=https%3A%2F%2Flocalhost%3A18181&username=someone%40something.onmicrosoft.com&password=pwd1

Response:

    HTTP/1.1 400 Bad Request

    {
        "error":"unsupported_grant_type",
        "error_description":"ACS70003: The access grant \u0027password\u0027 is not supported."
    }



