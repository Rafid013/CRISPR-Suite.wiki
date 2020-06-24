### POST: prediction_models/api/<model_id>/predict/

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
* model_id: The id of the model that will be used for prediction (id should be cp, cpp or cps if pre-trained models is to be used for prediction)
* prediction_file: The data file (comma separated value) that will be used for prediction.

**_Status Codes:_**
* 202: Request for prediction accepted
* 401: The token is invalid (user is not logged in or signed up)
* 404: Model with the given id not found