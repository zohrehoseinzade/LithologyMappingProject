# Lithology Mapping using Machine & Deep Learning

 📌 Overview
Lithology mapping is a key application of remote sensing in mineral exploration and geology. However, discriminating rock units using multispectral data is challenging due to the spectral similarity of rocks and the complexity of spatial patterns. 

This project aims to evaluate and compare the performance of **10 machine learning and deep learning algorithms** in discriminating rock units using **Sentinel-2** satellite imagery.

 🔬 Methodology
The research consists of two general approaches:

 1. Classic Pixel-based Methods (Spectral Vectors Only)
- Random Forest (RF)
- Extra Trees (ET)
- LightGBM
- SVM-SGD
- K-Nearest Neighbors (KNN)
- Multi-Layer Perceptron (MLP)

 2. Modern Deep Learning Methods (Spatial Patches)
Capable of simultaneously extracting spatial and spectral features:
- CNN (with 1×1 and 3×3 convolutions)
- LSTM
- DenseNet
- ResNet

*Note: Model training was performed using 70% of the data, while validation was conducted on the remaining 30%.*

 📊 Evaluation Metrics
Model performance was evaluated using:
- Overall Accuracy (OA)
- Kappa Coefficient
- Matthews Correlation Coefficient (MCC)
- Average Accuracy (AA)

 🏆 Key Results
- **Machine Learning Models:** Performed poorly (max OA of 43%, Kappa of 0.28). Due to ignoring spatial information, they failed to detect minority classes.
- **Deep Learning Models:** Showed excellent performance (OA exceeding 99%, Kappa coefficients near 1).
- **LSTM:** Performed weaker (OA = 87.8%) compared to convolutional models, confirming the critical importance of spatial neighborhood information.
- **Best Model:** CNN with 3×3 convolution achieved the best balance between accuracy and speed (Training time: 205 seconds, Accuracy: 99.1%).

 💡 Conclusion
The findings indicate that deep learning and spatial patch-based approaches have a decisive advantage over classic pixel-based methods in lithology mapping and can fundamentally revolutionize the automation of geological mapping.

---
*Keywords: Remote Sensing, Lithology Mapping, Sentinel-2, Machine Learning, Deep Learning, Spatial-Spectral Features*
