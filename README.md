# Deepfake Arms Race: GAN Generation & Cross-Forger Detection

An empirical study of synthetic image generation and CNN-based deepfake detection using three GAN architectures (**Vanilla GAN**, **Conditional GAN**, and **Compact Conditional StyleGAN with AdaIN**) trained on MNIST as a fast proxy benchmark.

## Key Findings
- **In-Domain Detection:**
  - `Vanilla GAN` Detector (all digits): **94.88% – 96.63%** test accuracy
  - `cGAN` Detector (target digit): **97.12% – 97.75%** test accuracy
  - `StyleGAN` Detector (target digit): **100.00%** test accuracy
- **Asymmetric Cross-Forger Generalization:**
  - The **cGAN detector** generalized well to unseen **StyleGAN** fakes (**97.37% – 98.12%** accuracy).
  - The **StyleGAN detector** collapsed to **50.00%** (random guessing) on **cGAN** fakes, demonstrating that single-generator detectors can overfit to narrow upsampling/AdaIN fingerprints.

## Tech Stack
- Python, TensorFlow / Keras, NumPy, scikit-learn, matplotlib
