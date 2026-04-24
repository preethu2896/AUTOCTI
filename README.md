# 🛡️ AutoCTI – Automated Cyber Threat Detection using AutoML

> A real-time cybersecurity system that detects and blocks threats from platforms like WhatsApp, Gmail, and browsers using AutoML and a Chrome Extension.

---

## ⚡ Overview

AutoCTI is a cyber threat detection system designed to identify malicious activities such as phishing links, suspicious URLs, and brute-force attacks in real time.

Attackers often send malicious links through platforms like WhatsApp, Gmail, and other applications. AutoCTI monitors such activities and detects threats instantly.

Unlike traditional antivirus systems that rely on static signatures, AutoCTI uses machine learning (AutoML) to detect both known and unknown threats.

---

## 🔥 Key Highlights

- Real-time threat detection  
- AutoML-based model selection  
- Chrome Extension for URL monitoring  
- React Dashboard for visualization  
- Automated threat blocking  
- Modular system (add new threat models easily)  
- Reduced false positives  

---

## 📸 Screenshots

### 🔐 Login Page
![Login Page](assets/images/login.jpg)

### 📊 Dashboard
![Dashboard](assets/images/homepage.jpg)

---

## 🧠 System Workflow

User clicks link (WhatsApp / Gmail / Web)  
↓  
Opens in Chrome  
↓  
Chrome Extension captures URL  
↓  
Sends to FastAPI backend  
↓  
AutoML model analyzes  
↓  
Classifies as Safe / Suspicious / Phishing  
↓  
If threat → Block + Update dashboard  

---

## 🏗️ Tech Stack

- Backend: FastAPI (Python)  
- Frontend: React.js  
- ML: AutoML (H2O / Auto-sklearn)  
- Extension: Chrome Extension (JavaScript)  
- Communication: REST APIs / WebSockets  

---

## ⚠️ Threat Types Detected

- Phishing URLs  
- Suspicious / shortened links  
- Brute-force attempts  
- Malware (Partially Implemented)  

---

## 📊 Severity Levels

- Low – Slightly suspicious  
- Medium – Potential threat  
- High – Confirmed malicious  

---

## ⚙️ Setup Guide

### Backend
