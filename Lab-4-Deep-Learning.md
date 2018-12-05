### Python and Deep Learning Programming Lab 4

 
### Lab ID:14

Student ID: 20 

Student Name : Raju Nekadi . 


Student ID: 19 

Student Name: Sneha Mishra

### Github Link:  

https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/tree/master/Lab4

### Video Link:  

https://youtu.be/KUsG7yV8oz0 

### Introduction:  

To apply CNN, LSTM and RNN models on text and image datasets for Text and Image Classification. 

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

### Objective: 

To apply CNN Model on Image Dataset.

### Approaches: 

For CNN model training and testing. I had used the small CFIR-10 dataset. CNN Model take input image for classification and follow it definitions.

We used the keras and Tensorflow as backend . Loaded the inbuilt CIFR-10 and created the CNN model with multiple Conv2D layer, Maxpooling and dropout layer.

Compile the model with loss categorical_crossentropy and optimizer rmsprop. Fitted the model on tain and test data for training. Calculated score and accuracy plotted same on graph.

### Workflow:  

First of all we have loaded the cifr-10 .The data, split between train and test sets,converts the vectors into 
binary class matrices.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/CIFR_TESTTRAIN.png)

Created and Compiled the model.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/CIFR_COMPILE.png)

Fitted the model on train and test. Calculated the score, accuracy and plot the graph for loss and accuracy.   

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/CIFR_FIT.png) 

This Concludes the workflow.

### Dataset:  
Used inbuilt dataset from 

https://www.cs.toronto.edu/~kriz/cifar.html

### Parameters:   
 
None

### Evaluation:   

With 15 Epoch and batch size 32 we will give accuracy of 71 percent. We can improve the accuracy with more epochs.

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/IMG_CNN.png)

### Conclusion:  

We can see from below loss and Accuracy graph CNN performs very well on image datasets.

**Accuracy:**

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/cifr_accuracy_lstm.png)

**Loss**

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab4/documentation/cifr_loss_lstm.png)

### References:  

https://medium.com/@ksusorokina/image-classification-with-convolutional-neural-networks-496815db12a8
https://towardsdatascience.com/recurrent-neural-networks-and-lstm-4b601dd822a5
https://medium.com/@sabber/classifying-yelp-review-comments-using-lstm-and-word-embeddings-part-1-eb2275e4066b