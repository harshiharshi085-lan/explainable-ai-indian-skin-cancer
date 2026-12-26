# Explainable AI for Indian Skin Cancer

## Project Overview

This project focuses on developing an Explainable Artificial Intelligence (XAI) framework for skin-lesion analysis, with emphasis on Indian skin and clinical imaging conditions.

The framework explores deep-learning-based skin-lesion classification, clinical skin-disorder classification and explainability techniques to make AI predictions more interpretable.

## Project Modules

### Module 1: 2D Skin-Lesion Classification
- Datasets: HAM10000, PAD-UFES-20 and ISIC datasets.
- Model: MobileNetV2.
- Classification: Benign and malignant.
- Explainability: Grad-CAM, LIME and SHAP.

### Module 2: DermaCon-IN Classification
- Dataset: DermaCon-IN.
- Model: EfficientNetB0.
- Classification: Eight skin-disorder categories.
- Explainability: Grad-CAM, LIME and SHAP.
- Additional analysis: Skin-tone fairness and image–metadata fusion.

### Future Development
- Native 3D OCTA image analysis.
- 3D U-Net segmentation.
- Paired 2D–3D feature fusion.
- Advanced explainability and model integration.

## Technologies Used
- Python
- TensorFlow and Keras
- MobileNetV2
- EfficientNetB0
- NumPy and Pandas
- OpenCV and Pillow
- Scikit-learn
- Grad-CAM, LIME and SHAP

## Project Status

Phase-1 implementation includes the 2D skin-lesion classification and DermaCon-IN classification experiments. Native 3D OCTA analysis and complete system integration are planned for the next phase.

## Disclaimer

This is an academic research project. Its outputs are experimental and are not intended to replace professional medical diagnosis or clinical assessment.
