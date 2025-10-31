# 👗 Deep Fashion Classifier

A deep learning neural network built with TensorFlow and Keras to classify images from the Fashion MNIST dataset into 10 clothing categories.  
This model achieves around 91% accuracy on the test set.

---

## 🪄 Project Overview
This project demonstrates image classification using a fully connected neural network trained on the Fashion MNIST dataset.  
It applies deep learning techniques such as ReLU activation, Dropout regularization, and Adam optimization to achieve strong generalization performance.

---

## 👕 Dataset Information
- Dataset: [Fashion MNIST](https://github.com/zalandoresearch/fashion-mnist)  
- Training Images: 60,000  
- Testing Images: 10,000  
- Image Size: 28×28 pixels (grayscale)  
- Classes:  
  T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot

---

## 🧩 Model Architecture
| Layer Type | Details |
|-------------|----------|
| Flatten     | Input layer (28×28 → 784) |
| Dense       | 256 neurons, ReLU activation |
| Dropout     | 0.3 |
| Dense       | 128 neurons, ReLU activation |
| Dropout     | 0.3 |
| Dense       | 10 neurons, Softmax activation |

---

## ⚙️ Training Configuration
- Optimizer: Adam  
- Loss Function: Sparse Categorical Crossentropy  
- Epochs: 20  
- Batch Size: 128  
- Validation Split: 20%  

---


✅ Dropout layers reduced overfitting  
✅ He initialization improved convergence  
✅ Stable performance across multiple runs  

---

## 📈 Visualization
Training progress (accuracy and loss) was visualized to track learning behavior.

`python
plt.plot(history.history['accuracy'], label='Train Accuracy')
plt.plot(history.history['val_accuracy'], label='Validation Accuracy')
plt.legend()
plt.title('Model Accuracy over Epochs')


---

🖼️ Example Prediction

True: Dress | Predicted: Dress ✅


---

🔧 Requirements

Install the dependencies:

pip install tensorflow numpy matplotlib

Run the project:

python deep_fashion_classifier.py


---

📂 Files Included

File Description

deep_fashion_classifier.py Main Python script for training and evaluation
README.md Project documentation



---

🚀 Future Improvements

Upgrade to a Convolutional Neural Network (CNN) for higher accuracy

Add a Streamlit interface for live user predictions

Experiment with learning rate schedules and batch normalization



---

✨ Author

Rana Walid Bishr Khalil



---

💙 Made with TensorFlow & Keras

  

---

🧩 GitHub setup summary:
- Repository name: `deep-fashion-classifier`  
- Description:  
  > Deep learning neural network for classifying Fashion MNIST images using TensorFlow and Keras (91% accuracy)

---
