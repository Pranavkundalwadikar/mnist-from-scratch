# MNIST from Scratch

A neural network that recognises handwritten digits, built with NumPy only
(no deep learning framework).

## Model
784 inputs → 128 hidden neurons (ReLU) → 10 outputs (softmax)

## Training
Cross-entropy loss, mini-batch gradient descent
(learning rate 0.1, batch size 64, 10 epochs)

## Result
97.49% test accuracy

## What I learned
## What I learned
- How a forward pass works: matrix multiplication, ReLU and softmax, and why the matrix shapes must match.
- How cross-entropy loss measures error, and how backpropagation turns it into gradients that update the weights.
- How to train in mini-batches and check the model on test images it never trained on.

