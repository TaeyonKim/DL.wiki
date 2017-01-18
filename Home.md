# Deep Learning Wiki

## Courses and books
* http://www.deeplearningbook.org

* CS231n: Convolutional Neural Networks for Visual Recognition. 
http://cs231n.github.io/

## References
* Vector, Matrix, and Tensor Derivatives
http://cs231n.stanford.edu/vecDerivs.pdf

## Snippets
* Sigmoids http://cs231n.github.io/neural-networks-1/

> Sigmoids saturate and kill gradients. A very undesirable property of the sigmoid neuron is that when the neuron’s activation saturates at either tail of 0 or 1, the gradient at these regions is almost zero. Recall that during backpropagation, this (local) gradient will be multiplied to the gradient of this gate’s output for the whole objective. Therefore, if the local gradient is very small, it will effectively “kill” the gradient and almost no signal will flow through the neuron to its weights and recursively to its data. Additionally, one must pay extra caution when initializing the weights of sigmoid neurons to prevent saturation. For example, if the initial weights are too large then most neurons would become saturated and the network will barely learn.


