### POST: prediction_models/api/create_model/

**_Headers:_** Authorization header that will hold the token value received during log in.

**_Parameters:_**
* model_type: The algorithm that will be used for model creation (use 1 for CRISPRpred, 2 for CRISPRpred++ and 3 for CRISPRpred(SEQ))
* model_name: The name you want to give for the model
* consent_for_file: If the training file provided can be used for research purposes (true or false)
* is_public: If the model that will be created will be available to other users (true or false)
* training_file: The csv file that will hold the training data (check this [link](https://github.com/Rafid013/CRISPR-Suite/wiki/File-Upload-Instructions) for instructions regarding data files)

**_Status Codes:_**
* 201: The model is created successfully
* 403: A model with the same name already exists for the user
* 406: Provided parameters are invalid 