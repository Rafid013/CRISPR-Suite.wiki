### POST: /user/api/signup/

Allows the user to sign up.

**_Parameters:_**
* username: The username that will be used by the user
* email: The email of the user
* password: Password that will be used by the user

**_Status Codes:_**
* 201: Sign up successful, an account verification mail will be sent to the user
* 403: Invalid username or email or insufficient parameters supplied


