This wiki contains examples of SinaraML pipelines for ML and CV tasks.  
  
# Description of CV&ML Pipeline:      
CV or ML Pipeline is a sequence of steps that are performed to process data and train a machine learning model.                 
The main goal of CV&ML Pipeline is to automate and standardize the process of data processing and model training. The pipeline includes various stages such as data preprocessing, feature extraction, model training, performance evaluation, etc. Each step in the pipeline can be configured and optimized independently of others, making the pipeline flexible and scalable. This allows for efficient management of the entire process - automating and standardizing both data processing and model training. It also promotes repeatability and reproducibility of results, which is an important aspect in machine learning.
  
# Structure of CV Pipeline:     
  
<div align="center">  
  <img src="images/Structura_CV_Pipeline.png" width="500"/>  
  <div>&nbsp;</div>  
  <div align="center">  
    <b><font size="3">High Concept Binary CV-Pipeline</font></b>  
  </div>  
  <div>&nbsp;</div>  
</div>  
  
# Description of CV-Pipeline steps  
## **Data_load**  
Data_Load is a component of the CV Pipeline, which is responsible for uploading data to the SinaraML Storage. It performs two main tasks: uploading external raw data to the platform to convert it into the correct versioned storage structure.  
When uploading data, CV Pipeline extracts this data and prepares it for further processing. This includes converting data formats, converting markup.      
This data can be obtained from various sources, such as files, databases, or APIs. After obtaining data it converted to the correct storage structure, taking into account the versioning requirements. This ensures that the data is saved and available for later analysis and use.  
In general, CV Pipeline plays an important role in the data processing, ensuring that it is properly loaded and converted into a versioned analytical storage structure. This allows effective data management and provides a reliable basis for subsequent analysis and use of information.  
_____________________________________________  
## **Data_prep**  
At the CV Pipeline Data_Prep step, the data is carefully analyzed and processed to ensure its quality and suitability for future use. This process does the following:  
1. Validation: The dataset is checked for errors or inconsistencies. For example, it checks whether there are negative coordinates or omissions in the markup. If such problems are found, they are fixed or deleted.      
2. Markup conversion: If the data markup requires changes or additions, it is converted accordingly. For example, you may need to reclassify objects or add new labels.      
3. Separation of samples: The data set is divided into separate subsets: training, validation and testing datasets. The training set is used to train the model, the validation set is used to set up hyperparameters and evaluate the performance of the model during training, and the test set is used for the final evaluation of the model after training.       
4. Data viewing and processing: Visual data analysis allows you to get an idea of the characteristics of a dataset. For example, class distribution histograms are built to assess class balance and identify possible problems. It may also be useful to consider visual markup examples to better understand the data and possible challenges when training the model.       
_____________________________________________  
## **Model_train**  
At this step, the model is trained using the training and validation datasets created at the data_prep component step.  
To transfer to the following components, weights from the last epoch and the epoch with the best metric are copied. We also copy one of the images of the validation dataset to the directory with the trained model for subsequent tests.      
_____________________________________________  
## **Model_pack**  
CV Pipeline can follow the following main scenarios: Binary or REST.     
**Binary** is a scenario in which the model is passed "as is", that is, in the format in which it was trained.      
For example, if the model was trained using the Torch framework, it will be passed in a format compatible with that framework. In this scenario, no model transformation occurs before execution, and it is used in its original form.      
**REST** is the preferred scenario in which the model is wrapped as a BentoService, which provides REST-API functionality.       
This scenario simplifies the integration of the model into existing systems and allows developers to use the model by calling API methods and passing data for processing.
_____________________________________________  
## **Model_eval**  
This stage of the CV Pipeline Model_Eval provides testing of the model, evaluating its performance, saving predicates for further analysis, and visualizing the results using metrics and graphs.     
_____________________________________________  
## **Model_test**  
At this stage, CV Pipeline Model_Test is testing the packaged BentoArchive, which contains inference files and other necessary artifacts.  
It may contain several tests:  
1. Comparison of artifacts before and after BentoArchive packaging by hash  
2. Comparison of the inference results on the test image through the trained model before and after packaging in BentoArchive  
