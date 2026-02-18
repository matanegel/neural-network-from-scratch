# Neural Network from Scratch - Python Implementation

## Project Overview
This project features a complete implementation of a multi-layer feedforward neural network built entirely from scratch using **NumPy**. The goal was to master the underlying mathematical mechanics of deep learning without relying on high-level frameworks like TensorFlow or PyTorch.

The model was trained and validated on the MNIST/Digit dataset, achieving a high validation accuracy of **97.32%**.

## Key Technical Features
- **Manual Backpropagation**: Hand-derived and implemented the chain rule for gradient computation across multiple layers.
- **Optimization**: Implemented **Mini-batch Gradient Descent** to improve convergence speed and stability.
- **Activation Functions**: Manual implementation of **ReLU** for hidden layers and **Softmax** for the output layer to handle multi-class classification.
- **Advanced Training Logic**:
  - **Hyperparameter Tuning**: Custom grid search for optimizing learning rates, batch sizes, and hidden layer architectures.
  - **Early Stopping**: Automated training termination based on validation loss thresholds to prevent overfitting.
  - **Data Preprocessing**: Integrated feature scaling using `StandardScaler` for improved model performance.

## Architecture & Implementation
The network is structured as a flexible Python class (`NeuralNetwork`) that supports:
- Dynamic hidden layer configurations.
- Customizable batch sizes for mini-batch processing.
- Built-in methods for `forward` pass, `backward` pass (gradient computation), and parameter updates.



## Results
- **Validation Accuracy**: 97.32%
- **Loss Function**: Categorical Cross-Entropy.

## How to Use
1. Clone the repository.
2. Ensure dependencies are installed: `pip install numpy pandas matplotlib tqdm scikit-learn`.
3. Open `neural_network_final_project.ipynb` to view the training process, loss curves, and final evaluations.

---
**Author:** Matan Egel