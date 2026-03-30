# 🧠 Simple Neural Network on Iris Dataset
### 📌 Objective
This project demonstrates the key concepts of forward propagation and backpropagation by training a simple neural network on the Iris dataset. The goal is to show how a neural network learns from data step by step.

### 🚀 Steps
Load Dataset
Use the Iris dataset from scikit-learn.
Features: 4 (sepal length, sepal width, petal length, petal width).
Labels: 3 classes (Setosa, Versicolor, Virginica).
Preprocess Data
One-hot encode labels.
Split into training and testing sets.
Build Neural Network
Input layer: 4 features.
Hidden layer: 10 neurons, ReLU activation.
Output layer: 3 neurons, Softmax activation.
Compile Model
Loss: categorical crossentropy.
Optimizer: Adam.
Metric: accuracy.
Train Model
Train for 10 epochs.
Print training loss and accuracy.
Evaluate Model
Test accuracy on unseen data.

### ✅ Results
The model achieves good accuracy on the Iris dataset after just a few epochs.

Demonstrates how neural networks learn patterns through repeated forward and backward passes.

### 🎯 Conclusion
This project provides a clear, beginner-friendly example of how neural networks learn from data using forward propagation, error computation, backpropagation, and weight updates.