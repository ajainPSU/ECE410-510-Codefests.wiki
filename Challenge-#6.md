# Overview
The objectives of the challenge was to implement a simple perceptron neuron with two inputs and a sigmoid activation function. From which we were to train it to recognize via the perceptron learning rule to realize the NAND and XOR binary functions.

The sigmoid function as Saeed states is that it is a special form of the logistic function, with an S-shaped curve. The function itself is continuous everywhere and monotonically increasing, and is also referred to as a squashing function since it's range is either zero or one, making it ideal for binary functions. In the realm of neural networks, as this challenge/exercise was posed, it's used as a activation function, where weighted sums of inputs are passed through it and the output is presented, which is used as an input to the next layer. The sigmoid function as an activation function for a neuron (perceptron in this case) will assure that the output will always be between 0 or 1.

Now in the realm of the Perceptron Algorithm it lists as according to Dukor:
* Initialize weight values and bias
* Forward propagate
* Check the error
* Back propagate and adjust weights and bias
* Repeat for all examples.

In which it's an algorithm under the supervised learning category for binary related classifications, a linear classifier. Now for the sigmoid it's also non-linear, for if it was linear then it could only learn anything that was linearly separable. With it being non-linear, then the sigmoid function can be put in a hidden layer to solve non-linear problems.

Lastly I acknowledge the use of LLM's for this, specifically Co-Pilot as it assisted with developing and explaining the neuron.

## Initial Perceptron
The initial task is to develop a perceptron that has two inputs with the sigmoid activation function. Since I was lost on where to start or how lengthy such a script would be in python, I asked my LLM (Github Copilot) to show me an example in which I used as a start point. Figure 1 below shows my inquiry and result. Note that I didn't test the perceptron itself, but rather used it to see how it was built into when training for NAND and XOR.

![Fig111](https://github.com/user-attachments/assets/5182a97a-0c6a-48d3-a5ab-ad0974605f2d)
Figure 1: Inquiry & Result from LLM on a Simple Perceptron.

## Perceptron - NAND

## Perceptron - XOR

## Learning Takeaways

## References
* https://machinelearningmastery.com/a-gentle-introduction-to-sigmoid-function/
* https://medium.com/@stanleydukor/neural-representation-of-and-or-not-xor-and-xnor-logic-gates-perceptron-algorithm-b0275375fea1
* https://medium.com/@lucaspereira0612/solving-xor-with-a-single-perceptron-34539f395182
* https://www.youtube.com/watch?v=ixBCnbdSbzU
* https://www.youtube.com/watch?v=TCvyk9mztsU
* https://en.wikipedia.org/wiki/Perceptron