# Introduction to Artificial Intelligence

This repository contains a collection of assignments and experiments for the *Introduction to Artificial Intelligence* course. Each topic is documented in a separate folder with an accompanying Jupyter Notebook. The focus ranges from classical optimization and heuristic search to machine learning, neural networks, and reinforcement learning.

## Projects

- [Optimization Algorithms](./gradient_descent_optimization)  
  Implementation of the Gradient Descent (first-order optimization) algorithm. Includes an analysis of the step size (learning rate) and starting point impact when finding the global minimum of the 1D and 2D Ackley functions.

- [Min-Max Algorithm](./min-max_algorithm)  
  Implementation of the Min-Max adversarial search algorithm with Alpha-Beta pruning applied to the "Dots and Boxes" (Szewc) game. Features the design and evaluation of multiple game-state heuristics and search depth analysis.

- [Decision Tree Classifier](./decision_tree_classifier)  
  Development of a decision tree classifier from scratch for binary classification. Includes custom implementations of Entropy, Joint Entropy, and Information Gain, tested and tuned on the Breast Cancer dataset.

- [Evolutionary and Genetic Algorithms](./evolutionary_and_genetic_algorithms)  
  Genetic algorithm implementation designed to find the global minimum of a multi-dimensional continuous mathematical function. Features custom binary chromosome encoding/decoding, point crossover, mutation, and tournament selection.

- [Neural Networks](./neural_networks)  
  Implementation of a Multi-Layer Perceptron (MLP) from scratch, including forward propagation and backpropagation (demonstrated on the XOR problem). Includes experiments with different activation functions (ReLU, Sigmoid), loss functions (Cross-Entropy), and architectures on the MNIST handwritten digit dataset.

- [Reinforcement Learning](./reinforcement_learning)  
  Tabular Q-learning algorithm implemented from scratch to train an autonomous agent in the OpenAI Gymnasium `Taxi-v3` environment. Includes hyperparameter tuning and performance evaluation across different values of learning rate ($\alpha$), discount factor ($\gamma$), and exploration rate ($\epsilon$).

- [Bayesian Networks](./bayesian_networks)  
  Implementation of two variants of the Naive Bayes Classifier: one utilizing data discretization (splitting attributes into equal intervals) and another using continuous Gaussian distributions (Normal distribution likelihood). Evaluated and compared on the Iris dataset.