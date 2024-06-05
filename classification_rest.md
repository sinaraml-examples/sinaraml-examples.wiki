## Info
> [!IMPORTANT]  
> Please read [Known Issues](https://github.com/4-DS/sinara-tutorials/wiki/Sinara-ML-Known-issues) to address inconvenience that you can experience while running pipelines.  

Demonstration of an example of a quick-start cv pipeline for training a neural network model using the vanilla PyTorch framework.  

An example of cv pipeline for training a neural network classificator with a ResNet18 backbone on open data from the CIFAR10 dataset. The model is trained using CrossEntropyLoss, SGD optimizer and CosineAnnealingLR scheduler.  

Following example shows how to build a model serving pipeline from a raw dataset to a ML-Model docker container using BentoService with REST API.  
> [!WARNING]
> Creating new pipeline from examples are not recommended since examples can be outdated and use old version if the SinaraML Library. Please see [Creating New Pipeline Tutorial](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Creating-new-pipeline-tutorial)

## 1. Data Load
This step downloads a CIFAR10 dataset from the internet and converts it to SinaraML Archive that can be read by Apache spark later in efficient way. This step used to load external raw data to the platform and convert it to correct versioned store structure - SinaraML Archive.  

> [!IMPORTANT]  
> This step is not portable across platforms. In general, it needs to be rewritten for a specific instance of the platform.

To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/sinaraml-examples/classification_rest-data_load.git
cd classification_rest-data_load
```
2. Run step:
```
python step.dev.py
```
## 2. Data Preparation
This step checks and cleans the dataset, transforming the markup, divides dataset samples into train, valid and test, reviews and processes data from the the Data load step.  

To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/sinaraml-examples/classification_rest-data_prep.git
cd classification_rest-data_prep
```
2. Run step:
```
python step.dev.py
```
## 3. Model Train
This step trains a model using sets made by the data prep step.  

To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/sinaraml-examples/classification_rest-model_train.git
cd classification_rest-model_train
```
2. Run step:
```
python step.dev.py
```
## 4. Model Pack
This step packs model to a BentoService using BentoML library and SinaraML Library ONNX Artifacts.  

To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/sinaraml-examples/classification_rest-model_pack.git
cd classification_rest-model_pack
```
2. Run step:
```
python step.dev.py
```
## 5. Model Eval
This step tests the model loaded from bentoservice, builds metrics and graphs.  

To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/sinaraml-examples/classification_rest-model_eval.git
cd classification_rest-model_eval
```
2. Run step:
```
python step.dev.py
```
## 6. Model Test
This step tests the REST API from bentoservice.  

To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/sinaraml-examples/classification_rest-model_test.git
cd classification_rest-model_test
```
2. Run step:
```
python step.dev.py
```
## Model Image build
After running all 6 steps we are ready to build a docker image REST API.  
To build model image do the following:
1. SinaraML CLI should be installed
2. Create docker image for model service - execute:
```
sinara model containerize
```
3. Enter a path to bento service's model.zip inside your running dev Jupyter environment
![Bento service path](images/classification_rest_bento_path.png)
5. Enter repository url to push image to (enter "local" to use local docker repository on machine where docker is installed)
6. When docker build command finishes running it will output a model image name