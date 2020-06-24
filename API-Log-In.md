### POST: /user/api/login/

Allows the user to log in.

**_Parameters:_**
* username: Username of the user
* password: Password of the user

**_Status Codes:_**
* 200: Log in successful, a generated token will be sent to the client. This token must be used for all other requests that requires the user to be logged in. For example:

        {
           "token": "a0f23d5e36fcb7e6a6a5533aca2c68ea1f7a287b"
        }

* 400: Unable to log in with provided credentials