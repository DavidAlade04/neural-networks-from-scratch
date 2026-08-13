# Chapter 1 - Introduction
**Date** Friday 7 Aug 2026

--- 

## Goal
An introduction to Neural Networks

---

## Key Concepts
### What is a Neural Network?
- A computer system modelled on the human brain and nervous system.

- "A single neuron by itself is useless, but, when combined with hundreds or thousands of other neurons, the interconnectivity produces relationships and results that frequently outperform any other machine learning methods."

### How they work
- Each neuron of a given layer is connected to every neuron of the next layer, its output value becomes an input for the next neurons.
- Each connection between neurons has a weight associated with it, which is a trainable factor of how much of this input to use, and this weight gets multiplied by the input value. 
- Once all of the input weights flow into the neuron, they are summed, and a bias, another trainable parameter, is added.

![Weights and Biases](../../images/weightsandbiases.png)
![Bias](../../images/bias.png)
![Cats & Dogs](../../catsanddogs.png)

## New Terms

| Term | Meaning |
|------|---------|
| Classification | Covered in future chapters |
| Regression | Covered in future chapters |
|Supervised Learning | Machine learning technique that uses labeled data sets to train AI models to identify underlying patterns and relationships
|Unsupervised Learning | Machine learning technique where the machine finds structure in data without knowing the labels/classes ahead of time.
|Bias |Offsets the overall function |
|Overfitting| When the algorithm only learns to fit the training data but doesnt understanding anything about the underlyin ginput-output dependencies. The network basically just "memorizes" the training data.|
|Generalization | Learning to fit the data instead of memorizing it|
---
## Important Equations

| Equation | What it means |
|----------|---------------|
| *Output = weight•input + bias* |Calculate the ouput of a neuron using the parameters given |
| | |

---

## Questions

- [ ] What decides the formula's values?, i.e. weights and biases
- [ ] ReLU?

---

## Resources

Visualization of a neural network
- https://nnfs.io/ntr
---

## Summary
Neurons do simple math.

Weights tell neurons how important each input is.
Bias gives the neuron an adjustable offset.
Training means finding better weights and biases.

---

## Cheat Sheet

- **Concept:** A neural network is a collection of connected neurons that transform inputs into outputs. Each neuron uses weights and a bias to decide what output to produce.
- **Formula:**  output = (inputs x weights) + bias
- **Function:** Neural networks use these calculations to 'learn' patterns from data and make predictions or classifications.
- **Remember:** Training = adjusting the weights and biases so the network gets better at its predictions. 
The similarity to *y = mx + c*