Inception Module

A convolutional network architecture 


1. intro *****************

use 12X fewer parameter than the winning architecture two years ago, while being more accurate;
efficiency of power and memory use, could be put to real world use;
paper foucus on efficient deep learning architecture;

2. related work**********

standard CNN structure: stacked convolutional layer followed by one or moe fully connected layers; with larger dataset, increase layer number and size, using dropout to fix overfitting.

contrary to fixed 2-layer deep model, all filters in Inception model are learned, and inception layers are repeated to a 22-layer model in googlenet model.


Network-in-network, increase the representational power of neural networks; could be viewed as additional 1*1 convolutional layers.
In this paper, it's also also used for: dimension reduction to remove computational bottleneck, that would limit the network size.

Current leading approach, Region with Convolutional Neural Networks, RCNN. Overall dectection problem is divided into to subproblem, first utlize low-level cues such as color and superpixel; use CNN classifier to identify objects categoriy.
In this paper, these two stages have been enhanced.

3. Motivation; Consideration ***************

Easy way to improve performance neural network: increase size
- Depth, number of level
- Width, number of units at each level

But drawback:
- Bigger size, more parameters, tend to overfitting; creating high quality trainning set could be expensive
- Increased use of computional resource

Solve:
Architecture move from fully connected to sparsely (far) connected;

Downside:
Coomputing infrastructure today is not efficient when do numerical calculation on non-uniform sparse data.
Convolutions are implemented as collection of dense connection to the patches in earlier layer.
Convolutional Networks have traditionally used random and sparse connection.

