# Stage 1 – FastAPI Deployment (HNGI14 DevOps Track)

## Project Overview

This project is a simple FastAPI application deployed on a cloud server using:

* **FastAPI** (Backend API)
* **Uvicorn** (ASGI server)
* **Nginx** (Reverse Proxy)
* **Systemd** (Service management)
* **Ubuntu Server** (AWS)

The API is publicly accessible via the server's public IP address.

---

## Live Deployment URL

```
http://51.21.135.174/
```

---

## How to Run Locally

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/travispocr/hngdevops.git

```

---

### 2️⃣ Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Run the Application

```bash
uvicorn main:app --reload
```

The API will be available at:

```
http://127.0.0.1:8000
```

---

# API Endpoints

---

## 1️⃣ Root Endpoint

### GET `/`

### Response:

```json
{
  "message": "API is running"
}
```

---

## 2️⃣ Health Check Endpoint

### GET `/health`

### Response:

```json
{
  "message": "healthy"
}
```

---

## 3️⃣ User Information Endpoint

### GET `/me`

### Response:

```json
{
  "name": "Phillips Samuel",
  "email": "spocrq@gmail.com",
  "github": "https://github.com/travispocr"
}
```

---

# Deployment Architecture

```
Internet
   ↓
Nginx (Port 80)
   ↓
Uvicorn (127.0.0.1:8000)
   ↓
FastAPI Application
```

* Nginx handles incoming HTTP requests.
* Requests are proxied to Uvicorn.
* Systemd manages the FastAPI service to ensure automatic restart.

---

# Testing the Live API

You can test using:

```bash
curl http://51.21.135.174/
curl http://51.21.135.174/health
curl http://51.21.135.174/me
```

---

# Requirements

* Python 3.10+
* FastAPI
* Uvicorn

---

# 👩‍💻 Author

**Phillips Samuel**
GitHub: [https://github.com/travispocr](https://github.com/travispocr)