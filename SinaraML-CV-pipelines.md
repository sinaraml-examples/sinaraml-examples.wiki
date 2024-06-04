# classification_rest

Please read [Known Issues](https://github.com/4-DS/sinara-tutorials/wiki/Sinara-ML-Known-issues) to address inconvenience that you can experience while running pipelines.

## 1. Data Load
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
2. Run step:
```
python step.dev.py
```
## 3. Model Train
2. Run step:
```
python step.dev.py
```
## 4. Model Pack
2. Run step:
```
python step.dev.py
```
## 5. Model Eval
2. Run step:
```
python step.dev.py
```
## 6. Model Test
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
4. Enter repository url to push image to (enter "local" to use local docker repository on machine where docker is installed)
5. When docker build command finishes running it will output a model image name