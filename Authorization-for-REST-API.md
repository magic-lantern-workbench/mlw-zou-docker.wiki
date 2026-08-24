To obtain an authorization token for the Zou REST API (the backend engine for Kitsu), you must make a form-encoded POST request to the _/api/auth/login_ endpoint using your user credentials. The API will return a JSON Web Token (JWT) as an access_token, which you must include in the Authorization header of all future requests.

# Request an Access Token

Send a POST request to your Zou server's login endpoint. You can use curl in your terminal to execute this request:

`````
curl -X POST <your_server_address>/auth/login \
     -d "email=<your_email>&password=<your_password>"
`````

For example:

`````
curl -X POST http://localhost:5000/auth/login -d "email=admin@example.com&password=longersecret"
{"user":{"first_name":"Super","last_name":"Admin","email":"admin@example.com","phone":"","country":null,"contract_type":"open-ended","active":true,"archived":false,"last_presence":null,"desktop_login":"","totp_enabled":false,"email_otp_enabled":false,"fido_enabled":false,"preferred_two_factor_authentication":null,"shotgun_id":null,"timezone":"Europe/Paris","locale":"en_US","use_12_hour_clock":false,"display_date_format":"YYYY-MM-DD","data":null,"role":"admin","position":"artist","seniority":"mid","daily_salary":0,"has_avatar":false,"notifications_enabled":false,"notifications_slack_enabled":false,"notifications_slack_userid":"","notifications_mattermost_enabled":false,"notifications_mattermost_userid":"","notifications_discord_enabled":false,"notifications_discord_userid":"","is_bot":false,"is_guest":false,"expiration_date":null,"is_generated_from_ldap":false,"ldap_uid":null,"studio_id":null,"full_name":"Super Admin","id":"148f307a-c6eb-4376-9ef9-dbe6e7e27117","created_at":"2026-08-19T00:08:18","updated_at":"2026-08-19T00:08:18","type":"Person","departments":[]},"organisation":{"name":"Kitsu","hours_by_day":8.0,"has_avatar":false,"use_original_file_name":false,"timesheets_locked":false,"format_duration_in_hours":false,"hd_by_default":false,"chat_token_slack":"","chat_webhook_mattermost":"","chat_token_discord":"","dark_theme_by_default":false,"id":"f1d27ebf-ebfc-4597-8b55-e8efe71a53ec","created_at":"2026-08-19T00:17:17","updated_at":"2026-08-19T00:17:17","type":"Organisation"},"login":true,"access_token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVzaCI6ZmFsc2UsImlhdCI6MTc4NzU5NTI3NSwianRpIjoiZmI2YjQ2OTItOGE1MS00YTVhLWIwYzItZDA1ZjYzNzNlMzU4IiwidHlwZSI6ImFjY2VzcyIsInN1YiI6IjE0OGYzMDdhLWM2ZWItNDM3Ni05ZWY5LWRiZTZlN2UyNzExNyIsIm5iZiI6MTc4NzU5NTI3NSwiZXhwIjoxNzg4MjAwMDc1LCJpZGVudGl0eV90eXBlIjoicGVyc29uIiwicmVmcmVzaF9qdGkiOiI4Y2MzNDQ1Yy00YTJhLTQzZDEtOWMwNy05YWNiZTIwNDAxMWIifQ.RYlCDiAbslYCif9MkPwE_cTsCQNJ47iqqAdSMtGFWk4","refresh_token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJmcmVzaCI6ZmFsc2UsImlhdCI6MTc4NzU5NTI3NSwianRpIjoiOGNjMzQ0NWMtNGEyYS00M2QxLTljMDctOWFjYmUyMDQwMTFiIiwidHlwZSI6InJlZnJlc2giLCJzdWIiOiIxNDhmMzA3YS1jNmViLTQzNzYtOWVmOS1kYmU2ZTdlMjcxMTciLCJuYmYiOjE3ODc1OTUyNzUsImV4cCI6MTc4ODg5MTI3NSwiaWRlbnRpdHlfdHlwZSI6InBlcnNvbiJ9.x1J4Y187UAshz1XeTa9-TcHTAtYCxZBaMLsmRk4TjXA"}
`````
# Parse the Response

A successful login returns a 200 OK status and a JSON body containing your JWT:

`````
{
  ...
  "login": true,
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5..."
  ...
}
`````

# Use the Token in Future Requests

Save the access_token value. For every subsequent API call to secured endpoints, add an Authorization header formatted as "Bearer <your_access_token>".

Example GET request using the token:

`````
curl -X GET http://localhost:5000/data/projects/open \
     -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5..."
`````

# Managing Token Expiration

## Refresh

If your token expires, you can obtain a new one without re-entering credentials by hitting the _/auth/refresh_ endpoint.

## Logout

To invalidate your active session token safely, send a request to _/auth/logout_.