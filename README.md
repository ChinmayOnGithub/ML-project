# Multimodal Analysis of Cognitive Decline in Alzheimer's Disease: An Integrated MRI and Clinical Feature Perspective

This project develops a multimodal machine learning framework to assess cognitive decline in Alzheimer's disease patients using clinical features and MRI brain scans. The model classifies patients into dementia severity categories by integrating numerical clinical data with neuroimaging features extracted from MRI scans.

## Dataset
**OASIS (Open Access Series of Imaging Studies)**: Provided by the Washington University Alzheimer's Disease Research Center.

### Clinical Features (Numerical Data):
- **Demographics**: Age, Gender, Education Level, Socioeconomic Status (SES)
- **Cognitive Assessment**: MMSE (Mini-Mental State Examination score, 0-30 scale)
- **Brain Volumetric Measures**: 
  - eTIV (Estimated Total Intracranial Volume)
  - nWBV (Normalized Whole Brain Volume)
  - ASF (Atlas Scaling Factor)
- **Clinical Rating**: CDR (Clinical Dementia Rating)

### Neuroimaging Data:
- **MRI Brain Scans**: T1-weighted structural MRI images
- **Image Preprocessing**: Resized to 256x256, normalized pixel values
- **Training Set**: 795 images
- **Test Set**: 201 images

### Target Variable:
**Dementia Categories**: 4-class classification
- No Dementia
- Mild Dementia
- Moderate Dementia
- Severe Dementia

## Methodology

### 1. Data Preprocessing
- Missing value imputation using mean strategy
- Label encoding for categorical variables (Gender, Hand)
- Feature scaling using StandardScaler
- MRI image normalization and augmentation

### 2. Classification Models

#### Clinical Feature Analysis (Numerical Data):
- **K-Nearest Neighbors (KNN)**: Distance-based classification
- **Support Vector Machine (SVM)**: Kernel-based classification
- **Logistic Regression**: Linear probabilistic model
- **Random Forest**: Ensemble of decision trees
- **Boosting Methods**: AdaBoost, Gradient Boosting, XGBoost

#### MRI Image Analysis (Deep Learning):
- **Custom CNN Architectures**: CNN1, CNN2
- **Transfer Learning Models**:
  - **Xception**: Depthwise separable convolutions (Best performance)
  - **MobileNetV2**: Lightweight efficient architecture
  - **ResNet50**: Deep residual learning
  - **InceptionV3**: Multi-scale feature extraction

### 3. Multimodal Fusion
- **Late Fusion Strategy**: Combining predictions from clinical and imaging models
- **Voting Classifier**: Random Forest + XGBoost ensemble
- **Final Output**: Dementia category prediction

## Performance Results

### Clinical Feature Models:

| Algorithm                   | Accuracy | Precision | Recall | F1-Score | Cohen Kappa | Matthews Corr. |
|-----------------------------|----------|-----------|--------|----------|-------------|----------------|
| **K-Nearest Neighbors**     | 0.791    | 0.82      | 0.79   | 0.80     | 0.672       | 0.674          |
| **Support Vector Machine**  | 0.896    | 0.88      | 0.90   | 0.89     | 0.831       | 0.832          |
| **Logistic Regression**     | 0.945    | 0.95      | 0.95   | 0.94     | 0.912       | 0.913          |
| **Random Forest**           | 0.995    | 0.998     | 0.998  | 0.996    | 0.992       | 0.992          |

**Best Clinical Model**: Random Forest (99.5% accuracy)

### Ensemble Boosting Methods:

| Algorithm                          | Accuracy | Precision | Recall | F1-Score | Cohen Kappa |
|------------------------------------|----------|-----------|--------|----------|-------------|
| **AdaBoost + Random Forest**       | 0.950    | 0.916     | 0.950  | 0.930    | 0.919       |
| **Gradient Boosting + Random Forest** | 0.985 | 0.985     | 0.985  | 0.985    | 0.976       |
| **Random Forest + XGBoost**        | 0.995    | 0.996     | 0.995  | 0.995    | 0.992       |

**Best Ensemble**: Random Forest + XGBoost (99.5% accuracy)

### MRI-based Deep Learning Models:

