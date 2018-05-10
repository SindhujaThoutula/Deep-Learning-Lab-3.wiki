# **DEEP LEARNING**

## **LAB ASSIGNMENT #3**

## **NAME : SINDHUJA THOUTULA** 

## **CLASS ID : "48"**

### **INTRODUCTION :**

The task is to perform the text classification on 3 models namely the CNN model, the RNN model, the LSTM model individually by considering the same dataset for each model and obtain the results through which we can make the comparision of each of them. Here as we know the CNN model is for image classification while the RNN model is for speech/handwriting recognition. Similarly the LSTM model stands best for the natural language text compressions/ handwriting recognitions etc.

### **OBJECTIVE :**
	
This Assignment aims at performing the text classification for all the 3 mentioned models and achieving its results like the loss and accuracy through which a conclusion can be extracted stating the best model of all.
The dataset considered for all the models has got 5 classes namely the technology, movies, social media, politics and history.

### **APPROACH :**

• Text classification using the CNN model approach (Feedforward type)

• Text classification using the RNN model approach (BackPropogation type)

• Text classification using the LSTM model approach (BackPropogation type)

Coding of the above approaches is done in PyCharm using the Tensorflow library, considering the dataset with 5 classes. 
The graphs obtained for the above are depicted using the Tensorboard through various commands.

### **WORKFLOW :**

• Import the datasets for all the 3 mentioned models

• Perform division of the datasets and clean them 

• Split them under 5 categories.

• Initialize and declare all of the para/hyperparameters considered.

• Make use of embedded layers to perform padding

• Fully connected layers, non-linear ones and pooling layers are applied in the case of a Convolutional Neural Network. 

• Where as for RNN & LSTM its weights and biases are considered. Also the filters are taken into consideration.

• Models are trained, values of loss and accuracy are noted down, graphs are obtained and the models are evaluated.

### **DATASET :**

Here to perform the training of the CNN, RNN, LSTM models a dataset with 5 classes is considered where the classes are noted down to be technology, social media, politics, history and movies where every class has got its own significance in letting us know the information about the Microsoft spyware tools, social networking, current and trending politics, many historical monuments present and various actors etc.

Below are the screenshots of the used data sets and its classes :

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-DATA1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-DATA2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-DATA3.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-DATA4.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-DATA5.PNG)

### **PARAMETERS :**

The parameters that are taken into consideration while performing text classification on CNN, RNN & LSTM models are as follows :

• First and foremost hyperparameter – Learning Rate

• Secondly the training iterations

• The display steps 

• Batch size

• Embedding size 

• No: of words

• Max label 

• Check points 

• Training epochs etc.

### **EVALUATION :**

**1)Text classification using CNN model (through tensorflow library) :**

**Code screenshots for CNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-3.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-4.PNG)
 
**Accuracy attained for CNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-ACCURACY.PNG)

**Loss calculated for CNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-LOSS.PNG)

**Graph attained in Tensorboard for CNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-MAIN%20GRAPH.PNG)

**2) Text classification using RNN model (through tensorflow library) :**

**Code screenshots for RNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-3.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-4.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-5.PNG)

**Accuracy attained for RNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-ACCURACY.PNG)

**Loss calculated for RNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-LOSS.PNG)

**Graph attained in Tensorboard for RNN model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/RNN-MAIN%20GRAPH.PNG)

**3) Text classification using LSTM model (through tensorflow library) :**

**Code screenshots for LSTM model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/LSTM-1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/LSTM-2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/LSTM-3.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/LSTM-4.PNG)
 
**Accuracy attained for LSTM model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/LSTM-ACCURACY.PNG)

**Loss calculated for LSTM model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/LSTM-LOSS.PNG)

**Graph attained in Tensorboard for LSTM model :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/LSTM-MAIN%20GRAPH.PNG)

### **CONCLUSION :**

Thus from the above written code, the outputs of Accuracy and Loss of all the 3 models are found to be  as follows :

• **CNN Model :**

Accuracy = 48.57%

Loss = 0.06%

• **RNN Model :**
 
Accuracy = 34.28%

Loss = 0.07%

• **LSTM Model :**

Accuracy = 28.57%

Loss = 0.06%

Hence, according to the results attained I found that CNN Model stands best for the text classification due to the highest accuracy values attained when compared to the other two methods stated.
Also the text used in the dataset is restricted to few lines as the results that are obtained are based on the bias. 

As CNN model stood the best performer in text classification, here are the graphs of the Accuracy and Loss of this model that are obtained in Tensorboard.

**CNN Accuracy Graph :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-ACCURACY%20GRAPH.PNG)

**CNN Loss Graph :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-3/blob/master/Document/CNN-LOSS%20GRAPH.PNG)

### **REFERENCES :**

http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/

http://www.wildml.com/2015/12/implementing-a-rnn-for-text-classification-in-tensorflow/

http://www.wildml.com/2015/12/implementing-a-lstm-for-text-classification-in-tensorflow/

http://mlg.ucd.ie/datasets/bbc.html

www.youtube.com

www.tensorflow.com



