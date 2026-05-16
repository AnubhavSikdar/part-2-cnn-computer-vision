# Part 2: CNN Based Image Classification

## Task 1: Problem Identification

### Problem Type
Image Classification

### Explanation
The dataset contains product images divided into 4 categories:
- normal
- scratch
- dent
- stain

The model predicts one label for each image, so this is an image classification problem.

---

# Task 6: CNN Concept Explanation

## 1. What is Convolution?
Convolution is a process where a small filter moves over the image to detect features like edges, textures, and shapes.

It helps CNN understand important patterns from images.

---

## 2. Why is Pooling Used?
Pooling reduces image size and keeps important features.

Benefits:
- Reduces computation
- Makes model faster
- Helps avoid overfitting

Max Pooling is commonly used in CNNs.

---

## 3. Why is ReLU Used?
ReLU activation function converts negative values to 0 and keeps positive values.

Benefits:
- Adds non-linearity
- Faster training
- Helps deep networks learn better

---

## 4. Why CNN is Better than Normal Neural Networks for Images?
CNN works better for images because:
- It captures spatial features
- Uses fewer parameters
- Detects patterns like edges and textures automatically

Regular neural networks treat every pixel independently, which is inefficient for image data.

---

# Task 7: Business Use Case Mapping

## Domain
Manufacturing Quality Inspection

## Use Case
A CNN model can automatically detect defective products on a manufacturing line.

The camera captures product images and the model classifies them as:
- Normal
- Scratch
- Dent
- Stain

## Benefits
- Reduces manual inspection
- Faster defect detection
- Improves product quality
- Saves time and cost

---

# Repository Structure

- notebook.ipynb → Complete implementation
- requirements.txt → Required libraries
- results/ → Accuracy graphs and confusion matrix
- sample_predictions/ → Predicted image outputs
- train_model.py → Model training script