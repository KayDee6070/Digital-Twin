# DisTwi Digital Twin Web

This repo has a React **client** (Create React App + IFC.js/thatOpen) and a Python **server** (FastAPI + PostgreSQL + MQTT). Below are the **minimal steps** to get it running locally.

---

1) Prerequisites
- **Node.js** 18+ and **npm**
- **Python** 3.10+ and **pip**
- **PostgreSQL** (running locally or remote)

---

2) Install dependencies
```bash/poweshell
# from repo root
1.Backend-

cd server
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -U pip
pip install -r requirements.txt


2. Frontend

cd client
npm install
```

---
3) Configure the backend (.env)
Create `server/.env` with your settings:
```
This file can be found in email attachment because of security reasons

```

4) Run the backend (API + MQTT consumer)
```bash
cd server
uvicorn main:app --reload --host 0.0.0.0 --port 8000

```
- API base URL: `http://localhost:8000`
INFO:     Application startup complete.
INFO:root:Starting MQTT network loop (blocking)
INFO:root:Connected to MQTT broker successfully (rc=0)
INFO:root:Subscribed to topic: BauhausEnergyHub/BauhausEnergyHub/# (mid=1)
INFO:root:Subscription acknowledged: mid=1, granted_qos=(0,)
---

5) Run the frontend
```bash
cd client
npm start
```
- Open **http://localhost:3000**
- The IFC viewer loads `/assets/my-model.ifc`