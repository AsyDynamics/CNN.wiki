## Introduction
The course MIT S.094 mentioned a playground of tensorflow, which involves some basic knowledge of neural networks (http://neuralnetworksanddeeplearning.com). Here stores the study notes.
## Ch1 - Using neural nets to recognize handwritten digits

1. Perceptron <br />
* Takes multiple binary input and produces single binary output, using _weight_.
* In other words, the weighted sum of input is compared with the threshold to determine the output. Different threshold and weight leads to different model of decision making.
* Instead of threshold, bias is used to move the threshold to the other side of the inequality.
* The input layer (first layer) converts the original input to binary value.
* Perceptron could be used to compute simple logical operation out of NAND gate. NAND is universal and thus so is the perceptron.

2. Sigmoid neuron <br />
* Small change of weight or bias leads to small change of the result. It's ideal but not the real case.
* To overcome this problem, a new type of artificial neuron is introduced: **sigmoid neuron**.
* Little modification of sigmoid compared to perceptron such that tiny change of weight or/and bias causes small change in output.
* Difference 1 with perceptron: The inputs could takes on any value between 0 and 1, instead of just 0 and 1 (binary).
* Difference 2 with perceptron: The outputs are no longer only 1 or 0. Instead it's $\sigma(\omega*x+b)$.
* Watch out the shape of sigma function, which is a smooth curve. If it's a step function, then the sigmoid neuron would be a perceptron.
* The smoothness of sigma function is the key and it guarantees that small change of weight or/and bias produces small change of output.

3. The architecture of neural networks <br />
* Terminology: input layer, input neuron(s), output layer, output neuron(s), hidden layer(s).
* Multiple layers networks are called **multilayer perceptrons** or **MLP** even it's composed of sigmoid neurons.
* Design heuristics for hidden layers - help get the behaviour out of nets.
* Feedforward neural networks - no loop; output from one layer is used as input to next layer.
* Recurrent neural networks - loops are possible, less influential than feedforward.

4. A simple network to classify handwritten digits <br />
Break into two sub-task. One is to split the digits into a sequence and the other is recognizing the individual digits.
* Three layer network is used.
* The output layer has 10 neurons, rather than 4, which is sufficient for that power (2,4)=16. Reason: according to experiment, 10 is better than 4.

5. Learning with gradient descent <br />
* Tranining data set - MNIST.
* Cost function -  to achieve the goal that certain weights and biases approximates y for all x. MSE, mean squared error. As small as possible, by doing so using gradient descent.
* Reason for introduction of the MSE: the image that correctly classified is not a smooth function of weight and bias, thus there is no clue how to change the weight and bias. (MSE is smooth function)
* Gradient descent - a technique to solve minimization problem.
* To find min of C (error) function, compute derivative is suitable with a few variables.
* Analog method as the ball rolling down the valley - gradient descent - learning rate $\eta$ varied to make sure neither the delta function goes positive nor the gradient descent algorithm runs slowly.
* Stochastic gradient descent -  speed up learning

6. Implementing network to classify digits
* Define a class to describe the neural networks. Number of neurons as input parameters.
* Wow, just amazing! My first attemp with random weights and biases seems to get a satisfying accuracy rate, more than 94%.
* Performance needs to be compared with baseline, which could be randomly guessing - 1/10 rate, or guessing based on the darkness - black pixel of images, or support vector machine, the so called SVM. At present, SVM performs roughly the same as CNN but later with improvement of our algothrim, it would get much better.

7. Towards deep learning 
* The weights and biases are randomly selected. How to explain it?
* Now design weights and biases mannually, to determine if an image includes a face.
* Stochastic gradient descent and backpropagation alone may be slow, and since 2006, new technique is introduced.
