## OAuth2.0
Ader is built using the modern security best practices and tools. Ader security is built using the OAuth2 protocol.
<br>
OAuth2 is a security protocol based on JWT (Json Web Token). It can be used for both: Authentication and Authorization.
<br><br>
In case of Ader, Oauth2 was used for creating a: <b>role-based authentication and authorization</b>
<br>
There are 3 main roles:
* <b>ROLE_ADMIN</b> - Has access to everything
* <b>ROLE_ADVERTISER</b> - Can create and manage offers, but cannot place bids on other offers
* <b>ROLE_USER</b> - Can place bids on offers, but cannot create offers

Other that that, user accounts and offers are <b>public to everyone</b>, even users that are not logged-in.

### How it works
The Backend module is considered to be an OAuth client. Oauth can be used for authentication using third-party clients (ex: log-in with Google, Facebook etc.). In case of Ader, the Backend module itself is authorizing other clients.
<br>
The Backend module is also configured to be a Resource Server. The Resource Server configuration overrides the default Spring Security configuration.
<br>
As mentioned earlier, the Backend module is the one authorizing other clients' requests. For this to work, it was configured to enable the Authorization Server. In it, we specify the client id, secret and grant type, as well as provide JWT configuration (like token expiration time).
<br><br>
The flow is as follows:
* The user initiates a POST request to the endpoint: `oauth/token`. <b>Authentication type: Basic</b>, where the client id and secret are specified. <b>Body: x-www-form-urlencoded</b>, where the username, password and grant-type of the user are specified.
* The server checks the user credentials from the received request, in the database.
* The server responds with an access_token, token_type, refresh_token, time until the token expires, access scope of the token and the transaction id.
* User then has to provide the token as a bearer token, or as a request param for every subsequent request he makes.
* When the server receives such a request, it start processing the token. The token consists of 3 parts separated by dots: header (token type specified, always JWT), payload (contains information about the user like roles for example) and signature (contains the encryption public key, configurable). The server validates the token based on it's signature first. A third-party Auth server is used for that.
* The server extracts the user information from the token and validates it by checking the database.
* The server then proceeds to check the roles of the user and compare them to the minimum required roles of the resource that the user is trying to access.
* The server returns or not the resource based on the above checks.
<br>

### Workflow diagram
<div align="center">[[images/oauth2.png]]</div>

### Frontend
The Frontend module is the one requesting resources from the Backend. It is the Frontend's responsibility to store the tokens and add them to the http request. For Ader, the tokens are stored in local storage. The login component sends a request to `oauth/token`, which returns a token that is placed in local storage. It is worth mentioning that requests are sent with the token appended as a <b>request param</b> and is not placed in the Authorization header. Thus, a typical request looks like this:
<br>
`http://host:port:/...?access_token=...`
<br>
If an access token is not provided in the request, the Backend considers the user to be <b>anonymous</b>.
<br>
Components that have restrictions based on authentication or roles make use of guards. Ader has 2 guards: AuthGuard and RoleGuard. AuthGuard allows the user to access a route only if the user is authenticated. RoleGuard allows the user to access the route only if the user has the required role.
<br>
<br>
<b>Anonymous</b> users can view offers and profiles but cannot place bids, create offers or change offer statuses.
<br>
<b>Influencers</b> can view offers and profiles and also place bids. They can change offer status only if they are assigned to it.
<br>
<b>Advertisers</b> can view offers and profiles but cannot place bids. They can change the offer status only if they are the author. They can also create new offers.