## Info
> [!IMPORTANT]
Please read [Known Issues](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Known-issues) to address inconvenience that you can experience while running pipelines.  

Following example shows how to build a model serving pipeline from a raw dataset to a ML-Model docker container with REST API.<br>ML-pipeline is based on SinaraML Framework and tools.<br> 
This example ML-model calculates house median price. Based on open data sample.<br>
Example pipeline includes 5 steps, which must be run sequentially:
1. Data Load
2. Data Preparation
3. Model Train
4. Model Evaluation
5. Model Test

> [!WARNING]
> Creating new pipeline from examples are not recommended since examples can be outdated and use old version if the SinaraML Library. Please see [Creating New Pipeline Tutorial](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Creating-new-pipeline-tutorial)

## 1. Data Load
This step downloads a csv-dataset from the internet and converts it to partitioned parquet files that can be read by Apache spark later in efficient way<br>
To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/4-DS/house_price-data_load.git
cd house_price-data_load
```
2. Run step:
```
python step.dev.py
```
## 2. Data Preparation
This step splits the dataset into train, test and evaluation sets using partitioned parquets made by the data load step<br>
To run the step do:
1. Clone git repository:
```
git clone --recursive https://github.com/4-DS/house_price-data_prep.git
cd house_price-data_prep
```
2. Run step:
```
python step.dev.py
```
## 3. Model Train
This step 
- Trains a GradientBoostingRegressor model on the train set made by the data prep step
- Packs model to a BentoService using BentoML library<br>

To run the step do:<br>

1. Clone git repository:
```
git clone --recursive https://github.com/4-DS/house_price-model_train.git
cd house_price-model_train
```
2. Run step:
```
python step.dev.py
```
## 4. Model Evaluation
This step checks quality of the model made by the model train step<br>
To run the step do:<br>

1. Clone git repository:
```
git clone --recursive https://github.com/4-DS/house_price-model_eval.git
cd house_price-model_eval
```
2. Run step:
```
python step.dev.py
```
## 5. Model Test
This step checks that bento service's REST-API (made by model train step) is working properly before it will be built into a docker image<br>
To run the step do:<br>

1. Clone git repository:
```
git clone --recursive https://github.com/4-DS/house_price-model_test.git
cd house_price-model_test
```
2. Run step:
```
python step.dev.py
```

## Model Image build
After running all 5 steps we are ready to build a docker image with REST API. To build do the following:
1. SinaraML CLI should be installed
2. Create docker image for model service - execute:
```
sinara model containerize
```
3. Enter a path to bento service's model.zip inside your running dev jupyter environment
4. Enter repository url to push image to (enter "local" to use local docker repository on machine where docker is installed)
5. When docker build command finishes running it will output a model image name which we'll run
6. Execute docker run command with the image name from previous step.<br>Ensure that 5000 port is free on the host system or you can choose your own port that REST Service will be available at:
```
docker run -p 0.0.0.0:5000:5000 %model_image_name%
```
7. Swagger UI of the model should be available at http://127.0.0.1:5000

## How to create your own pipeline
To create your own pipeline please read [Creating New Pipeline Tutorial](https://github.com/4-DS/sinara-tutorials/wiki/SinaraML-Creating-new-pipeline-tutorial)