trained on a dataset containing images of 20 different skin conditions. The aim is to assist dermatologists and healthcare professionals in making accurate and timely diagnoses.
Dataset
Dataset Name: 20 Skin Diseases Dataset
Number of Classes: 20 different skin diseases, including Acne, Actinic Carcinoma, Atopic Dermatitis, Bullous Disease, Cellulitis, Eczema, Drug Eruptions, Herpes, HPV, Light Diseases, Lupus, Melanoma, Poison IVY, and others.
Data Type: Image data (clinical photos of skin lesions).
skin-disease-classification/
│
├── data/
│   ├── train/
│   ├── test/
│   └── validation/
├── src/
│   ├── preprocessing.py
│   ├── train.py
│   ├── evaluate.py
│   └── utils.py
├── models/
├── notebooks/
└── README.md
Results
The model achieves a classification accuracy of approximately XX% on the unseen test data.
Confusion matrix and per-class precision/recall provided in the results folder.
Features
20-class multi-label classification.
Automated preprocessing and augmentation pipeline.
End-to-end training, validation, and testing scripts.
Easily extensible to new classes or architectures.
Limitations
Dataset biases due to class imbalance or image quality.
Model performance may vary on unseen, real-world data.
Citations and References
Dataset: [Kaggle - 20 Skin Diseases Dataset]
Related Work: [Skin Disease Classification using Deep Learning]
