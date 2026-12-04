# Unit 6

## Q1. Explain Artificial Neural Network (ANN) with its architecture. [5/6 Marks]

**Artificial Neural Network (ANN)** is a computational model inspired by the human brain. It consists of interconnected artificial neurons that process information and learn patterns from data.

**Architecture of ANN:**

1. **Input Layer:** Receives input features from the dataset.
2. **Hidden Layer:** Processes inputs using weights, biases and activation functions. An ANN can have multiple hidden layers.
3. **Output Layer:** Produces the final prediction or classification.

**Working:**

1. Input values are supplied to the input layer.
2. Each neuron calculates the weighted sum of inputs and bias.
3. An activation function processes the result.
4. The output is passed to the next layer.
5. The output layer generates the final result.
6. Weights are adjusted during training to reduce prediction error.

**Basic neuron formula:**

\[
z = \sum_{i=1}^{n} w_i x_i + b
\]

\[
y = f(z)
\]

Where:
- \(x_i\) = Input values
- \(w_i\) = Weights
- \(b\) = Bias
- \(f\) = Activation function

**Applications:** Image recognition, speech recognition, medical diagnosis, forecasting and classification.

---

## Q2. Explain the importance and types of activation functions used in Neural Networks. [5/6 Marks]

An **activation function** determines whether a neuron should be activated by transforming its weighted input into an output.

**Importance:**

1. Introduces non-linearity into the neural network.
2. Helps the network learn complex patterns.
3. Controls the output range of neurons.
4. Enables neural networks to solve non-linear problems.
5. Helps determine the final output of each neuron.

**Types of activation functions:**

1. **Binary Step Function:** Produces either 0 or 1 depending on a threshold.
2. **Linear Function:** Returns the input directly.

   \[
   f(x)=x
   \]

3. **Sigmoid Function:** Produces output between 0 and 1.

   \[
   f(x)=\frac{1}{1+e^{-x}}
   \]

4. **Bipolar Sigmoid Function:** Produces output between -1 and +1.

   \[
   f(x)=\frac{2}{1+e^{-x}}-1
   \]

5. **ReLU (Rectified Linear Unit):** Returns zero for negative inputs and the input itself for positive inputs.

   \[
   f(x)=\max(0,x)
   \]

6. **Tanh Function:** Produces output between -1 and +1.

**Conclusion:** Activation functions are essential because they allow neural networks to learn complex, non-linear relationships.

---

## Q3. What is a Multilayer Perceptron (MLP)? Explain with architecture. [6 Marks]

A **Multilayer Perceptron (MLP)** is a type of feed-forward artificial neural network consisting of an input layer, one or more hidden layers and an output layer.

**Architecture:**

1. **Input Layer:** Accepts input features and passes them to the hidden layer.
2. **Hidden Layer:** Contains neurons that perform weighted calculations and apply activation functions.
3. **Output Layer:** Produces the final result, such as a predicted value or class.

**Working:**

1. Input data is provided to the input layer.
2. Each neuron calculates the weighted sum of inputs and bias.
3. An activation function is applied.
4. The result moves forward through hidden layers.
5. The output layer generates the prediction.
6. During training, weights are updated using backpropagation to minimize error.

**Characteristics:**

- Uses fully connected layers in its standard form.
- Information flows in the forward direction.
- Can solve classification and regression problems.
- Learns complex non-linear relationships.

**Applications:** Handwritten digit recognition, pattern classification, prediction and medical diagnosis.

---

## Q4. Explain Backpropagation Network. [6 Marks]

**Backpropagation** is a supervised learning algorithm used to train multilayer neural networks. It adjusts network weights by propagating the output error backward through the network.

**Steps:**

1. **Initialize Weights:** Assign small random values to weights and biases.
2. **Forward Propagation:** Pass input data through the network to calculate predicted output.
3. **Calculate Error:** Compare predicted output with the actual output.

   \[
   E=\frac{1}{2}(T-O)^2
   \]

   Where \(T\) is the target output and \(O\) is the predicted output.

