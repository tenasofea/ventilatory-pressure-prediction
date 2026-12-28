
# Ventilatory Pressure Prediction

A deep learning project exploring the prediction of airway pressure in a simulated mechanical lung environment. Developed as part of the DS50 module at the University of Technology of Belfort-Montbéliard (UTBM), France.

This project investigates different neural network architectures for sequential data modelling and their application to predicting ventilatory pressure based on ventilator input signals and lung characteristics.

## Project Overview

Mechanical ventilation involves controlling airflow and pressure to support a patient's breathing. Predicting airway pressure is an important aspect of understanding ventilator behaviour.

This project uses the **Google Brain - Ventilator Pressure Prediction** dataset from Kaggle. The objective is to explore how deep learning models can learn temporal patterns from ventilator signals and predict pressure values throughout a breathing cycle.

The project covers exploratory data analysis, data preprocessing, sequence preparation, neural network implementation, model training, and performance evaluation.

## Objectives

- Explore and understand the ventilator dataset through exploratory data analysis.
- Investigate relationships between ventilator input signals, lung characteristics, and airway pressure.
- Prepare sequential data for deep learning models.
- Implement and experiment with different neural network architectures.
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

## Project Workflow

The main experimentation workflow is available in:

`ventilatory_pressure_prediction.ipynb`

The notebook includes the following stages:

### 1. Exploratory Data Analysis and Cleaning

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
- Customised GRU
- Long Short-Term Memory (LSTM)
- Customised LSTM
- Transformer
- RP-LSTM (experimental implementation)

### 4. Model Training and Experiment Tracking

- Training and validation workflows.
- Model-specific training loops.
- Experiment tracking using Weights & Biases (WandB).

### 5. Model Evaluation and Prediction

- Evaluation using Mean Squared Error (MSE), Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R².
- Visualisation of actual and predicted pressure values.
- Model performance comparison.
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
├── ventilatory_pressure_prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Usage

1. Clone this repository:

   ```bash
   git clone https://github.com/tenasofea/ventilatory-pressure-prediction.git
   ```

2. Navigate to the project directory:

   ```bash
   cd ventilatory-pressure-prediction
   ```

3. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Download the competition dataset from Kaggle and place the required files in the appropriate working directory expected by the notebook.

5. Open the notebook using Jupyter Notebook or JupyterLab:

   ```bash
   jupyter notebook ventilatory_pressure_prediction.ipynb
   ```

   Alternatively, the notebook can be opened and executed in Google Colab or Kaggle after configuring the dataset paths.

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
