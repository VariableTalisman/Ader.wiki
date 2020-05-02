### Check out the full interface specs here:
[Ader interface specifications](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/VariableTalisman/Ader/Ader-interface-specs.html)
<br><br>
If you have installed the project locally, launch the Backend module and navigate to Swagger main page:
<br>
`http://localhost:8080/swagger-ui.html`
<br><br>
Swagger is a tool for visualizing and testing application endpoints. Swagger loads the endpoints info at application runtime, so if you make changes to existing endpoints, or add new ones, the changes will be reflected in there. It also gives request and response examples. You can also send requests to the server like you would do with tools like Postman.
<br><br>
If you want to send request to secured endpoints, you will have to authenticate. Click on the "Authorize" button on the main Swagger page. A window will pop up asking for credentials. Enter the username and password of the user you want to log in as. The client Id and secret will already be filled for you. For client credentials location, leave them in the authorization header. For scopes, select both: Read and Write and click Authorize. You are now able to send requests to secured endpoints.
<br>
Test account:
<br>
**Login:** dev@dev.com
<br>
**Password:** dev