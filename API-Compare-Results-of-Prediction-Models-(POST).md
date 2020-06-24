### POST: prediction_models/api/compare/

**_Headers:_**
Authorization header that will hold the token value received during log in.

**_Parameters:_**
* model: List of model ids that will be compared. For including any of the pre-trained models (models provided by us) in the comparison list, use **cp**, **cpp** and **cps** as model id for CRISPRpred, CRISPRpred++ and CRISPRpred(SEQ) respectively

* prediction_file: The data that will be used for prediction by all the models during comparison. The data must be labeled in order to measure the models' performances (check this [link](https://github.com/Rafid013/CRISPR-Suite/wiki/File-Upload-Instructions) for instructions regarding data files)

* request_time: This is needed to keep track of the time a comparison of models was requested by the user

**_Status Codes:_**
* 200: Comparison request successful. It is now running
* 401: The token is invalid (user is not logged in or signed up)
* 406: More than 5 models are selected for comparison