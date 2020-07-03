
**Problem1: Use the use case in the class: a.Add more Dense layers to the existing code and check how the accuracy changes**

Solution: Initially imported basic libraries from keras and pandas and imported diabetes dataset available then using train_test_split segregated test data and train data. Created model named sequential which is linear stack of layers then added multiple hidden layers and an output layer then compiled the model before training and trained the model. At the end checked the description and evaluation performance metrics known as accuracy. Below is the screenshot of working code and output.


![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ML-1/Screesshots/task1code.PNG)

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ML-1/Screesshots/task1output.PNG)


The accuracy has been increased by adding additional hidden layers to the model

**Problem2:Change the data source to Breast Cancer dataset available in the source folder and make required changes**

Solution: Done same process as above task but here used cancer dataset where we are predicting if patient has Malignant (M) or Benign (B) cancer as this values are categorical values using LabelEncoder converting them to numericals and creating model and evaluating performance using accuracy score. Below is screenshot of working code and output result.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ML-1/Screesshots/task2code.PNG)

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ML-1/Screesshots/task2output.PNG)



**Problem3.Normalize the data before feeding the data to the model and check how the normalization change your accuracy**

Solution: This task is similar to task2 but here we normalized the data using StandardScaler method and feeded that data to the model to predict.Accuracy score has been increased by normalizing the data. Below is the screenshot of working code and output results.

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ML-1/Screesshots/task3code.PNG)

![](https://github.com/HarikaGurram/PythonDeepLearning/blob/master/ML-1/Screesshots/task3output.PNG)


Accuracy score has been increased by performing normalization to the dataset.