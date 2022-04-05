# Page is a Work In Progress
# Using OpenID Connect

OpenID Connect is an authentication layer on top of OAuth 2.0 framework. Major authentication providers like Google and Azure already have support for it.

## Setting up UI authentication
For the following process, we are using [Auth0](https://auth0.com) as an authentication provider.
### Prerequisites
1. A provider which supports OpenID Connect Authorization Code Flow
2. Network connectivity with provider
3. Administrative account on FOSSology
### Registering application
1. Signup with Auth0 and add a new application as "Regular Web App":
    ![image](https://user-images.githubusercontent.com/18077542/161728305-1a16bcc5-80c0-4095-b1fe-7994358619d9.png)
2. Goto application "Settings" and fill out basic information.
    ![snap](https://user-images.githubusercontent.com/18077542/161729255-f2884202-73e0-4606-9722-5a1281468a77.png)
3. Add "Application Login URI" and "Allowed Callback URLs" to point to your FOSSology homepage.
    ![snap](https://user-images.githubusercontent.com/18077542/161729895-f99f4c44-d0a1-40fc-871b-2391088054a7.png)
4. Add the server domain to "Allowed Web Origins" and "Allowed Origins (CORS)".
5. Under application setting, goto bottom in Advance Settings and make sure "Authorization Code" Grant Type is checked.
    ![snap](https://user-images.githubusercontent.com/18077542/161731593-90af2023-1607-4705-845f-dd4c4b153ee7.png)
### Configure FOSSology
1. Login to FOSSology and head over to "Admin > Customize".
2. Find following fields and fill them.
  - OIDC App Name: The name shown on login button.
  - OIDC Client Id: "Client ID" from Auth0
  - OIDC Secret: "Client Secret" from Auth0
  - Redirect URL: This will be the callback URL (the URL where app is hosted)
  - OIDC Discovery URL: Available under "Advanced Settings > Endpoints" as "OpenID Configuration".
    ![snap](https://user-images.githubusercontent.com/18077542/161733475-64beee1c-b749-4de7-8ec1-379559bbf52b.png)
3. Hit "Update" to save the changes. FOSSology will try to pull other URLs from the Discovery URL. Make sure all fields are filled.
  - "Logout URL" is optional and is used to redirect user once they logout.
    ![snap](https://user-images.githubusercontent.com/18077542/161736333-15772779-7bd3-4796-839a-100ed684744a.png)
### Test login
1. Create a user in Auth0 under "User Management".
2. Create user with the username as email entered in Auth0.
  - The current authentication mechanism gets the email of user from auth provider and create a session for the user with same username.
3. Logout if you are currently logged in and there should be additional button "Login with (OIDC App Name)" like bellow.
    ![snap](https://user-images.githubusercontent.com/18077542/161737106-df6a5a5a-84e0-4dde-93aa-53c1e8b7a702.png)
4. Try to login with the new button. If there are any errors, they will be mentioned at the message space in UI.
### Disabling username-password login
Once OIDC login is setup on the instance, the password based login can be disabled.
1. Open the `/etc/fossology/fossology.conf` or `/usr/local/etc/fossology/fossology.conf` file.
2. Find the `[AUTHENTICATION]` section and modify `provider` to `external`.
  - Doing so, users will no longer be allowed to use their passwords for login.
3. To revert, simply change the value of `provider` to `password`.

## Setting up REST API authentication