4. **Backward Propagation:** Propagate the error backward and calculate gradients of the error with respect to weights.
5. **Update Weights:** Adjust weights using the learning rate.

   \[
   w_{\text{new}}=w_{\text{old}}-\eta\frac{\partial E}{\partial w}
   \]

6. **Repeat:** Continue the process until the error becomes sufficiently small or the training condition is met.

**Advantages:**

- Reduces prediction error.
- Trains multilayer neural networks.
- Learns complex patterns from training data.

**Applications:** Image recognition, speech processing and classification.

---

## Q5. Explain Recurrent Neural Network (RNN) with a suitable example. Compare RNN with CNN. [6 Marks]

A **Recurrent Neural Network (RNN)** is a type of neural network designed to process sequential data. It maintains information from previous inputs through a hidden state.

**Working:**

1. RNN receives input data one step at a time.
2. It processes the current input along with information from the previous hidden state.
3. The hidden state is updated at every time step.
4. The network generates an output based on the current input and stored information.

**Example:** In sentence prediction, an RNN processes words sequentially and uses previously processed words to predict the next word.

**RNN vs CNN:**

1. RNN is mainly used for sequential data, whereas CNN is mainly used for spatial data such as images.
2. RNN maintains information through hidden states, whereas CNN extracts features using filters.
3. RNN processes sequential inputs over time, whereas CNN processes input through convolution operations.
4. RNN is used in language processing and time-series prediction, whereas CNN is used in image classification and object detection.
5. RNN uses recurrent connections, whereas CNN uses convolutional and pooling layers.

---

## Q6. Explain CNN architecture and its important layers. [6 Marks]

**Convolutional Neural Network (CNN)** is a deep learning model mainly used for processing image data. It automatically extracts important features such as edges, shapes and patterns.

**CNN Architecture:**

1. **Input Layer:** Receives the image as pixel values.
2. **Convolutional Layer:** Applies filters to extract features from the input image.
3. **Activation Layer:** Applies a non-linear activation function, commonly ReLU.
4. **Pooling Layer:** Reduces the spatial dimensions of feature maps.
5. **Fully Connected Layer:** Uses extracted features for classification.
6. **Output Layer:** Produces the final predicted class.

**Important CNN layers:**

**1. Convolutional Layer**
- Applies filters or kernels to the input image.
- Extracts features such as edges, textures and shapes.
- Produces feature maps.

**2. Pooling Layer**
- Reduces the size of feature maps.
- Decreases computation and helps control overfitting.
- Common types are Max Pooling and Average Pooling.

**3. Fully Connected Layer**
- Connects neurons to all neurons in the previous layer.
- Uses extracted features to perform classification.

**Applications:** Face recognition, object detection, medical image analysis and image classification.

---

## Q7. Explain different types of padding used in CNN. Also explain RBF Network building blocks. [6 Marks]

### A. Types of Padding in CNN

**Padding** is the process of adding extra pixels around the input image before applying convolution. It helps control the output feature-map size and preserve information near image boundaries.

1. **Valid Padding:**
   - No padding is added around the input.
   - Output feature-map size becomes smaller after convolution.

2. **Same Padding:**
   - Adds padding so that the output feature map has the same spatial dimensions as the input when stride is 1.
   - Helps preserve spatial dimensions.

3. **Full Padding:**
   - Adds padding around the input so that the filter can overlap the input at every possible position.
   - Produces a larger output than valid padding.

### B. Building Blocks of Radial Basis Function (RBF) Network

An **RBF Network** is a feed-forward neural network that uses radial basis functions in its hidden layer. It is used for classification, regression and function approximation.

**Main building blocks:**

1. **Input Layer:** Receives input feature values and passes them to the hidden layer.
2. **Hidden Layer:** Contains RBF neurons that calculate the distance between the input and their centers.
3. **Radial Basis Function:** Converts the distance into an activation value. A commonly used function is Gaussian:

   \[
   \phi(x)=e^{-\frac{\|x-c\|^2}{2\sigma^2}}
   \]

   Where \(c\) is the center and \(\sigma\) is the spread.
4. **Output Layer:** Combines hidden-layer outputs using weighted connections to produce the final result.

**Applications:** Pattern recognition, function approximation, classification and prediction.