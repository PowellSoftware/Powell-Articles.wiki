Are you willing to authenticate a flow against an Azure AD protected API, like the Powell Teams API ? Here is how to do so.

First, in your Power Automate dashboard, create a new flow from scratch, for example a new instant cloud flow, manually triggered for the purpose of the test:

![image](https://user-images.githubusercontent.com/56602287/205382992-5da9d9fc-7ebd-4d40-b54c-35e3ac9c673f.png)

![image](https://user-images.githubusercontent.com/56602287/205383325-735aa377-252d-4865-98e2-7720921e7bf2.png)

Then create a first HTTP action that will be used to call login.microsoftonline.com to retrieve an access token:
![image](https://user-images.githubusercontent.com/56602287/205383550-c6a2a30f-a3d3-4f7c-827e-7ea7fe5e0792.png)

Create a new Azure AD Application registration ([https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app](https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)), with the following Application permissions :

![image](https://user-images.githubusercontent.com/56602287/212647314-ffc8f156-1ea9-4734-a3f4-878a5edecbb7.png)

Be careful to use Application permissions, and not delegated permissions, and to consent these permissions on the tenant where you define your Power Automate flow.

In the Azure AD app configuration, navigate to "Certificates & secrets" and create a new secret.
Copy the secret value, and save it for later:

![image](https://user-images.githubusercontent.com/56602287/212649224-bff6e328-c8c0-4cfc-84ef-733b76068e64.png)

Then, still in Azure AD app configuration, navigate to "Overview", and note the tenant id and app client id:

![image](https://user-images.githubusercontent.com/56602287/212650136-211ae3b0-dece-40c8-b721-236627a2e811.png)


Back in Power Automate flow, define the HTTP action with the following parameters and data previously copied:
* Method: POST
* URI: https://login.microsoftonline.com/YOUR_TENANT_ID/oauth2/v2.0/token
* Headers:
* Content-Type: application/x-www-form-urlencoded
* Body: grant_type=client_credentials&client_id=YOUR_APP_CLIENT_ID&client_secret=YOUR_APP_CLIENT_SECRET&scope=.default

Configuration should be as follows:

![image](https://user-images.githubusercontent.com/56602287/212646056-73d4de13-0cd1-4bd8-ac94-ae9ada343ea9.png)


As the answer of the HTTP request to get a bearer is in JSON format, it is advised to add a new action in your flow, to parse JSON.
Define the Parse JSON action with the response body as Content, and the following schema:
`{
    "type": "object",
    "properties": {
        "token_type": {
            "type": "string"
        },
        "expires_in": {
            "type": "integer"
        },
        "ext_expires_in": {
            "type": "integer"
        },
        "access_token": {
            "type": "string"
        }
    }
}`

Configuration should be as follows:

![image](https://user-images.githubusercontent.com/56602287/212653069-1eeec946-85cd-44b3-a86e-37c6a5216d6f.png)


You should now be able to call our Powell Teams API endpoints, by using the access token in the Authorization Header.
Here is an example with the external users report:

![image](https://user-images.githubusercontent.com/56602287/212654727-5542981b-fd85-40ca-9223-66c8daa20cf1.png)


Have fun playing with our API !




