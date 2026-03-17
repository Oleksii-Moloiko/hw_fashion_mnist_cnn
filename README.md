# Fashion MNIST Classification (CNN & VGG16)

## 📌 Project Overview
This project explores different approaches for image classification using the Fashion MNIST dataset.

We compare:
- Multilayer Perceptron (MLP)
- Custom Convolutional Neural Network (CNN)
- VGG16 (Transfer Learning + Fine-tuning)

---

## 📂 Dataset
Fashion MNIST:
- 60,000 training images
- 10,000 test images
- Image size: 28x28 (grayscale)
- 10 classes of clothing items

---

## 🧠 Models

### 1. Custom CNN
A convolutional neural network built from scratch using Keras:
- Conv2D + MaxPooling layers
- Dense layers + Dropout

**Result:**  
Test accuracy: **91.90%**

---

### 2. VGG16 (Feature Extraction)
Used pretrained VGG16 as a fixed feature extractor.

**Result:**  
Test accuracy: **86.39%**

---

### 3. VGG16 (Fine-tuning)
Unfroze top layers of VGG16 and fine-tuned the model.

**Result:**  
Test accuracy: **89.35%**

---

## 📊 Results Comparison

| Model | Test Accuracy |
|------|-------------|
| CNN | 91.90% |
| VGG16 | 86.39% |
| VGG16 + Fine-tuning | 89.35% |

---

## 📈 Conclusions

- CNN outperformed VGG16 for this task
- Transfer learning did not provide a major advantage
- Fine-tuning improved VGG16 performance
- Smaller, task-specific CNN works better for small grayscale datasets

---

## ⚙️ How to Run

1. Create virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate
