## ch3 Improve the way neural networks learn <br />

Techniques that will be developed in this chapter include: a better cost function, known as the cross-entropy cost function; four so-called regularization methods; better method for initializing the weights; a set of heuristics to choose good hyper-parameters.

1. The cross-entropy cost function <br />
* Example with one input. Find weight and bias by hand.
* It may seem strange that the learning speed remains slow until reaches around half of the process, which is in contrast with human institution that large error leads to more quick learning. This could be explained by recalling the shape of the sigmoid function that has a shape of letter 's'. The derivative of the curve is small when the function value is around 1.

2. Introducing the cross-entropy cost function <br />
* The problem (learning slowdown) could be solved by replacing the quadratic cost function with cross-entropy.
* The newly defined cross-entropy function does not look like a cost function, nor could fix the learning slowdown problem.
* It's common to define the cross-entropy for two probability distributions, p and q.

* Many layer multi-neuron networks

* Using the quadratic cost when we have linear neurons in the output layer

3. Using the cross-entropy to classify MNIST digits <br />
* import network2
* Training results improves slightly, but anyway, it's convincing.

4. What does the cross-entropy mean? Where does it come from?