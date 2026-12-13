# AI-Powered Smart Traffic System

A computer-vision web application that detects vehicles and road damage from images, estimates traffic levels, plans routes, and ranks locations for road authorities. Developed as an academic Final Year Project.

> **Status:** Working prototype. Checkpoint data on the dashboard comes from sample images, not live cameras.

## Features
- **Vehicle detection** using YOLOv8 (car, motorcycle, bus, truck)
- **Traffic level estimation** (Low / Medium / High) based on vehicle count
- **Road damage detection** using a custom YOLOv8 model, with severity rating
- **Route planner** with alternative routes (OpenStreetMap, OSRM, Nominatim)
- **Authority dashboard** that ranks five Bahawalpur checkpoints by priority score
- **Signup and login** for authority users

## Tech Stack
| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| AI / Vision | Ultralytics YOLOv8, OpenCV, NumPy |
| Frontend | HTML, CSS, JavaScript |
| Maps | OpenStreetMap, OSRM, Nominatim |
| Additional UI | Streamlit |

## How It Works
1. The user uploads an image or selects a sample in the web frontend.
2. The FastAPI backend runs the YOLOv8 model on it.
3. Rule-based logic converts detection counts into traffic and damage levels.
4. The dashboard combines both levels into a 0–100 priority score.

## Project Structure
```
AI-Traffic-System/
├── backend/          FastAPI app, models, utilities, sample images
├── frontend/         Web pages, CSS, JavaScript
├── streamlit_app/    Streamlit interface
├── models/           Trained model files
├── data/             Dataset folders (datasets not included)
├── notebooks/        Training notebooks folder
└── requirements.txt
```

## Getting Started (Windows)
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Start the backend:
```bash
cd backend
uvicorn main:app --reload
```

In a second terminal, start the frontend:
```bash
cd frontend
python -m http.server 5500
```
Open http://localhost:5500/login.html


## Screenshots
![Traffic Prediction](screenshots/Traffic-prediction-page.png)
![Road Damage Detection](screenshots/Road-damage-page.png)
![Authority Dashboard](screenshots/Authority-dashboard.png)
![Route Planner](screenshots/route-planner-page.png)
![Route planner results](screenshots/Route-planner-2.png)
![Main front page](screenshots/main-index-page.png)
![Backend page](screenshots/backend-running.png)
![Login Page](screenshots/login-page.png)
![Register Page](screenshots/registeration-page.png)


## Demo Video
[Watch the demo](https://drive.google.com/file/d/18L7ECIKTrQLqHL0IjYPoqMrDYd5-gKii/view?usp=sharing)

## Limitations and Future Work
- Emergency vehicle priority (planned; no trained model yet)
- Live camera feeds in place of sample images
- Database storage and stronger authentication
- Cloud deployment

## Author
Developed by **Khansa WALI**, The Islamia University of Bahawalpur / Department of Computer Science, 2021-2025.
