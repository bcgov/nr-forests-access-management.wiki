# Purpose

Figuring out how to use an OIDC client is tricky. It's useful to have a manual process to sanity-check that your configuration is working before (or while) coding an application to integrate with Cognito.

# Steps to test an OIDC Client

## Getting the Authorization Code

1. Use the [OIDC Debugger](https://sso-playground.apps.gold.devops.gov.bc.ca/) app
2. In the flow, select "Authorization Code"
3. In "Configuration Parameters", for "Authorization Url" select "https://fam-user-pool-mature-mole-domain.auth.ca-central-1.amazoncognito.com/authorize" (replace "fam-user-pool-mature-mole-domain" with the Cognito Domain of your user pool, if necessary).
4. In "Configuration Parameters", for "Token Url" use the same URL as the "Authorization Endpoint" but switch "/authorize" to "/token" (example: https://fam-user-pool-mature-mole-domain.auth.ca-central-1.amazoncognito.com/token).
5. In "Request Authorization Code", for "Client ID" enter the client ID of your OIDC client in Cognito.
6. In "Request Authorization Code", for "Redirect URL" enter the OIDC debugger URL ("https://sso-playground.apps.gold.devops.gov.bc.ca/"). It should be there by default.
7. In "Request Authorization Code", for "Scope" you can put "openid email profile". By default "openid" is there.
8. Click "Login". This will initiate a login flow and eventually redirect you back to the OIDC debugger.
9. The id token and access token will be available from the dropdown. It also has the decoded version and raw version.
<img width="1524" alt="Screen Shot 2024-08-22 at 4 53 23 PM" src="https://github.com/user-attachments/assets/1e366ca8-49d2-49b5-a355-cd4f14548db0">
<img width="595" alt="Screen Shot 2024-08-22 at 4 55 17 PM" src="https://github.com/user-attachments/assets/23c53066-b573-4ec4-b3d9-60ab8b0ad350">


## Inspecting the tokens

1. To inspect the access token, copy the text in the "access_token" window over to the [auth0 JWT debugger](https://jwt.io/) tool.
2. Don't inspect the refresh token. It's not meant to be human readable.
3. To inspect the ID token, you have to get it from the developer tools in your browser. In Chrome, under "Network" the last request will be "token" and the response will be JSON that includes the encoded ID token. You can copy that text and put it into the [auth0 JWT debugger](https://jwt.io/) tool.

# Troubleshooting

* Your OIDC client is configured in Cognito. In order to use [OIDC Debugger](https://sso-playground.apps.gold.devops.gov.bc.ca/) the URL of the debugger must be configured as a valid redirect for your OIDC client. That's OK in a DEV environment, but don't leave your client in that configuration in production.
* If you are redirecting back to an API or another public URL (i.e. something other than OIDC Debugger), that URL must be configured in Cognito as one of your valid redirect URLs.
* In case of the OIDC Debugger is not available, to get and inspect an OIDC token, you can manually follow these steps (for the specific application client):
  1. From browser, follow the login flow: for example - 

     ILCR app client: 
     
     <code>https://[AWS_COGNITO_DOMAIN, for example: lza-dev-fam-user-pool-domain.auth.ca-central-1.amazoncognito.com]/oauth2/authorize response_type=code&client_id=[SUPPLY_ILCR_COGNITO_CLIENT_ID]&redirect_uri=[COGNITO_CONFIGURED_REDIRECT_URL]</code>

     (Once successfully authenticated from IDP, the browser will have the 'code'; copy this code)

  2. Obtain token from CURL: for example -

     <code>curl -X POST https://[AWS_COGNITO_DOMAIN, for example: lza-dev-fam-user-pool-domain.auth.ca-central-1.amazoncognito.com]/oauth2/token \
	-H "Content-Type: application/x-www-form-urlencoded" \
	-d "grant_type=authorization_code" \
	-d "client_id=[SUPPLY_ILCR_COGNITO_CLIENT_ID]" \
	-d "code=[CODE_FROM_STEP_1]" \
	-d "redirect_uri=[COGNITO_CONFIGURED_REDIRECT_URL]" | jq -r '.access_token'</code>

     (If your CURL is correct, you will get back the token and be able to use it in the request header)
