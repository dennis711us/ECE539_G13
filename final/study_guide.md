# Study Guide

## Organized Notes

### Activity 06

- **Equation**: $ p = \sigma(2) $
- **Cross Entropy**: $ L(\phi p, y) = \sum_{i} p_i \log p_i $
- **Cross Entropy Loss**: $ L(y, \rho) = -\sum_{i} \rho_i \log \rho_i $
- **One Hot Encoding**: $ y + \gamma g = 1 $, where $ \gamma $ is a constant
- **Cross Entropy Loss Formula**: $ L = -\sum_{i} p_i \log p_i $
- **Derivative of Cross Entropy Loss**: $ \frac{dL}{dp_k} = -\frac{p_k}{p_k} = -1 $

### Activity 07

- **Cross Entropy Loss**: $ L(y, \rho) = -\sum_{i} \rho_i \log \rho_i $
- **Derivative of Cross Entropy Loss**: $ \frac{dL}{dp_k} = -\frac{p_k}{p_k} = -1 $
- **Log Loss**: $ \log \rho_i $
- **One Hot Encoding**: $ y + \gamma g = 1 $
- **Cross Entropy Loss Formula**: $ L = -\sum_{i} p_i \log p_i $

## Summary

- **Cross Entropy Loss** is used to measure the difference between two probability distributions.
- **One Hot Encoding** is a technique to represent categorical data in a binary format.
- **Derivative of Cross Entropy Loss** with respect to $ p_k $ is $ -1 $.
- **Log Loss** is a form of cross entropy loss used in machine learning.
- **Cross Entropy Loss** is minimized when the predicted probabilities match the true probabilities.

## Review Suggestions

- Practice calculating cross entropy loss for different probability distributions.
- Understand the role of one-hot encoding in machine learning models.
- Review the derivative of cross entropy loss and its implications in optimization.

## Self-Test Quiz

### Question 1

What is the cross entropy loss formula?

**Answer**: $ L(y, \rho) = -\sum_{i} \rho_i \log \rho_i $

**Supporting Evidence**: The cross entropy loss formula is given as $ L(y, \rho) = -\sum_{i} \rho_i \log \rho_i $ in the lecture notes.

### Question 2

What is the derivative of the cross entropy loss with respect to $ p_k $?

**Answer**: $ -1 $

**Supporting Evidence**: The derivative of the cross entropy loss with respect to $ p_k $ is $ -1 $, as shown in the lecture notes.

### Question 3

What is one-hot encoding used for in machine learning?

**Answer**: One-hot encoding is used to represent categorical data in a binary format.

**Supporting Evidence**: One-hot encoding is described as a technique to represent categorical data in a binary format in the lecture notes.

### Question 4

What is the log loss formula?

**Answer**: $ \log \rho_i $

**Supporting Evidence**: The log loss formula is given as $ \log \rho_i $ in the lecture notes.

### Question 5

What is the purpose of cross entropy loss in machine learning?

**Answer**: Cross entropy loss is used to measure the difference between two probability distributions.

**Supporting Evidence**: The cross entropy loss is used to measure the difference between two probability distributions in the lecture notes.
