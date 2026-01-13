# Understanding Inhibitory Contributions in Cortically-Inspired E/I Constrained Deep Convolutional Neural Networks

This repository contains the source code and experimental results for the Master's Thesis titled **"Understanding Inhibitory Contributions in Cortically-Inspired Excitation-Inhibition Constrained Deep Convolutional Neural Networks"**, submitted to University College London (UCL) for the MSci Natural Sciences (Neuroscience & Mathematics) program.

## Abstract

The mammalian visual cortex processes complex visual information through a hierarchy of areas, relying on the interplay between excitatory (E) and inhibitory (I) neurons. This project investigates the computational roles of this E/I balance by implementing **Dale's Principle** within a Deep Convolutional Neural Network (DCNN).

We designed a DCNN with a fixed 20% inhibitory population per layer and trained it on the CIFAR-10 object recognition task. Our findings reveal that imposing Daleian constraints does not impair task performance but profoundly shapes internal representations. The model exhibits emergent sparse coding, high-dimensional representations, and improved robustness against input perturbations compared to excitatory-only control models.

## Methodology

### Model Architecture
The architecture consists of a standard convolutional feature extractor followed by a custom Multi-Layer Perceptron (MLP) that strictly enforces Dale's Principle.

* **Feature Extraction:** 2 Convolutional layers ($3 \times 3$ kernels, 32 and 64 filters) with ReLU activation and Max Pooling.
* **Classification Head (E/I MLP):** Three fully connected layers with fixed E/I populations, followed by a linear output layer.
    * **FC1:** 1024 units (820 Excitatory / 204 Inhibitory)
    * **FC2:** 512 units (410 Excitatory / 102 Inhibitory)
    * **FC3:** 256 units (205 Excitatory / 51 Inhibitory)

### Dale's Principle Implementation
Unlike standard neural networks, weights in the E/I layers are constrained by sign throughout training:
1.  **Excitatory Units:** Weights constrained to be non-negative ($W \ge 0$).
2.  **Inhibitory Units:** Weights constrained to be non-positive ($W \le 0$).
3.  **Connectivity:** An 80/20 ratio is maintained to mimic the canonical cortical ratio.

## Key Results

### 1. Classification Performance
The Dale-constrained model achieved a mean test accuracy of **72.9% ± 0.9%** on the CIFAR-10 dataset, demonstrating that biologically plausible sign constraints do not hinder the network's capacity to learn complex visual tasks.

### 2. Emergent Sparse Coding
Without explicit sparsity constraints (e.g., L1 regularization), the E/I architecture naturally evolved sparse representations:
* **Excitatory Sparsity:** Increased monotonically with network depth (Skewness $\kappa$ rose from $\approx 0.14$ in FC1 to $\approx 4.6$ in FC3).
* **Inhibitory Activity:** Remained stable and broadly tuned, suggesting a regulatory "gain control" role.

### 3. Representational Dimensionality & Collapse
We analyzed the Effective Dimensionality ($D_{eff}$) using PCA.
* **Intact E/I Balance:** The network maintained high-dimensional representations in deeper layers ($D_{eff} \approx 18$).
* **Inhibitory Silencing:** Ablating inhibitory units post-training caused a drastic collapse in dimensionality ($D_{eff}$ dropped to $\approx 2.3$) and a loss of class separability in t-SNE visualizations.

### 4. Generalization and Robustness
When tested on heavily augmented datasets (random crops, flips, noise, and distortion), the E/I model outperformed a control model consisting solely of excitatory units.
* **E/I Model Accuracy:** 28.66%
* **E-Only Control Accuracy:** 25.88%
* **Relative Improvement:** ~10.7%

## Installation

### Prerequisites
* Python 3.8+
* PyTorch
* Torchvision
* Matplotlib
* Numpy

### Setup
Clone the repository and install the required packages:

```bash
git clone [https://github.com/yourusername/cortical-ei-dcnn.git](https://github.com/yourusername/cortical-ei-dcnn.git)
cd cortical-ei-dcnn
pip install torch torchvision matplotlib numpy
