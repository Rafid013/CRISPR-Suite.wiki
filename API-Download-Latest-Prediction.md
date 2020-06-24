### GET: prediction_models/api/<model_id>/download/

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
* model_id: The id of the model whose latest predictions will be downloaded

**_Status Codes:_**
* 200: Prediction file successfully received. This status code is accompanied by a Content-Disposition header that holds the file
* 401: The token is invalid (user is not logged in or signed up)
* 404: Model does not exist or prediction file does not exist