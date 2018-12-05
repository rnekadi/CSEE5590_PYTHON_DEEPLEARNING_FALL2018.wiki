### Python Programming Lab 4

 
### Lab ID:14

Student ID: 20 

Student Name : Raju Nekadi . 


Student ID: 19 

Student Name: Sneha Mishra

### Github Link:

### Video Link:  

### Introduction:  

To apply CNN, LSTM and RNN on text and image datasets for Text and Image Classification. 

### Objective: 
 
Implementing the Text Classification using the CNN Model on text dataset. 

### Approaches:

For Text Classification using CNN we have used the Positive and Negative Polarity datasets.First of all we have loaded preprocessed polarity data from files, split the data into words and generate labels and returns vectors, labels, vocabulary, and inverse vocabulary.

Split the processed data into train and test for our model. 

The setup the CNN Model using Embedding of Size 256 using the vocabulary we created. We have set 3 convolutional layers  of filter size 3 4 5 ,3 MaxPool layer, Relu activation function and then compile our model using Adam optimizer. Perform Model fitting on train data and evaluated the model score and accuracy.

Also plotted the Loss and Accuracy on graph. The detailed explanation given below in workflow section.
  

### Workflow:  

Fist of all loaded the preprocessed file and extracted the input vectors, labels, vocabulary, and inverse vocabulary using the data_helprs.py file.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/data_helper.png)

Train and Test Data Creation 

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/CNN_TEST_TRAIN.png)

Creating Model , adding the Embedding CONV2D,MaxPool and Compile the model.


![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/CNN_COMPILE.png) 


Fitting the Model on train data and train it . Calculated the accuracy and score and plot loss and accuracy on graph.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/CNN_FIT.png)

This concludes our workflow.

### Dataset:  

http://www.cs.cornell.edu/people/pabo/movie-review-data/

### Parameters:  
None

### Evaluation: 
 
After  running the model for the for 20 Epochs, batch size of 80 and dropout of 50%  we got the got the score and accuracy of 72% and 75% respectively.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/CNN_MODEL.png)

### Conclusion:

CNN Model is very good for Text Classification.   

### Objective:
Implementing the Text Classification using the LSTM Model on text dataset.

### Approaches:
For Text Classification using CNN we have used the Positive and Negative Polarity datasets.First of all we have loaded preprocessed polarity data from files, split the data into words and generate labels and returns vectors, labels, vocabulary, and inverse vocabulary.

Split the processed data into train and test for our model.

The setup the LSTM Model using Embedding. Add the LSTM layer of 100 with dropout 20% .Added the Dense of size 2 and activation used is sigmoid . Compile model using adam optimizer Perform Model fitting on train data and evaluated the model score and accuracy.

Also plotted the Loss and Accuracy on graph. The detailed explanation given below in workflow section.
 
### Workflow:  

Fist of all loaded the preprocessed file and extracted the input vectors, labels, vocabulary, and inverse vocabulary using the data_helprs.py file.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/data_helper.png)

Train and Test Data Creation 

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/LSTM_TEST_TRAIN.png)

Creating model, Embedding, Adding LSTM Layer Dense layer and compiling using adam optimizer.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/LSTM_COMPILE.png)


We fitted the model on train data and train it . Calculated the accuracy and score and plot loss and accuracy on graph.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/LSTM_FIT.png)


This Concludes our workflow.


### Dataset:  

http://www.cs.cornell.edu/people/pabo/movie-review-data/

### Parameters:  
None

### Evaluation: 

After  running the model for the for 20 Epochs, batch size of 80 and dropout of 50%  we got the got the score and accuracy of 69% and 50% respectively.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/LSTM_MODEL.png)

### Conclusion:

LSTM Model gives average performance  for Text Classification as compared to CNN.   


### Objective:  
Comparing the LSTM and CNN Model Using above models.

### Comparison Results:  

From the above models we got below Accuracy and Loss plots.

### CNN LOSS and ACCURACY 

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/accuracy_cnn.png)


![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/loss_cnn.png)

### LSTM LOSS AND ACCURACY   

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/accuracy_lstm.png)

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/loss_lstm.png)

### Observations:  

* CNN has achieved good validation accuracy with high consistency , LSTM gave average performance but not consistent as CNN.
* LSTM model architecture is not for deployment in production .
* CNN outperformed LSTM in training time.