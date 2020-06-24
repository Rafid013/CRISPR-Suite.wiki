### POST: /user/api/logout/

Allows the user to log out.

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
No parameters are required.

**_Status Codes:_**
* 200: Successfully logged out
* 401: The token sent is invalid (Maybe the user has already logged out or the token simply does not exist)
