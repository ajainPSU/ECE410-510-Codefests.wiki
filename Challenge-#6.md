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
Moving from the initial Perceptron, which is recorded as the file Perceptron.py in the Challenge #6 folder, the next step was to train this simple neuron to recognize the NAND function. Figure 2 below shows a simple two-input NAND function's truth table.

<img width="200" alt="nand-table" src="https://github.com/user-attachments/assets/eb9ca1ec-5cad-4f22-9156-dd214a907cb8" />

Figure 2: NAND Truth Table

In order to expedite the challenge's progress, additional "vibe coding" was used where the LLM was inquired to adjust the initial perceptron code's to be able to train the NAND gate. Figure 3 below shows the inquiry and the resulting software it responded with.

![Fig222a](https://github.com/user-attachments/assets/8b35ce1e-8e9f-4125-945f-1ec0392abd4c)
![Fig222b](https://github.com/user-attachments/assets/98bda56b-84d6-44c0-80c3-40120d1fa3d1)
Figure 3: LLM Inquiry and resulting software to train perceptron for NAND function.

The file that has the python script for the NAND training is listed as Perceptron-NAND.py in the Challenge 6 folder. After incorporating the LLM's insights into the base perceptron, the script was run and trained, in which Figure 4 and 5 show the results in the command terminal of the end results -- a successful training, and the training error over the epochs, in which over time as the epochs increased, the error decreased. 

![nandresult1](https://github.com/user-attachments/assets/1a28d021-8a2e-43b9-bbc6-c58e679b292c)

Figure 4: Console output of the Perceptron-NAND training, confirming it realized the NAND function.

![nandresult2](https://github.com/user-attachments/assets/c14e6287-e6b1-4f3a-9f40-457417cf4f41)

Figure 5: Graphical representation of the neuron conducting less error as it was trained to realize the NAND function.

## Perceptron - XOR
The other function that the Perceptron was to be trained and realized is XOR, however before I actually did XOR separately, I tried and failed to incorporate the perceptron to train and learn both NAND and XOR at the same time, which the file for that is labeled Perceptron3.py in the folder -- see Learning Takeaways for more. Below is Figure 6, the XOR truth table.

![xor-gate-truth-table (1)](https://github.com/user-attachments/assets/604951ff-ddad-4de5-a1f7-aafa5802da86)

Figure 6: XOR truth table.

Figure 7 shows the inquiry made to the LLM for just the XOR training, which resulted in the file Perceptron-XOR.py. Figure 8 shows the final result in the console with the perceptron realizing the XOR function, and Figure 9 shows the training error decreasing over time via the amount of epochs, which was increased to 50k due to it requiring more to properly realize. Additionally, XOR cannot be realized without the perceptron being a multi-layered perceptron, since XOR itself is a non-linear function.

![7aa](https://github.com/user-attachments/assets/2caec8c6-3cff-4465-97ee-a45db7755507)

![7ab](https://github.com/user-attachments/assets/113ca295-4a4e-4484-a7a3-53fb15bcbcf2)

![7ac](https://github.com/user-attachments/assets/400bec1d-8fca-49eb-810e-33513a14c4f1)

Figure 7: LLM Inquiry & Software result for the Perceptron to be trained and realize XOR.

![xor-1](https://github.com/user-attachments/assets/38427ebe-06d7-490c-b55c-c1bf4f9cdf28)

Figure 8: Console results showing the perceptron correctly trained to realize the XOR function.

![xor-2](https://github.com/user-attachments/assets/d717aa24-f8b2-4933-b967-c7f875ec95bc)

Figure 9: Graph of errors decreasing over epochs as the perceptron learns XOR.

## Learning Takeaways
The main takeaway I learned from this, was that the perceptron was only able to really to learn one function at a time. Before I got the XOR function to work, I tried having it learn and realize both NAND and XOR at the same time. This didn't work since by doing that, when the perceptron was trying to learn, it couldn't properly shift the weights, thus overriding them when switching functions to be trained. In addition, the weights would be optimized for one function, but not the other. This combined neuron training script is in the folder as Perceptron3.py. Figure 10 shows the LLM Inquiry made to attempt to combine the learning, Figure 11 shows the console output, Figure 12 shows the error over 10k epochs, and Figure 13 shows the error over 20k epochs.

![10a](https://github.com/user-attachments/assets/18e69bd2-def8-48b2-a3cb-f6806d8a6cb2)

![10b](https://github.com/user-attachments/assets/acf01359-4d40-46cd-aec9-e580537883a3)

![`0x](https://github.com/user-attachments/assets/ecff4482-f40d-46e9-850e-a60493190677)


![10d](https://github.com/user-attachments/assets/a1d32572-6114-4a79-83fd-3c40ff2d5ed6)

Figure 10: LLM Inquiry for a Perceptron to train both NAND and XOR at the same time.

![combined](https://github.com/user-attachments/assets/a3a9084e-2fda-4d11-bc57-59c79cfa258f)

Figure 11: Console terminal output of the Perceptron attempting to learn both NAND & XOR at the same time.

![10k](https://github.com/user-attachments/assets/c9351f31-2ff5-4eeb-bdfe-8b51156a8fd5)

Figure 12: Training error over 10k epochs as the Perceptron attempts to learn both NAND & XOR at the same time.

![20k](https://github.com/user-attachments/assets/1d60caca-9e69-45f6-8e0d-0ef0c1577207)

Figure 13: Training error over 20k epochs as the Perceptron attempts to learn both NAND & XOR at the same time.

## References
* https://machinelearningmastery.com/a-gentle-introduction-to-sigmoid-function/
* https://medium.com/@stanleydukor/neural-representation-of-and-or-not-xor-and-xnor-logic-gates-perceptron-algorithm-b0275375fea1
* https://medium.com/@lucaspereira0612/solving-xor-with-a-single-perceptron-34539f395182
* https://www.youtube.com/watch?v=ixBCnbdSbzU
* https://www.youtube.com/watch?v=TCvyk9mztsU
* https://en.wikipedia.org/wiki/Perceptron