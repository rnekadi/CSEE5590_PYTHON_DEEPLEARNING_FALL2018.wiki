
# CS5590  Python and Deep Learning Programming - Lab Assignment 3 . 

### Team Id: 14 . 

### Member 1: Raju Nekadi     				
### Class Id: 20					            

### Raju’s GitHub Link:   

https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3 . 

### Video Link:   
https://youtu.be/7OX3JXoEXfs

### Introduction:    

In Lab3, we will be using using the Deep Learning framework like Keras,Tensorflow and Tensorboard for Linear and Logistic Regression Model Analysis.


### Objective: 
The objective for the first problem is analyse the Linear Regression Model on any Sample given Dataset.

Show the graph in TensorBoard
Plot the loss and then change the below parameter and report your view how the result changes in each case
    a.learning rate
    b.batch size
    c.optimizer
    d.activation function


### Approaches:

In order to implement the Linear Regression model we have take Abalone Dataset from UCI Data Repository.
Using this dataset we can predict the age of abalone from physical measurement.
We have used the various Deep Learning libraries and packages like Keras,Tensorboard, optimizer and Activation functions to evaluate the model.

More details are given in workflow section.

### Datasets:

https://archive.ics.uci.edu/ml/datasets/abalone


### Workflow:
A. Loaded the dataset and creating the Panda dataframe.  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_1.png) . 


B.Created the Age Column in abalone_data panda dataframe.  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_2.png)


C. Feature Statistic on given dataset   
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_3.png)

 


As we can see all the Features are Numeric except Sex.
No Missing Data present.

D. Creating X,Y train and validation dataframe.  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_4.png)


E. Normalizing the train and validation dataframe.  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_5.png)



F. Model Definition
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_6.png)

G. Defining the Number Epoch , batch size and defining  tensorboard logic for graph.  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_7.png)



H. Fit the Model and calculating the Train and validation score .  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_8.png)



I.At the last we have plotted the loss graph  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_9.png) . 
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_10.png)


        


### Evaluation:  

In order to evaluate the  we run our programme ate get the train loss statistics.
As we can see below for RMSprop optimizer, epoch=800 and batch size=128 and learning rate of 0.004 we got the minimum train loss. 
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_11.png)


Similarly changed the optimizer ,batch size activation function and learning rate and evaluated the train loss as shown below.
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/LNR_12.png)

### Evaluation Sheet Path:
https://docs.google.com/spreadsheets/d/1vfn5EH3dsXHxFmImskFtaC3yfTK6_Q_qc6txYm_RevE/edit#gid=0

### Loss Graph:  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/Liner_Loss_RMSprop_4.png)



### Tensorboard Graph:  
![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/Tensorboard%20.png)

![](https://github.com/rnekadi/CSEE5590_PYTHON_DEEPLEARNING_FALL2018/blob/master/Lab3/Documents/Linear_Regression.png)



 
### Conclusion: 
Using the evaluation above we can see that the RMSprop gives the better training loss as compared to Adam optimizer and also Epoch and learning rate playes very significant role in same. 












 





      


