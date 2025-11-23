
# AI-Powered Network Security Platform  
### ML-Based Network Threat Detection (Minor Project)

This project is an **AI-powered network traffic analysis system** that detects **malicious attacks** using supervised machine learning models.  
Our ML model is trained on 57 numerical features that represent network flow characteristics and is capable of classifying traffic as:

> ✅ Normal Traffic  
> 🚨 Attack Traffic

This version does **NOT** include the real-time Kafka + Spark pipeline.

---

## 📊 Features
- ML threat detection (57 features)
- Flask API (`/predict`)
- React + Vite frontend
- Probability bars & clean UI
- Ready for deployment

---

## 🧠 Model Information
- Datasets: CTU‑13, CIC‑IDS2017, UNSW‑NB15
- Algorithms: Random Forest / XGBoost
- Output: Prediction + confidence score

---

## 🚀 How to Use
1. Copy 57 values from sample CSV  
2. Paste into web UI  
3. Click Predict  
4. View result + probabilities

---

## 🛠 Tech Stack
**ML:** Python, scikit‑learn, NumPy  
**Backend:** Flask, joblib  
**Frontend:** React, Vite, TailwindCSS, DaisyUI  ```

---

## 📌 Current Limitations
- No real-time streaming yet  
- Cannot inspect encrypted payloads  
- Depends on metadata only  

---

## 🔮 Future Enhancements
- Add Kafka + Spark real-time pipeline  
- Automated responses  
- Cloud-native version  
- Encrypted traffic analysis  
- Continuous learning  

---

