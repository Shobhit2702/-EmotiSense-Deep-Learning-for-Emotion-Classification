# EmotiSense — Deep Learning for Emotion Classification

EmotiSense is a modern web application and API that uses a Bidirectional Gated Recurrent Unit (BiGRU) deep learning model to analyze and classify the emotion behind natural language sentences.

The application comprises a high-performance **FastAPI** backend and an elegant, responsive web interface styled with custom CSS and dynamic visuals (including a responsive morphing orb).

---

## 🚀 Features

- **Deep Learning Classifier**: Leverages a BiGRU network trained to detect six primary emotions:
  - 😢 Sadness
  - 😄 Joy
  - ❤️ Love
  - 😠 Anger
  - 😨 Fear
  - 😲 Surprise
- **Clean Input Processing**: Standardizes inputs before classification (lowercasing, removing apostrophes/special characters, and eliminating extra whitespaces).
- **Responsive Dashboard**: Displays predicted emotions, prediction confidence, and a detailed visual breakdown of probabilities for all six emotions.
- **FastAPI Backend**:
  - Employs FastAPI lifespan management to load models into memory *once* at startup.
  - Exposes health checks (`/health`) and batch predictions (`/predict`).
  - Mounted static server for standard web delivery.
- **Keyboard Shortcuts**: Use `⌘ + Enter` or `Ctrl + Enter` to quickly submit text for analysis.

---

## 📁 Project Structure

```text
.
├── Artifacts/              # Saved model files
│   ├── BiGRU_Model.keras   # Trained BiGRU model file
│   └── tokenizer.pkl       # Serialized Tokenizer object
├── static/                 # Frontend assets
│   ├── index.html          # Web application structure
│   ├── style.css           # Styling (layouts, theme, orb animation)
│   └── script.js           # API integration, UI transitions, keyboard hooks
├── final_clean.ipynb       # Jupyter notebook for model cleaning & training
├── main.py                 # FastAPI application main server logic
├── requirements.txt        # Python package dependencies
└── runtime.txt             # Python runtime specification (3.11.9)
```

---

## 🛠️ Getting Started

### Prerequisites
Make sure you have Python 3.11.9 installed.

### Setup and Installation
1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Run the local server**:
   ```bash
   uvicorn main:app --reload
   ```

   The app will be running at `http://127.0.0.1:8000`. Open it in your browser to view the interactive console!

---

## 🔌 API Documentation

### 1. Web UI
- **Route**: `GET /`
- **Description**: Renders the frontend interface.

### 2. Health Check
- **Route**: `GET /health`
- **Response**:
  ```json
  {
    "status": "Server is running",
    "model_loaded": true
  }
  ```

### 3. Prediction Endpoint
- **Route**: `POST /predict`
- **Request Body**:
  ```json
  {
    "text": "I feel so happy and excited today!"
  }
  ```
- **Response**:
  ```json
  {
    "text": "I feel so happy and excited today!",
    "predicted_emotion": "joy",
    "confidence": 0.9845,
    "all_probabilites": {
      "sadness": 0.0012,
      "joy": 0.9845,
      "love": 0.0110,
      "anger": 0.0021,
      "fear": 0.0007,
      "surprise": 0.0005
    }
  }
  ```

---

## ☁️ Render Deployment Guide

To deploy this project on Render:

1. **Create a New Web Service** on Render and link your Git repository.
2. **Environment settings**:
   - **Runtime**: `Python 3` (Render will automatically detect `runtime.txt` and use Python `3.11.9`).
   - **Build Command**:
     ```bash
     pip install -r requirements.txt
     ```
   - **Start Command**:
     ```bash
     uvicorn main:app --host 0.0.0.0 --port $PORT
     ```
3. **Resource Limit Warning (TensorFlow RAM Usage)**:
   - This project uses `tensorflow-cpu`, which requires significant RAM to load.
   - On **Render's Free Tier** (512MB RAM limit), loading TensorFlow and the Keras model might occasionally exceed memory limits and cause the server to crash (out of memory error).
   - *Recommendation*: If you experience memory issues on the Free Tier, consider upgrading to Render's **Starter** instance (which offers 1GB or more RAM), or convert the model to **ONNX runtime** to significantly decrease memory footprint and start times.
