## Info
> [!IMPORTANT]
> Please read [Known Issues](https://github.com/4-DS/sinara-tutorials/wiki/Sinara-ML-Known-issues) to address inconvenience that you can experience while running pipelines. 


Demonstration of an example of a quick start cv pipeline for training a neural network model using the mmdetection framework. 


REST Serving assumes that BentoService with model artifacts and REST API will be created. REST Serving tutotial based on the Binary Serving tutorial first 3 steps (data_load, data_prep and model_train) are almost common.

> [!WARNING]
> Creating new pipeline from examples are not recommended since examples can be outdated and use old version if the SinaraML Library. Please see [Creating New Pipeline Tutorial](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Creating-new-pipeline-tutorial)


## 1. Data Load
This step downloads a COCO-dataset from the internet and converts it to SinaraML Archive that can be read by Apache spark later in efficient way<br>
This step used to load external raw data to the platform and convert it to correct versioned store structure - SinaraML Archive<br>
_This step is not portable across platforms. In general, it needs to be rewritten for a specific instance of the platform._<br>
To run the step do:
1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_rest-data_load.git
    cd obj_detect_rest-data_load
    ```
2. Run step:

    ```
    python step.dev.py
    ```
## 2. Data Preparation
This step checks and cleans the dataset, transforming the markup, divides dataset samples into train, valid and test, reviews and processes data from the the **Data load** step.<br>
To run the step do:
1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_rest-data_prep.git
    cd obj_detect_rest-data_prep
    ```
2. Run step:

    ```
    python step.dev.py
    ```
## 3. Model Train
This step trains a model using sets made by the data prep step.<br>
To run the step do:<br>

1. Clone git repository:
    ```
    git clone --recursive https://github.com/4-DS/obj_detect_rest-model_train.git
    cd obj_detect_rest-model_train
    ```
2. Run step:

    ```
    python step.dev.py
    ```
## 4. Model Pack
This step packs model to a BentoService using BentoML library and SinaraML Library ONNX Artifacts.<br>
To run the step do:<br>

1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_rest-model_pack.git
    cd obj_detect_rest-model_pack
    ```
2. Run step:

    ```
    python step.dev.py
    ```


## 5. Model Eval
This step tests the model loaded from bentoservice, builds metrics and graphs.<br>
To run the step do:<br>

1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_rest-model_eval.git
    cd obj_detect_rest-model_eval
    ```
2. Run step:

    ```
    python step.dev.py

## 6. Model Test
This step tests the REST API from bentoservice.<br>
To run the step do:<br>

1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_rest-model_test.git
    cd obj_detect_rest-model_test
    ```
2. Run step:

    ```
    python step.dev.py

## Model Image build
After running all 6 steps we are ready to build a docker image REST API.

To build model image do the following:
1. SinaraML CLI should be installed
2. Create docker image for model service - execute:
```
sinara model containerize
```
3. Enter a path to bento service's model.zip inside your running dev Jupyter environment
   ![Bento service path](https://raw.githubusercontent.com/4-DS/sinara-tutorials/main/images/get_bentoservice_path_from_model_pack.png "runinfo.json")
5. Enter repository url to push image to (enter "local" to use local docker repository on machine where docker is installed)
6. When docker build command finishes running it will output a model image name

## Infra Validation
TODO: run model service container and call REST method from python test file

## How to create your own pipeline
To create your own pipeline please read [Creating New Pipeline Tutorial](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Creating-new-pipeline-tutorial)