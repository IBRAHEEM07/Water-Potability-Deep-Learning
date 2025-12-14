📌 Overview



This repository contains a Deep Learning practice project that predicts whether water is safe to drink based on physicochemical water quality parameters.

The project was developed as a learning exercise to understand data preprocessing, feature scaling, and neural network training using PyTorch.



🎯 Problem Statement



Access to clean drinking water is essential for public health.

The goal of this project is to build a binary classification model that predicts water potability using water quality measurements.



📊 Dataset



Source: Public water quality dataset



Target variable:



0 → Not Potable



1 → Potable



* Features
* pH
* Hardness
* Solids
* Chloramines
* Sulfate
* Conductivity
* Organic Carbon
* Trihalomethanes
* Turbidity



🛠️ Methodology



* Data  was cleaned and no missing value 
* Already scaled Features  
* Neural Network implementation using PyTorch
* Training with Binary Cross-Entropy Loss (BCELoss)
* Optimization using Stochastic Gradient Descent (SGD) with momentum
* Model evaluation using classification metrics



📈 Results



* The model successfully learned non-linear relationships in the data
* Feature scaling improved training stability and convergence
* Performance was evaluated on unseen test data
* (This project focuses on learning and experimentation rather than production deployment.)
