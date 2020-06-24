### POST: prediction_models/api/<model_id>/delete/

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
* model_id: The id of the model that will be deleted

**_Status Codes:_**
* 200: Model deleted successfully
* 401: The token is invalid (user is not logged in or signed up)
* 403: The model does not exits or is not owned by the user