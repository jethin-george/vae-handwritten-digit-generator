# Variational Autoencoder (VAE) for Handwritten Digit Generation

## Overview

This project implements a **Variational Autoencoder (VAE)** using TensorFlow and Keras to learn compact latent representations of handwritten digits from the MNIST dataset. The trained model can reconstruct input digits and generate new handwritten digit images by sampling from the learned latent space.

## Features

- Variational Autoencoder (VAE) implementation
- Custom Sampling Layer
- Encoder and Decoder neural networks
- MNIST dataset preprocessing
- Reconstruction of handwritten digits
- Generation of new digit images
- Implemented using TensorFlow and Keras

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Dataset

- **Dataset:** MNIST Handwritten Digits
- **Training Images:** 60,000
- **Testing Images:** 10,000
- **Image Size:** 28 × 28 grayscale

## Project Structure

```text
vae-handwritten-digit-generator/
│
├── README.md
├── VAE_Handwritten_Digit_Generator.ipynb
├── requirements.txt
└── .gitignore
```

## Model Architecture

```
Input Image (28×28)

        ↓

     Encoder

        ↓

Latent Space (Mean & Variance)

        ↓

   Sampling Layer

        ↓

     Decoder

        ↓

Generated / Reconstructed Image
```

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/jethin-george/vae-handwritten-digit-generator.git
```

2. Install the required packages.

```bash
pip install -r requirements.txt
```

3. Open the notebook using Jupyter Notebook or Google Colab.

4. Run all cells to train the model and generate handwritten digits.

## Future Improvements

- Train on more complex datasets such as Fashion-MNIST or CIFAR-10.
- Improve image quality using Convolutional VAEs.
- Visualize the latent space interactively.
- Compare VAE performance with GANs.

## Author

**Jethin J George**

B.Tech Computer Science and Engineering  
Rajagiri School of Engineering and Technology