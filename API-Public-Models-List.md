### GET: prediction_models/api/public_models/

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
No parameters are required.

**_Status Codes:_**
* 200: A list of public prediction models has been received successfully. A JSON response is also sent with the status code. For example:

        [
             {
                  "pk": 23,
                  "model_type": 1,
                  "model_name": "1234",
                  "used_for_prediction_count": 0,
                  "recent_running_time": "2020-06-24T10:41:27.486059Z",
                  "creation_time": "2020-06-24T10:41:27.486118Z"
             },
             {
                  "pk": 24,
                  "model_type": 2,
                  "model_name": "qwerty",
                  "used_for_prediction_count": 0,
                  "recent_running_time": "2020-06-24T10:41:51.493774Z",
                  "creation_time": "2020-06-24T10:41:51.493814Z"
             }
        ]
Here pk is the model id of each model, model_type can be 1, 2 or 3 (1 = CRISPRpred, 2 = CRISPRpred++, 3 = CRISPRpred(SEQ)), used_for_prediction_count denotes how many times this model has been used for prediction and recent_running_time holds the time it was last used for prediction

* 401: The token is invalid (user is not logged in or signed up)