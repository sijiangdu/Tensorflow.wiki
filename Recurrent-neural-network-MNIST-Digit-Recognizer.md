Achieving 99.2% Accuracy by Using Tensorflow Bidirectional Recurrent Neural Network

This program is to challenge the famous MNIST problem. The may 2017 latest wikipedia page  (https://en.wikipedia.org/wiki/MNIST_database) shows the best performance on this problem is error rate 0.21:  
"....Also, the Parallel Computing Center (Khmelnitskiy, Ukraine) obtained an ensemble of only 5 convolutional neural networks which performs on MNIST at 0.21 percent error rate.", which is using convolutional neural network (CNN).
This tensorflow program is using bidirectional recurrent neural network (RNN) modules. Experiments shows that the recognizer can consistently achieve high performance of 99.2% accuracy. 

The recognizer is a simple implementation of [tf.nn.bidirectional_dynamic_rnn ](https://www.tensorflow.org/api_docs/python/tf/nn/bidirectional_dynamic_rnn)
 
The implementation does not have extra data preprocessing, feature selection or injection of special case handling. The Tensorflow RNN module can learn the patten all by itself. 


 