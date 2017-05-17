# Achieving 99.2% Accuracy by Using Tensorflow Bidirectional Recurrent Neural Network

This program is to challenge the famous MNIST problem. The latest wikipedia page (May 2017)  (https://en.wikipedia.org/wiki/MNIST_database) shows the best performance on this problem is error rate 0.21:  
"....Also, the Parallel Computing Center (Khmelnitskiy, Ukraine) obtained an ensemble of only 5 convolutional neural networks which performs on MNIST at 0.21 percent error rate.", which is using convolutional neural network (CNN).
This tensorflow program is using bidirectional recurrent neural network (RNN) modules. Experiments shows that the recognizer can consistently achieve high performance of 99.2% accuracy. 

# My Approach

The recognizer is a simple implementation of [tf.nn.bidirectional_dynamic_rnn ](https://www.tensorflow.org/api_docs/python/tf/nn/bidirectional_dynamic_rnn)

 
The implementation does not have extra data preprocessing or injection of code for special cases. The Tensorflow RNN module can efficiently learn the data patten within 10 epochs.

 
# Dynamic RNN

Experiments are first done by using [dynamic rnn](https://www.tensorflow.org/api_docs/python/tf/nn/dynamic_rnn) 

The input sequences are moving forwards is this RNN. Which means the past data segment can provide to the future. But future data cannot go backward to combine with the past segments as inputs. 

Here is the source code:
[mnist_rnn_lstm.py](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/mnist_rnn_lstm.py) 

The result is encouraging. The accuracy is above 98.7% after trained by 60000 samples repeatedly for 5 epochs.  
As the following:

![](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/mnist_brnn_LSTM.png?raw=true?raw=true)

The following is the tensorboard computation graph. There is only one RNN api wrapper with a LSTM Cell.

![](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/dynamic_rnn_LSTM.jpg?raw=true)
 
# Bidirectional Dynamic RNN

"Bidirectional" means that it takes input and builds independent forward and backward RNNs. This module can be viewed as two dynamic run are combined together. The two parts do not have dependencies with each other.The Bidirectional RNN needs two instance of Basic LSTM Cell here.

The source code is build for Kaggle.com competitions:
[Digit Recognizer](https://www.kaggle.com/c/digit-recognizer)

![](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/bidirectional_rnn_LSTM.jpg?raw=true)

Kaggle.com provides its own MNIST "train.csv" and "test.csv". The program here uses tensorflow input pipe line to stream line the training and testing data from the cvs files. 

There are two flags in the program "train_by_mnist_lib" and "test_by_mnist_lib" set those to "True" to use moist_data as inputs. Otherwise, user need to download the cvs file from [Digit Recognizer](https://www.kaggle.com/c/digit-recognizer).

![](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/mnist_brnn_LSTM.png?raw=true)

The source file is here:
[mnist_rnn/mnist_brnn_kaggles_cmpt.py](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/mnist_brnn_kaggles_cmpt.py)

# Visualize the Error Cases

Plotting shows a few the images classified incorrectly.  It shows:  "8" is easy to confused with "6" or "0".  Some of the error occur between  "9" and "4", "7" and "1", "3" and "5",...,etc.

![Incorrect cases](https://github.com/sijiangdu/Tensorflow/blob/master/mnist_rnn/Incorect%20Classifications.png?raw=true)
 