# CNN for CIFAR-10 Image Classification

This project builds a deep learning model using a Convolutional Neural Network (CNN) to classify images from the CIFAR-10 dataset. The goal is to automatically recognize and categorize images into predefined classes, demonstrating how CNNs can effectively extract spatial features and perform image classification tasks with high accuracy. This project highlights the practical application of deep learning in computer vision.

### CIFAR-10 Image Classification System

The dataset consists of 60,000 colored images of size 32×32 pixels, divided into 10 different classes such as airplanes, automobiles, birds, cats, deer, dogs, frogs, horses, ships, and trucks. These images provide a diverse set of objects, making it an ideal dataset for training and evaluating image classification models.

After performing data preprocessing steps such as normalization and reshaping, a Convolutional Neural Network was implemented and trained using the dataset. The model learns hierarchical features from images through convolutional layers, followed by pooling layers for dimensionality reduction, and fully connected layers for classification. Activation functions like ReLU introduce non-linearity, and a softmax layer is used in the output for multi-class classification.

The model is trained and evaluated within a Jupyter Notebook, where performance is measured using accuracy and loss metrics. Visualization techniques such as training vs validation graphs help in understanding the model’s learning behavior and detecting overfitting or underfitting.

### Technologies Used

* Python
* NumPy
* Matplotlib
* TensorFlow / Keras (or PyTorch, depending on your implementation)
* Jupyter Notebook