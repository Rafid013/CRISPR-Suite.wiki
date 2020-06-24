### GET: prediction_models/api/<model_id>/results/

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
* model_id: The id of the model whose latest results will be downloaded. In this context, results mean ROC Curve, PR Curve, Accuracy, F1 Score, MCC Score etc. This is only available if the data that was used for prediction was labeled

**_Status Codes:_**
* 200: Download links received successfully. This status code is also accompanied by a JSON response that consists of the three download links of figures of the results. The JSON will look like-

        {
            "path_table": <link to performance metrics table>,
            "path_roc": <link to roc curve>,
            "path_pr": <link to pr curve>
        }

* 401: The token is invalid (user is not logged in or signed up)
* 404: Model does not exist or result does not exist