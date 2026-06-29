# 🏠 Smart Home Energy Consumption Prediction

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![Keras](https://img.shields.io/badge/Keras-2.x-red.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Processing-lightgrey.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 📖 Project Overview
This machine learning project focuses on predicting smart home energy consumption using advanced deep learning architectures. Predicting energy consumption is crucial for optimizing smart grids, reducing electricity costs, and minimizing carbon footprints. 

The project evaluates and compares multiple neural network models, including Convolutional Neural Networks (CNN), Long Short-Term Memory (LSTM), Gated Recurrent Units (GRU), and a Hybrid LSTM-CNN model, to determine the most effective approach for time-series energy forecasting.

---

## ✨ Features
- **Time-Series Forecasting**: Predicts future energy consumption based on historical usage.
- **Multiple Deep Learning Models**: Implements CNN, LSTM, GRU, and a Hybrid approach for comparative analysis.
- **Data Resampling**: Converts high-frequency data into hourly intervals for robust modeling.
- **Carbon Footprint Tracking**: Includes an analysis of the carbon footprint associated with machine learning model training in the included Excel file.

---

## 📊 Dataset
**REFIT House 2 Dataset**
The project uses the REFIT dataset, specifically from House 2, which contains high-resolution electrical consumption data from a residential home.
- **Target Variable**: `Aggregate` (Total energy consumption in Watts)
- **Timeframe**: Sept 2013 - May 2015

---

## ⚙️ Data Preprocessing
1. **Time Indexing**: Converted the `Time` column to datetime objects and set it as the index.
2. **Resampling**: Resampled the data to **1-hour (1H)** intervals and calculated the mean consumption. Forward fill (`ffill`) was applied to handle any missing values.
3. **Scaling**: Applied `MinMaxScaler` to normalize the aggregate energy consumption data to a range of [0, 1].
4. **Sequencing**: Created time-series sequences with a **window size of 24** (using the past 24 hours to predict the next hour).
5. **Data Split**: The dataset was split into 80% training data and 20% testing data.

---

## 🧠 Models Implemented
The following models were trained using the Mean Squared Error (MSE) loss function and the Adam optimizer for 20 epochs:

1. **CNN (1D Convolutional Neural Network)**
   - Extracts local temporal patterns using a `Conv1D` layer followed by `MaxPooling1D`.
2. **LSTM (Long Short-Term Memory)**
   - Captures long-term dependencies in the sequential data.
3. **GRU (Gated Recurrent Unit)**
   - A computationally efficient alternative to LSTM, using stacked `GRU` layers.
4. **Hybrid LSTM-CNN**
   - Combines the spatial feature extraction capabilities of CNN with the sequential memory of LSTM.

---

## 📈 Results
The models were evaluated using the **Mean Squared Error (MSE)** metric on the test dataset. The GRU model achieved the best performance (lowest error).

| Model | Mean Squared Error (MSE) |
|---|---|
| **GRU** | **0.00831** 🏆 |
| **LSTM** | 0.00838 |
| **Hybrid LSTM-CNN** | 0.00902 |
| **CNN** | 0.00929 |

---

## 🛠️ Technologies Used
- **Python**: Core programming language.
- **TensorFlow & Keras**: Deep learning framework used for model building and training.
- **Pandas**: Data manipulation and resampling.
- **NumPy**: Numerical computing and array operations.
- **Scikit-Learn**: Data scaling (`MinMaxScaler`) and performance metrics (`mean_squared_error`).
- **Matplotlib**: Data visualization and plotting.

---

## 📁 Project Structure
```
├── makine.ipynb                                     # Main Jupyter Notebook containing data preprocessing, model training, and evaluation
├── Makina Öğrenmesi Karbon Ayak İzi Tablosu.xlsx   # Carbon footprint calculation for the ML project
├── akıllı ev enerji tüketimm tahmini son haliii.docx # Detailed project report (Turkish)
├── zz1 (2).pdf                                      # Additional project documentation/presentation
└── README.md                                        # Project documentation (this file)
```

---

## 🚀 Installation & Usage

### Prerequisites
Make sure you have Python 3.8+ installed. You can use pip to install the required libraries:

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib jupyter
```

### Running the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/kutlumelike/smart-home-energy-prediction.git
   cd smart-home-energy-prediction
   ```
2. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Open `makine.ipynb` and run the cells sequentially. Make sure to download the REFIT dataset and place `House_2.csv` in the appropriate directory as specified in the notebook.

---

## 🔮 Future Improvements
- **Multivariate Forecasting**: Incorporate individual appliance consumption data (Appliance 1-9) as additional features to improve prediction accuracy.
- **Hyperparameter Tuning**: Use techniques like Grid Search or Bayesian Optimization to find the optimal hyperparameters for the deep learning models.
- **Deployment**: Create a Flask or FastAPI web service to serve the trained model and predict energy consumption in real-time.
- **Transformer Models**: Experiment with modern Time-Series Transformers (e.g., Informer, Autoformer) for potentially better long-range forecasting.

---

## 👨‍💻 Author
**Melike Kutlu**
- GitHub: [@kutlumelike](https://github.com/kutlumelike)

---
*Feel free to star ⭐ this repository if you found it helpful!*
