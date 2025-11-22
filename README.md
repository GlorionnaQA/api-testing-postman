# 🌐 API Testing – Postman & Newman

This repo contains **API test collections** for a sample REST service.

## 🧰 Tools

- Postman  
- Newman (CLI)  
- GitHub Actions / Jenkins  

## 📦 Contents

- `/collections` – Postman collection JSON  
- `/environments` – environment files (dev, staging)  
- `/scripts` – sample Newman CLI scripts  

## ✅ Coverage

- Auth endpoints (login, refresh token)  
- CRUD operations for a sample resource (e.g., `/users`, `/orders`)  
- Validation for:
  - Status codes  
  - JSON schema and required fields  
  - Response time thresholds  
  - Error handling for invalid inputs  

## ▶️ Run with Newman

```bash
newman run collections/sample-api.postman_collection.json \
  -e environments/dev.postman_environment.json \
  --reporters cli,html \
  --reporter-html-export reports/api-test-report.html
