
# Ventilatory Pressure Prediction

A deep learning project focused on predicting airway pressure in a simulated mechanical lung environment. Developed as part of the DS50 module at the University of Technology of Belfort-Montbéliard (UTBM), France.

The project explores different neural network architectures for sequential data modelling and evaluates their ability to estimate ventilatory pressure based on ventilator input signals and lung characteristics.

## Project Overview

Mechanical ventilation involves controlling airflow and pressure to support a patient's breathing. Predicting airway pressure is an important part of understanding ventilator behaviour.

This project uses the **Google Brain - Ventilator Pressure Prediction** dataset from Kaggle. The objective is to investigate how deep learning models can learn temporal patterns from ventilator signals and predict pressure values throughout a breathing cycle.

The work includes exploratory data analysis, data preprocessing, sequence preparation, model development, training, and performance evaluation.

## Objectives

- Explore and understand the ventilator dataset through exploratory data analysis.
- Investigate relationships between ventilator input signals, lung characteristics, and airway pressure.
- Prepare sequential data for deep learning models.
- Implement and experiment with different recurrent and attention-based neural network architectures.
- Evaluate model performance using quantitative metrics and visual comparisons.
- Generate predictions on the unseen test dataset.

## Dataset

This project uses data from the **Google Brain - Ventilator Pressure Prediction** competition, hosted on Kaggle in 2021.

The dataset contains simulated ventilator data, including:

| Feature | Description |
|---|---|
| `R` | Lung resistance |
| `C` | Lung compliance |
| `time_step` | Time step within a breath |
| `u_in` | Inspiratory control input |
| `u_out` | Indicator of the expiratory phase |
| `pressure` | Airway pressure (prediction target) |

The original dataset is not included in this repository. Please download the competition data directly from Kaggle and review its applicable terms of use.

**Dataset:** [Google Brain - Ventilator Pressure Prediction](https://www.kaggle.com/competitions/ventilator-pressure-prediction)

## Notebook

The main experimentation workflow is available in:

`notebooks/ventilatory_pressure_prediction.ipynb`

The notebook covers the following stages:

### 1. Exploratory Data Analysis (EDA) and Cleaning

- Initial data inspection and duplicate checking.
- Missing-value analysis.
- Feature distribution analysis.
- Outlier investigation.
- Time-series visualisation of ventilator signals.
- Analysis of relationships between lung characteristics and pressure.
- Correlation analysis and t-SNE visualisation.

### 2. Data Preparation

- Sequential data preparation.
- Creation of input sequences.
- Dataset splitting.
- PyTorch Dataset and DataLoader implementation.

### 3. Deep Learning Models

Several neural network architectures and variations are explored:

- Recurrent Neural Network (RNN)
- Gated Recurrent Unit (GRU)
- Improved / customised GRU
- Long Short-Term Memory (LSTM)
- Customised LSTM
- Transformer
- RP-LSTM (experimental implementation)

### 4. Model Training and Experiment Tracking

- Training and validation workflows.
- Model-specific training loops.
- Experiment tracking using Weights & Biases (WandB).

### 5. Model Evaluation and Comparison

- Evaluation on unseen validation data.
- Prediction visualisation against actual pressure values.
- Comparison of model performance.
- Test dataset prediction and submission preparation.

## Technologies and Tools

- **Programming Language:** Python
- **Deep Learning:** PyTorch
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Visualisation:** Matplotlib, Seaborn
- **Experiment Tracking:** Weights & Biases (WandB)
- **Environment:** Jupyter Notebook / Kaggle

## Repository Structure

```text
ventilatory-pressure-prediction/
│
├── notebooks/
│   └── ventilatory_pressure_prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Academic Context

This project was developed as part of the DS50 module at the **University of Technology of Belfort-Montbéliard (UTBM), France**.

It provided practical experience in exploratory data analysis, sequential data processing, deep learning model implementation, experimentation, and performance evaluation.

## Dataset Attribution

If you use the dataset, please refer to and cite the original Kaggle competition:

```bibtex
@misc{ventilator-pressure-prediction,
    author = {Addison Howard and alexjyu and Daniel Suo and Will Cukierski},
    title = {Google Brain - Ventilator Pressure Prediction},
    year = {2021},
    howpublished = {\url{https://www.kaggle.com/competitions/ventilator-pressure-prediction}},
    note = {Kaggle}
}
```

Please consult the original competition rules for the applicable data usage and redistribution conditions.

---

**Developed as an academic deep learning project at UTBM.**
