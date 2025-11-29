# 😄 Smile Stalker - Image Smile Detection App

**Smile Stalker** is a Streamlit-based web application that detects smiles in uploaded images using a **pre-trained Logistic Regression model**. The app processes the image, predicts smile probability, and displays results with a confidence score.

---

## ✨ Features
- 📤 Image upload support (JPG, PNG, JPEG)
- ⚡ Real-time smile detection
- 📊 Confidence scoring slider
- 🖥️ Simple and clean user interface
- 🤖 Uses a pre-trained Logistic Regression model

---

## 🛠 Installation

### 1️⃣ Clone the repository
```bash
git clone <repo-url>
cd smile-stalker
```

### 2️⃣ Install dependencies
```bash
pip install streamlit numpy scikit-learn joblib pillow
```
or
```bash
pip install -r requirements.txt
```

---

## 📦 Dependencies

- streamlit — Web app framework
- numpy — Numerical computation
- scikit-learn — Model utilities
- joblib — Model serialization
- pillow (PIL) — Image processing

---

## 🚀 Usage

### Run the app
```bash
streamlit run app.py
```

Open in browser:
```
http://localhost:8501
```

---

## 🖼 App Output Includes
- 🖼️ Uploaded image preview
- 🎚️ Smile probability score (0-100%)
- 😀 / 😐 Classification (Smiling / Not Smiling)
- 📊 Confidence slider visualization

---

## 🔧 How It Works

### 🖥 Image Preprocessing
- Converts to grayscale
- Resizes to 64×64 pixels
- Flattens to 4096 features
- StandardScaler normalization

### 🤖 Model Prediction
- Logistic Regression classifier
- Generates probability score
- Outputs final classification + confidence percentage

---

## 📁 Project Structure
```
smile-stalker/
├── app.py                # Main Streamlit app
├── smile_stalker.pkl     # Pre-trained model (not included)
├── scaler.pkl            # Standard scaler (not included)
├── requirements.txt      # Dependencies
└── README.md             # Documentation
```

---

## 🧠 Model Details
- Algorithm: Logistic Regression
- Input: 64×64 grayscale image
- Total Features: 4096
- Output: Binary classification (smile / no smile)
- Preprocessing: StandardScaler

---

## ⚠ Important Note
Model files are **not included**:
- `smile_stalker.pkl`
- `scaler.pkl`

To generate:
```python
joblib.dump(model, 'smile_stalker.pkl')
joblib.dump(scaler, 'scaler.pkl')
```

---

## 🔮 Future Enhancements
- 📸 Real-time webcam detection
- 📂 Batch image processing
- 📈 Performance metrics dashboard
- 🧠 CNN / Deep Learning architecture
- 📤 Export results (CSV / PDF)
- 🎨 UI theme customization

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

---

## 📄 License
Licensed under the **MIT License**.




