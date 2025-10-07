> [!WARNING]
> We are no IT-Security experts and the setup may include oversights. Please inform us if you think something is not right about the configuration.

## Overview

The api is secured using `OAuth2`. The development stack includes a keycloak instance with an example realm as a reference of how to setup the IDP. 

**DO NOT USE THE EXAMPLE KEYCLOAK CONFIGURATION IN PRODUCTION!**

On this page, we will summarize the most important configurations in order to get started. However, we will not explain how to setup keycloak in the first place and get it hardened for production.

> [!NOTE] 
> In this tutorial keycloak 26 is used. In other versions, settings may be called differently or set at a different time and/or place.

## Example Keycloak Setup

For production, Keycloak should be deployed separately. The TH1 backend is then configured to point to this external
service using these environment variables:

| Variable | Description |
| :--- | :--- |
| **`SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI`** | The URI of the external Keycloak realm (e.g., `https://idp.mycorp.com/realms/th1`). |
| **`TH1_SECURITY_AUTHORIZATIONURL`** | The Authorization Endpoint. Defines where the client application redirects the user to begin the OAuth flow. (Only required to allow auth within swagger UI)|
| **`TH1_SECURITY_TOKENURL`** | The Token Endpoint. Defines where the client application sends the authorization code to receive an access token. (Only required to allow auth within swagger UI)|
| **`SPRINGDOC_SWAGGERUI_OAUTH_CLIENTID`** | Prefills the client ID field inside the Swagger UI auth section with the configured client ID (Only required simplify auth within swagger UI)|

1. Inside the selected realm, create a new OpenID Connect (OIDC) Client
    - Choose an appropriate `Client ID`
    - Leave capability config with its default values
    - Insert URL and URIs according to your environment
    - Hit `Save`
2. Open the Client Details of your newly created client and add the following roles:
    - `read:converter`
    - `read:feedback`
    - `read:tablestructure`
    - `write:converter`
    - `write:feedback`
    - `write:tablestructure`
3. For easier role management you may now also create new composite roles and add selected previously defined roles to the new role
    - The example uses the following two roles with appropriate scopes
        - user: has all scopes
        - visitor: has `write:feedback`, `read:converter` and `read:tablestructure`
4. With this setup done, you may now create users and grant them access to the application by assigning them the appropriate roles