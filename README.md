# 🌱 BlueCarbon Ledger

A full-stack platform for **verifying, registering, and trading blue carbon credits** generated from mangrove plantations.

The system connects **farmers, panchayat officers, government authorities, and companies** through a transparent digital carbon registry powered by **AI and blockchain**.

---

# 🌍 Problem

Mangrove forests capture **up to 4× more carbon than terrestrial forests**, but most coastal farmers who plant them **receive no financial benefit**.

Meanwhile, companies worldwide are seeking **verified carbon credits** to offset emissions.

Traditional certification systems:

- Cost up to **$80,000 per project**
- Take **12–18 months**
- Are inaccessible to small communities.

BlueCarbon Ledger solves this by creating a **low-cost digital verification platform**.

---

# 🚀 Solution

BlueCarbon Ledger enables:

• Farmers to register mangrove plantations  
• Panchayat officers to verify projects in the field  
• Government authorities to approve and tokenize carbon credits  
• Companies to purchase verified credits

Each carbon credit is **AI-estimated, field-verified, and recorded on blockchain**.

---

# 🧠 Key Features

## Multilingual Voice-Guided Platform
Designed for rural accessibility with **English, Telugu, and Hindi support** and voice guidance.

## Farmer Project Registration
Farmers submit plantation details including:

- GPS location
- Plantation area
- Species type
- Geo-tagged images

## Panchayat Field Verification
Local authorities verify projects using:

- GPS validation
- Field photos
- On-ground inspection

## AI Carbon Estimation
Machine learning model predicts carbon sequestration using **environmental and plantation data**.

## Blockchain Carbon Credits
Smart contracts mint carbon credits and record transactions on blockchain.

## Carbon Marketplace
Companies can request or purchase carbon credits from verified projects.

## Government Dashboard
Officials manage approvals, analytics, and national carbon registry data.

---

# 🏗 System Architecture

```
Farmer
   ↓
Project Submission
   ↓
Panchayat Verification
   ↓
Government Approval
   ↓
AI Carbon Estimation
   ↓
Blockchain Credit Minting
   ↓
Carbon Marketplace
```

---

# 🛠 Tech Stack

### Backend
Python  
Django  

### Frontend
HTML  
TailwindCSS  
JavaScript  

### Machine Learning
XGBoost  
Scikit-learn  

### Blockchain
Solidity  
Web3.py  
Ganache  

### Maps
Leaflet.js  

### Database
SQLite (development)  
PostgreSQL (production ready)

---

# 📊 Impact

BlueCarbon Ledger enables:

- Farmers to **earn income from ecosystem restoration**
- Governments to build a **transparent carbon registry**
- Companies to **offset emissions responsibly**

India currently generates **<50,000 tonnes of blue carbon annually**, despite having the potential for **200 million tonnes**.

This platform bridges that gap.

---

# ⚙️ Installation Guide

### 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/bluecarbon-ledger.git
cd bluecarbon-ledger
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate:

Windows

```bash
venv\Scripts\activate
```

Mac/Linux

```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Run Database Migrations

```bash
python manage.py migrate
```

---

### 5️⃣ Start Server

```bash
python manage.py runserver
```

Open browser:

```
http://127.0.0.1:8000
```

---

# 🔗 Blockchain Setup

Run Ganache locally:

```
http://127.0.0.1:7545
```

Update the RPC URL in:

```
api/blockchain.py
```


# 📌 Future Improvements

- Satellite verification integration
- Mobile application for field officers
- Real-time carbon monitoring
- Government policy integration
- Large-scale carbon trading marketplace

---

# 👩‍💻 Author

Lasya Mandadapu  

Computer Science Student  

---

# ⭐ Support

If you found this project interesting, consider giving it a ⭐ on GitHub!
