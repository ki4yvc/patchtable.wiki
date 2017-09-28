# User Authorization
`POST /oauth/token`

This endpoint is used to authenticate a user and return an access token. 

Request JSON - 
```
{
    "grant_type": "password",
    "client_id": "3",
    "client_secret": "XXXXXXXXXXX",
    "username": userNameText,
    "password": passwordText,
    "scope": ""
}
```
Example Response -
```
{
  "token_type": "Bearer",
  "expires_in": 31536000,
  "access_token": "XXXXX",
  "refresh_token": "XXXXXX"
}
```