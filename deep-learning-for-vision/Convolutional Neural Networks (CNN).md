Convolutional Neural Network is made up of neurons that have learnable weights and biases. There is an explicit assumption with CNN, that **the inputs are images**, a matrix of pixel and their corresponding values. 

>The grandfather of deep-learning based computer vision
![[Pasted image 20261014154153.png]]

Three major layers within classic CNN structure:
## Convolution Layer
This layer is responsible for **performing convolution operations against preset kernels**, with sliding window fashion. A kernel could be of any size, but is smaller than the input dimensions. A kernel has learnable weights, and the pattern which the high weights exhibit, the convolutions applied on the sliding window will output the matching patterns from the input image. After the convolution layer, the input image is **converted to Feature Map**.   
## Pooling Layer
This layer is responsible for **downsampling the Feature Map**. Depending on the complexity of the pattern that the network has been trained to look for, the **Feature Map** may have a large dimension, and likely be sparse. This layer allows reduction of dimensions while preserving the features. 
## Fully Connected (FC) Layer
This layer is responsible for **evaluating the flattened feature map against some objective**. Now the structure of this layer is flexible and this layer determines what insight about the input image the output can encode. This is also where *non-linearity* is introduced in the form of [[Activation Function for Neural Network]]. The non-linearity in the network is important as many features present in the real world is highly non-linear and in absence of non-linear activation functions in the FC layer, the output will just be linear transformation of the input, which is limiting. 

Perhaps the most simple fully connected layer is to collapse the array into vectors then simply sum it for detection. This layer is typically non-convolutional, meaning **every neuron connected to every single neuron in the previous layer**. 
>[!WARNING] Fully Convolution
>Some networks implement convolutional network to do the job of FC layer, if they want to operate in the spatial domain and want to encode spatial information. In such case, it is no longer a CNN, and it is a [[Fully Convolutional Network (FCN)]].

