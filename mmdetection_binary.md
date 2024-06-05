## Info
> [!IMPORTANT]
Please read [Known Issues](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Known-issues) to address inconvenience that you can experience while running pipelines. 


Demonstration of an example of a quick-start cv pipeline for training a neural network model using the mmdetection framework.


Binary Serving assumes that BentoService with model artifact files only will be created. REST API of that bentoservice will be not usable.


An example of cv pipeline for training a neural network detector from the mmdetection framework (YoloX) on open data from the COCO dataset.
The model is trained on a part of the COCO validation dataset - for the following types of objects: "person", "bicycle", "car", "motorcycle", "bus", "truck".<br>
For a quick start of training, only the validation part of the COCO dataset is used, due to its small size (~1GB).


Following example shows how to build a model serving pipeline from a raw dataset to a ML-Model docker container *without* REST API.<br>ML-pipeline is based on SinaraML Framework and tools. Created docker image will contain only bentoservice artifacts - BentoArchive.


Pipeline includes 5 steps, which must be run sequentially:
1. Data Load
2. Data Preparation
3. Model Train
4. Model Pack
5. Model Eval

> [!WARNING]
> Creating new pipeline from examples are not recommended since examples can be outdated and use old version if the SinaraML Library. Please see [Creating New Pipeline Tutorial](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Creating-new-pipeline-tutorial)

## 1. Data Load
This step downloads a COCO-dataset from the internet and converts it to SinaraML Archive that can be read by Apache spark later in efficient way<br>
This step used to load external raw data to the platform and convert it to correct versioned store structure - SinaraML Archive<br>
_This step is not portable across platforms. In general, it needs to be rewritten for a specific instance of the platform._<br>
To run the step do:
1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_binary-data_load.git
    cd obj_detect_binary-data_load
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
    git clone --recursive https://github.com/4-DS/obj_detect_binary-data_prep.git
    cd obj_detect_binary-data_prep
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
    git clone --recursive https://github.com/4-DS/obj_detect_binary-model_train.git
    cd obj_detect_binary-model_train
    ```
2. Run step:

    ```
    python step.dev.py
    ```
## 4. Model Pack
This step packs model to a BentoArchive using BentoML library and SinaraML Library Binary Artifacts.<br>
To run the step do:<br>

1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_binary-model_pack.git
    cd obj_detect_binary-model_pack
    ```
2. Run step:

    ```
    python step.dev.py
    ```


## 5. Model Eval
This step tests the model loaded from BentoArchive, builds metrics and graphs.<br>
To run the step do:<br>

1. Clone git repository:

    ```
    git clone --recursive https://github.com/4-DS/obj_detect_binary-model_eval.git
    cd obj_detect_binary-model_eval
    ```
2. Run step:

    ```
    python step.dev.py

## Model Image build
After running all 5 steps we are ready to build a docker image without REST API. So the model image will act as an archive which holds the bento service with artifacts, which we can later extract and use.<br>
To build model image do the following:
1. SinaraML CLI should be installed
2. Create docker image for model service - execute:
```
sinara model containerize
```
3. Enter a path to bento service's model.zip inside your running dev Jupyter environment
   ![Bento service path](https://raw.githubusercontent.com/MrLIk/sinaraml_examples_wiki/main/images/get_bentoservice_path_from_model_pack.png "runinfo.json")
5. Enter repository url to push image to (enter "local" to use local docker repository on machine where docker is installed)
6. When docker build command finishes running it will output a model image name

## Extract Artifacts from model image
To extract artifacts from image to a folder on host system, run:<br>
```
sinara model extract_artifacts
```
When asked give docker image's full name with tag and path where to place extracted artifacts<br>