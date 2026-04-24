# Memetic DE CNN Optimization for Image Classification

## Overview
This project investigates last-layer optimisation of a Convolutional Neural Network (CNN) for CIFAR-10 image classification.

The project compares gradient-based, population-based, hybrid evolutionary, and multi-objective optimisation methods for optimising the final classification layer of a CNN.

## Methods Used
- Gradient Descent with Adam
- Particle Swarm Optimisation (PSO)
- Hybrid Memetic Differential Evolution (DE + Adam refinement)
- NSGA-II for bi-objective optimisation

## Key Idea
Instead of optimising the full CNN, the convolutional feature extractor is frozen and only the final classification layer is optimised. This reduces the optimisation space to 2,570 parameters, making evolutionary optimisation computationally feasible. 

## Dataset
The project uses the CIFAR-10 image classification dataset.

The dataset contains 10 image classes and is automatically available through `https://www.cs.toronto.edu/~kriz/cifar-10-python.tar.gz`.

## Experimental Setup
- Dataset: CIFAR-10
- Model: CNN
- Platform: Google Colab T4 GPU
- Train/validation split: 75% / 25%
- Test set: 10,000 images
- Optimised layer: Final fully connected classification layer

## Results

| Method                            | Validation Accuracy | Test Accuracy |
| Gradient Descent (Adam)           | 0.8214              | 0.8151        |
| Particle Swarm Optimisation       | 0.5678              | 0.5638        |
| Memetic Differential Evolution    | 0.8154              | 0.8129        |

Memetic Differential Evolution achieved performance close to Gradient Descent while maintaining the exploration advantages of evolutionary

## NSGA-II Multi-Objective Optimisation
NSGA-II was used to optimise two objectives:
- Minimise classification error
- Minimise weight magnitude

This helped analyse the trade-off between accuracy and model complexity.

## Project Structure
project-name/
├── notebooks/
│   └── Memetic_DE.ipynb
├── Report.pdf
├── requirements.txt
└── README.md