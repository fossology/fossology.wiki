# To use Fossology with a OpenID provider

Make sure, that you trust the OpenID Provider. In most cases it should be controlled by your authority, because otherwise users would be able to login with any already existing username in the Fossology database. 

***

## 1. Get the credentials from your OpenID Connect Identify Provider(e.g. Gitlab, ..)

Example Gitlab:
![image](https://user-images.githubusercontent.com/6639323/27686561-8f4862d4-5cd3-11e7-9788-47c07f0b14ee.png)
![image](https://user-images.githubusercontent.com/6639323/27686594-b58a952a-5cd3-11e7-85f0-4eaca5bccd5b.png)

## 2. Insert these credentials into your `/etc/local/etc/fossology/fossology.conf` file

[Here](https://docs.gitlab.com/ee/integration/openid_connect_provider.html) you can find the claims, that are available for Gitlab. The claim is in your fossology instance then used as username. The user has to exist already in Fossology to successfully authentificate. For Fossology it's important that you redirect to `?mod=auth`, otherwise it won't work
<pre>
[OPENID_CONNECT]
provider_url = gitlab.com
provider_name = Gitlab
client_id = cbea8587ae802c65a95d7abe3c9db97dc83000048edc7daad82124d77dde82b3
client_secret = 5edb5f38b5f9998c1278c4d5d78ffee35642936d9e3acc4cc5d30a437d3856fc
redirect_url = "http://fossology.example.com/repo?mod=auth"
claim = username
</pre>

## 3. On the Login page, the user should now see a "Login with PROVIDER_NAME" Button
![image](https://user-images.githubusercontent.com/6639323/27686980-5b2a9164-5cd5-11e7-8393-53e719de46d4.png)

## 4. There conditions are required for OpenID Connect to work
* The data of your OpenID Connect Provider was correctly inserted into the fossology.conf file
* The OpenID connect provider accepts the authentification of the user
* The fossology username is the same as the claim that was returned from the OpenID provider