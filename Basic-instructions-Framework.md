To work with the Framework:

- Install the conda environment 
- _conda env create -f conda_env_gen.yml_

This should install an environment called tensorflow: check that it works with
_conda activate tensorflow_

- Add in your .bahrc
`function framework(){`
        `source env.sh L`
        `source source_project.sh`
`}`

- Set the correct path of the local repository L_REPO in the script user-env.sh 
- When you are in the folder sample-generator/Framework you can simply run the command _framework_ to set it up.

- Create a new network model with the command:
_new_model model_name_

After that you will find a file called model_name.py in the models directory

- Create a new configuration file with the command:
_new_conf conf_name_

You will find the configuration file in the folder cons with name conf_name.yaml

- The new execution is created with
new_exec model_name conf_name
Execution folder created. The id is random_id.

In the folder executions you will have a folder _random_id_model_name_conf_name_

- To train your network just digit _train random_id_
   - the script actually executed is Framework/engine/code/training_scripts/train_1.py
- The data have to be in the folder Framework/data
- To test your network just digit _test random_id_
   - the script actually executed is Framework/engine/code/test_scripts/test_1.py
- Postprocess with _postprocess random_id_
- Roc cuve of different executions: ROC _random_id2 random_id1_
The curves have been saved in subdir ROC_xxxxxx of visualization/.
