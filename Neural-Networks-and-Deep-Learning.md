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
* Difference 2 with perceptron: The outputs are no longer only 1 or 0. Instead it's $\sigma$($\omega$*x+b).