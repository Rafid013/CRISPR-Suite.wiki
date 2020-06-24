### GET: prediction_models/api/compare_results/

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
No parameters are required.

**_Status Codes:_**
* 200: Download links received successfully. This status code is also accompanied by a JSON response that consists of the three download links of figures of the results. The JSON will look like-

        {
            "path_table": <link to performance metrics table>,
            "path_roc": <link to roc curve>,
            "path_pr": <link to pr curve>
        } 
* 401: The token is invalid (user is not logged in or signed up)
* 404: Comparison result does not exist