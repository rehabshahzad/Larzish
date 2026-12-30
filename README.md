# Larzish — Earthquake Detection Using Fibre-Optic Sensing

Larzish is a machine learning project that explores the potential of existing fibre-optic infrastructure for earthquake monitoring using Distributed Acoustic Sensing (DAS).

The project classifies seismic recordings into earthquakes and background noise using classical machine learning, signal processing and engineered features.

## Motivation

Traditional seismic monitoring stations have limited geographical coverage. Existing fibre-optic infrastructure could complement these stations by providing additional seismic observations, particularly in underserved regions.

## Dataset

[Stanford Fiber-Optic DAS Array — Earthquake Detection Dataset](https://zenodo.org/records/6344570)

- **Total recordings:** 2,012
- **Channels per recording:** 288
- **Sampling frequency:** 25 Hz
- **Recording duration:** 27.8 seconds
- **Classification:** Earthquake vs Background Noise

## Methodology

- Exploratory data analysis and signal visualisation.
- Cosine similarity and connected components for identifying related recordings (twins).
- GroupKFold cross-validation to minimise data leakage.
- Feature engineering and hyperparameter optimisation.
- Model comparison and ensemble experimentation.
- Feature ablation to evaluate feature importance.
- Domain adaptation and generalisability analysis across unseen cable sections.

## Engineered Features

Seven features were extracted from each seismic recording:

| Category | Features |
|---|---|
| Temporal | RMS Loudness, Peak-to-Peak |
| Frequency | Low-Frequency Power, Spectral Centroid |
| Spatial | Neighbour Correlation |
| Spatiotemporal | Burst, Togetherness |

## Model Comparison

| Model | Evaluation F1-Score |
|---|---:|
| Energy Baseline | 0.767 |
| Random Forest | 0.789 |
| XGBoost | 0.776 |
| KNN | 0.796 |
| **SVM** | **0.814** |

The Support Vector Machine (SVM) was selected as the final model based on grouped cross-validation and evaluation performance.

## Final Test Results

| Metric | Result |
|---|---:|
| Accuracy | 84.2% |
| Precision | 78.3% |
| Recall | 94.7% |
| F1-Score | 85.7% |

## Key Findings

- Detected 54 out of 57 earthquake recordings.
- Reduced false alarms by 57.1% compared with the energy baseline.
- Identified 859 similarity groups to minimise data leakage.
- Burst and togetherness provided the largest contribution in feature ablation.
- Local standardisation improved F1-score from 0.600 to 0.709 on the most challenging unseen cable section.

## Technologies

Python · NumPy · Pandas · SciPy · Scikit-learn · XGBoost · TensorFlow · Matplotlib · Google Colab

## How to Run

1. Download the Jupyter Notebook (.ipynb).
2. Open it in Google Colab.
3. Download the dataset from the link above.
4. Update the dataset and project directory paths.
5. Run the notebook cells sequentially.

## Limitations

The project uses recordings from a single geographical location. Further validation across independent fibre-optic networks is required to establish geographical generalisability.

The system focuses on earthquake detection rather than earthquake prediction.
