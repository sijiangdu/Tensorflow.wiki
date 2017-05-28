# Source code:
[mnist_cnn_kaggles_cmpt.py](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/mnist_cnn_kaggles_cmpt.py)
# Achieving 99.6% Accuracy by Using Tensorflow Bidirectional Recurrent Neural Network

This program is to challenge the famous MNIST problem. The latest wikipedia page (May 2017)  (https://en.wikipedia.org/wiki/MNIST_database) shows the best performance on this problem is error rate 0.21:  
"....Also, the Parallel Computing Center (Khmelnitskiy, Ukraine) obtained an ensemble of only 5 convolutional neural networks which performs on MNIST at 0.21 percent error rate.", which is using convolutional neural network (CNN).
This tensorflow program is convolutional neural network (CNN). Experiments shows that the recognizer can consistently achieve high performance of 99.4% accuracy. 

# My Approach - Construct CNN with Parameterized Depth 

The recognizer is a simple implementation of tf.nn.conv2d.

The variable "n_conv" defines the number of convolution layer being added. The 2-D pooling is applied after 2-D corn. Rhere is no pooling if the image width is too mall (width is less than 10).
The program provided an emxaple how to construct a CNN with a sigle parameter and add multiple conv layers accordingly in the while loop.
Two-layer "n_conv = 2" is the default value. The vaiable value can be changed to larger number to construct a much deeper network in the CNN_Wrapper function.

The following shows a 2-layer Conv network plus an activation layer and an output layer.

![](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/mnist_cnn_4_layer.jpg?raw=true)

# Result - 99.6% Accuracy

![](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/mnist_cnn_996_layer_4.png?raw=true)

# Visualize the Error Cases

Plotting shows a few the images classified incorrectly.  It shows:  "8" is easy to confused with "6" or "0".  Some of the error occur between  "9" and "4", "7" and "1", "3" and "5",...,etc.

![Incorrect cases](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/Incorect%20Classifications2.png?raw=true)

# Tensorflow Input Pipeline
 
The source code provides examples to use tensorflow input pipeline. 
Most other python programs doing mnist recognizer are using numpy to load the data and shuffle the inputs.
The tensorflow input pipeline is a more delicate mechanism to organize inputs from multiple files. Together with the tensorflow CSV file reader, the sample program shows how to repeatedly feed the training/testing data with the shuffled or non-shuffle input Queue.   
  
![](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/Input_pipeline.jpg?raw=true)