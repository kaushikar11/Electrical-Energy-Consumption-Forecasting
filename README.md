# Energy Consumption Forecasting

A machine learning project for forecasting energy consumption in a Computer Science Department using both traditional ML models and deep learning (LSTM) approaches.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Models](#models)
- [Results](#results)
- [Dependencies](#dependencies)
- [File Descriptions](#file-descriptions)

## 🎯 Overview

This project implements and compares multiple machine learning approaches for time series forecasting of energy consumption:

- **Traditional ML Models**: Linear Regression, KNN, Random Forest, SVR
- **Deep Learning**: LSTM (Long Short-Term Memory) networks
- **Best Model**: Support Vector Regressor (SVR) with R² score of 0.723

The project uses minute-level energy consumption data from a CS Department to predict future energy usage patterns.

## ✨ Features

- 🔄 **Multiple Model Comparison**: Compare 4 traditional ML models and LSTM
- 📊 **Time Series Forecasting**: Predict energy consumption with configurable lag windows
- 🎯 **Interactive Interface**: User-friendly notebook for selecting specific labs/departments
- 📈 **Visualization**: Generate prediction plots comparing actual vs forecasted values
- 💾 **Model Checkpointing**: Save best performing models automatically
- 🔮 **Extended Forecasting**: Predict multiple steps ahead into the future

## 📁 Project Structure

```
implementation/
├── README.md                              # This file
├── energy_forecast_lstm_main.ipynb       # Main LSTM implementation (interactive)
├── energy_forecast_lstm_colab.ipynb      # Colab version with extended forecasting
├── energy_forecast_ml_comparison.ipynb   # Traditional ML models comparison
├── energy_forecast_lstm_reference.ipynb  # Reference LSTM implementation
├── energy_cs_dept_data.csv               # Primary dataset (minute-level data)
├── energy_data_original.xlsx             # Original energy data
├── lstm_best_model.hdf5                  # Best trained LSTM model
├── weights-improvement-01-53.91.hdf5     # Model checkpoint
├── prediction_linear_regression.png       # LR prediction visualization
├── prediction_knn.png                     # KNN prediction visualization
├── prediction_random_forest.png           # RF prediction visualization
├── prediction_svr.png                     # SVR prediction visualization (best)
└── report_inlab_intern.docx              # Project report
```

## 🚀 Installation

### Prerequisites

- Python 3.7+
- Jupyter Notebook or JupyterLab
- Required Python packages (see [Dependencies](#dependencies))

### Setup

1. **Clone or download this repository**

2. **Install required packages**:
```bash
pip install pandas numpy keras tensorflow scikit-learn matplotlib
```

3. **For Google Colab version**:
   - Upload the notebook to Google Colab
   - The notebook will handle file uploads automatically

## 💻 Usage

### Option 1: LSTM Forecasting (Main Notebook)

1. Open `energy_forecast_lstm_main.ipynb` in Jupyter Notebook
2. Run all cells to load dependencies and data
3. When prompted, enter the lab name you want to forecast (e.g., "CS DEPT")
4. The model will:
   - Train an LSTM model with your data
   - Save the best model to `lstm_best_model.hdf5`
   - Generate predictions and visualization

**Example**:
```python
# The notebook will prompt:
header_selection = input("Enter specific lab : ")
# Enter: CS DEPT
```

### Option 2: Traditional ML Comparison

1. Open `energy_forecast_ml_comparison.ipynb`
2. Run all cells sequentially
3. The notebook will:
   - Train 4 different ML models
   - Compare their performance using cross-validation
   - Generate prediction plots for each model
   - Display which model performs best

### Option 3: Extended Forecasting (Colab)

1. Open `energy_forecast_lstm_colab.ipynb` in Google Colab
2. Upload your data file when prompted
3. Run all cells
4. The model can forecast up to 1680 steps ahead (28 hours)

## 🤖 Models

### Traditional ML Models

| Model | R² Score | Total Error | Description |
|-------|----------|-------------|-------------|
| **SVR** | 0.723 | 4.11 | ⭐ **Best** - Support Vector Regression with linear kernel |
| **LR** | 0.723 | 25.92 | Linear Regression baseline |
| **KNN** | 0.708 | 4.94 | K-Nearest Neighbors for non-linear patterns |
| **RF** | 0.658 | 4.20 | Random Forest with 30 estimators |

### LSTM Model

- **Architecture**: LSTM(50) → Dense(1)
- **Input**: 24 time steps (lag window)
- **Optimizer**: Adam
- **Loss**: Mean Squared Error (MSE)
- **Batch Size**: 256
- **Epochs**: 20
- **Best Use Case**: Long-term forecasting and capturing complex temporal dependencies

## 📊 Results

### Model Performance Summary

**Test Results** (Actual Total: 4869.30):
- **SVR**: 4865.19 (error: 4.11) ⭐ **Winner**
- **KNN**: 4864.36 (error: 4.94)
- **RF**: 4865.10 (error: 4.20)
- **LR**: 4843.38 (error: 25.92)

### Key Findings

1. **SVR performs best** for total consumption prediction with minimal error
2. **Traditional ML models** show competitive performance with simpler architecture
3. **LSTM models** excel at:
   - Long-term forecasting (multi-step ahead predictions)
   - Capturing complex temporal dependencies
   - Sequence-based pattern recognition

## 📦 Dependencies

```python
pandas>=1.3.0          # Data manipulation
numpy>=1.21.0          # Numerical computing
keras>=2.6.0           # Deep learning framework
tensorflow>=2.6.0     # Backend for Keras
scikit-learn>=0.24.0  # Machine learning models
matplotlib>=3.4.0     # Visualization
```

Install all dependencies:
```bash
pip install pandas numpy keras tensorflow scikit-learn matplotlib
```

## 📄 File Descriptions

### Notebooks

- **`energy_forecast_lstm_main.ipynb`**: Main interactive LSTM implementation
  - User can select specific lab/department
  - Trains and saves best model
  - Generates predictions and plots

- **`energy_forecast_lstm_colab.ipynb`**: Google Colab version
  - Includes extended forecasting (1680 steps ahead)
  - Handles file uploads automatically
  - Creates future datetime ranges

- **`energy_forecast_ml_comparison.ipynb`**: Traditional ML comparison
  - Implements 4 ML models
  - Cross-validation with TimeSeriesSplit
  - Generates comparison plots

- **`energy_forecast_lstm_reference.ipynb`**: Reference implementation
  - Weekly forecasting approach
  - Loads data from external sources
  - Useful for learning LSTM concepts

### Data Files

- **`energy_cs_dept_data.csv`**: Primary dataset
  - Minute-level energy consumption
  - Date range: March 2022 onwards
  - ~6,835 data points
  - Format: Datetime, CS DEPT (energy values)

- **`energy_data_original.xlsx`**: Original dataset
  - May contain multiple departments/labs
  - Excel format for easy viewing

### Model Files

- **`lstm_best_model.hdf5`**: Best trained LSTM model
  - Saved automatically during training
  - Can be loaded for predictions without retraining

- **`weights-improvement-01-53.91.hdf5`**: Training checkpoint
  - Intermediate model weights
  - Validation loss: 53.91

### Visualizations

- **`prediction_*.png`**: Prediction plots for each model
  - Shows actual vs predicted energy consumption
  - Time series visualization

## 🎓 Supported Labs/Departments

The system supports forecasting for multiple labs:
- CS DEPT
- SOFTWARE ENGG LAB
- MICROSOFT TECH LAB
- MULTIMEDIA LAB
- 20 KVA UPS 1 & 2
- DATA CENTRE A/C
- LIGHTING DB
- DATA CENTER
- MULTICORE LAB
- YAHOO PROCESSING LAB
- SEMINAR HALL
- NETWORK LAB
- SSE

## 🔧 Configuration

### LSTM Model Parameters

You can modify these parameters in the notebooks:

```python
deep_learner = DeepModelTS(
    data = d,
    Y_var = 'CS DEPT',        # Target variable
    lag = 24,                 # Number of time steps to look back
    LSTM_layer_depth = 50,    # Number of LSTM neurons
    epochs = 20,              # Training epochs
    batch_size = 256,         # Batch size
    train_test_split = 0.20   # 20% for testing
)
```

### ML Model Parameters

Modify model parameters in `energy_forecast_ml_comparison.ipynb`:

```python
# Example: SVR configuration
SVR(gamma='auto', C=10, kernel='linear')

# Example: Random Forest
RandomForestRegressor(n_estimators=30)
```

## 📈 Data Characteristics

- **Temporal Resolution**: 1-minute intervals
- **Value Range**: 2.35 - 3.7 (likely in kW)
- **Pattern**: Cyclical patterns (daily/weekly cycles)
- **Train Period**: Up to 2022-03-18 00:45
- **Test Period**: From 2022-03-18 00:47 onwards

## 🎯 Applications

- **Energy Cost Estimation**: Predict future energy costs
- **Load Balancing**: Optimize energy distribution
- **Anomaly Detection**: Identify unusual consumption patterns
- **Demand Forecasting**: Plan for energy requirements
- **Resource Allocation**: Efficient resource management

## 📝 Notes

- The LSTM model uses a lag window of 24 time steps by default
- Models are evaluated using time series cross-validation (respects temporal order)
- Best model (SVR) achieves R² score of 0.723
- All visualizations are saved as PNG files automatically

## 🤝 Contributing

Feel free to:
- Add more features (external features like weather, occupancy)
- Improve model architectures
- Add hyperparameter tuning
- Enhance visualization

## 📚 References

- Research paper: `research_paper_energy_forecasting.pdf`
- Project report: `report_inlab_intern.docx`

## ✅ Summary

This project successfully demonstrates:
- ✅ Multiple modeling approaches (ML and DL)
- ✅ Comprehensive model comparison
- ✅ Practical energy forecasting application
- ✅ Best model: SVR with 0.723 R² score

**Best Model**: Support Vector Regressor (SVR) - Closest to actual total consumption with error of only 4.11

---

**Author**: Kaushik  
**Project**: Energy Consumption Forecasting  
**Course**: Design Thinking (Semester 3)