| Model           | Training Accuracy | Validation Accuracy | Training Loss | Validation Loss |
|-----------------|-------------------|---------------------|---------------|-----------------|
| **Xception**    | 99.98%            | 99.51%              | 0.0056        | 0.0071          |
| **MobileNetV2** | 99.13%            | 99.51%              | 0.0247        | 0.0233          |
| **ResNet50**    | 99.62%            | 98.51%              | 0.0534        | 0.0552          |
| **InceptionV3** | 99.12%            | 98.51%              | 0.0542        | 0.0947          |
| **CNN1**        | 80.63%            | 93.03%              | 0.4633        | 0.4099          |
| **CNN2**        | 49.31%            | 48.76%              | 1.1722        | 1.2789          |

**Best MRI Model**: Xception (99.51% validation accuracy)

### Model Performance Ranking:

**Clinical Models**:
1. Random Forest (99.5%)
2. Logistic Regression (94.5%)
3. SVM (89.6%)
4. KNN (79.1%)

**Boosting Methods**:
1. XGBoost (99.5%)
2. Gradient Boosting (98.5%)
3. AdaBoost (95.0%)

**Deep Learning Models**:
1. Xception (99.51%)
2. MobileNetV2 (99.51%)
3. ResNet50 (98.51%)
4. InceptionV3 (98.51%)

## Project Structure

```
├── Data_Preprocessing.ipynb          # Data cleaning and preprocessing
├── Dataset Statistical Analysis/     # Exploratory data analysis
│   ├── MRI-Images.ipynb
│   └── Numerical.ipynb
├── Numerical/                        # Clinical feature models
│   ├── Algorithms.ipynb             # ML algorithms comparison
│   └── Boosters.ipynb               # Ensemble boosting methods
├── MRI Images/                       # Deep learning models for MRI
│   ├── CNN1.ipynb
│   ├── CNN2.ipynb
│   ├── InceptionV3.ipynb
│   ├── MobileNetV2.ipynb
│   ├── ResNet50.ipynb
│   └── Xception.ipynb
├── Fusion_Final.ipynb                # Multimodal fusion (RF + XGBoost)
├── Test Data/                        # Test samples
├── README.md                         # Project documentation
└── requirements.txt                  # Python dependencies
```

## Key Findings

1. **Excellent Performance**: Both clinical and MRI models achieve >99% accuracy
2. **Clinical Features**: Random Forest and XGBoost perform exceptionally well
3. **MRI Analysis**: Xception architecture provides best results with minimal overfitting
4. **Multimodal Fusion**: Combining both modalities ensures robust predictions
5. **Transfer Learning**: Pre-trained models significantly outperform custom CNNs

## Clinical Significance

- **Early Detection**: High accuracy enables reliable early diagnosis
- **Comprehensive Assessment**: Integration of clinical and imaging data
- **Treatment Planning**: Accurate severity classification guides intervention strategies
- **Monitoring**: Track disease progression across dementia stages

## Requirements

```
python >= 3.8
tensorflow >= 2.10
keras >= 2.10
scikit-learn >= 1.0
xgboost >= 1.5
pandas >= 1.3
numpy >= 1.21
matplotlib >= 3.4
seaborn >= 0.11
openpyxl >= 3.0
```

## Installation & Usage

```bash
# Install dependencies
pip install -r requirements.txt

# Run notebooks in order:
# 1. Data_Preprocessing.ipynb
# 2. Numerical/Algorithms.ipynb
# 3. MRI Images/Xception.ipynb
# 4. Fusion_Final.ipynb
```

## Evaluation Metrics

- **Accuracy**: Overall classification correctness
- **Precision**: Positive prediction accuracy
- **Recall**: True positive detection rate
- **F1-Score**: Harmonic mean of precision and recall
- **Cohen Kappa**: Agreement measure accounting for chance
- **Matthews Correlation Coefficient**: Balanced measure for imbalanced classes

## Future Enhancements

- Implement regression models for continuous MMSE score prediction
- Add longitudinal analysis for temporal progression tracking
- Develop explainable AI visualizations (Grad-CAM, SHAP)
- Create web-based deployment interface
- Extend to other neurodegenerative diseases

## Citation

```
Multimodal Analysis of Cognitive Decline in Alzheimer's Disease
Dataset: OASIS - Open Access Series of Imaging Studies
Washington University Alzheimer's Disease Research Center
```

## License

This project uses the publicly available OASIS dataset for research purposes.
