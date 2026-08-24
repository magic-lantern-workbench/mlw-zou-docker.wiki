To obtain an authorization token for the Zou REST API (the backend engine for Kitsu), you must make a form-encoded POST request to the _/api/auth/login_ endpoint using your user credentials. The API will return a JSON Web Token (JWT) as an access_token, which you must include in the Authorization header of all future requests.

# Request an Access Token

Send a POST request to your Zou server's login endpoint. You can use curl in your terminal to execute this request:

`````
curl -X POST <your_server_address>/api/auth/login \
     -d "email=<your_email>&password=<your_password>"
`````