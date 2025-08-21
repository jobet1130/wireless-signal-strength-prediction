# 📡 Wireless Signal Strength Prediction

This project predicts **wireless signal strength** using **machine learning techniques**. The system analyzes environmental factors, frequency, wavelength, distance, and obstacles to provide accurate predictions of signal strength.

---

## ✨ Features

- 🤖 Signal strength prediction using machine learning models
- 🧹 Data preprocessing and feature engineering
- 📊 Visualization of signal strength patterns
- 📉 Model performance evaluation metrics
- ⚡ Real-time prediction capabilities

---

## ⚙️ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/jobet1130/wireless-signal-strength-prediction.git
   cd wireless-signal-strength-prediction
   ```

2. Create and activate Conda environment:
   ```bash
   conda env create -f environment.yml
   conda activate wireless-signal
   ```

3. Install additional dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:
   ```bash
   python app.py
   ```

---

## 🚀 Usage

1. Prepare your dataset and place it in the `data` directory.
2. Run preprocessing:
   ```bash
   jupyter notebook notebooks/data_preprocessing.ipynb
   ```
3. Train the model:
   ```bash
   jupyter notebook notebooks/model_training.ipynb
   ```
4. Evaluate model performance:
   ```bash
   jupyter notebook notebooks/model_evaluation.ipynb
   ```
5. Make predictions:
   ```bash
   jupyter notebook notebooks/model_prediction.ipynb
   ```
6. Visualize results:
   ```bash
   jupyter notebook notebooks/visualization.ipynb
   ```
7. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```
8. Access the web app at [http://localhost:8501](http://localhost:8501)

---

## 📊 Example Results

| Metric | Value |
|--------|-------|
| MAE    | 2.15 dB |
| RMSE   | 3.02 dB |
| R²     | 0.91 |

Sample visualizations include signal decay curves, heatmaps, and scatter plots of predicted vs actual signal strength.

---

## 🛠️ Technologies Used

- Python 3.10+
- Streamlit
- scikit-learn
- Pandas / NumPy
- Matplotlib / Seaborn
- Jupyter Notebook
- Conda

---

## 💡 Example Use Cases

- Predicting Wi-Fi signal strength in buildings
- Optimizing cellular network deployment
- Simulating wireless signal interference
- Monitoring real-time wireless signal quality

---

## 🤝 Contributing

Contributions are welcome! Fork the repository and submit a pull request.

---

## 📜 License

MIT License

---

## 👨‍💻 Author

**Jobet P. Casquejo**  
GitHub: [https://github.com/jobet1130](https://github.com/jobet1130)

