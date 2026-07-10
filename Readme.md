# 🌾 OptiCrop – Smart Agricultural Optimization Engine

OptiCrop is a machine learning–powered crop recommendation system that helps farmers decide which crop to grow based on soil nutrients (N, P, K), pH, and local weather conditions (temperature, humidity, rainfall). This repository documents the full project lifecycle — from ideation to deployment — and contains the working application.

## 📁 Repository Structure

This repo is organized by SDLC phase:

| Folder | Contents |
|---|---|
| `1.Brainstorming & Ideation` | Problem statements, empathy map, idea prioritization |
| `2.Requirement Analysis` | Customer journey map, data flow diagram, solution requirements, tech stack |
| `3.Project Design Phase` | Problem–solution fit, proposed solution, solution architecture |
| `4.Project Planning Phase` | Sprint/project planning documents |
| `5.Project Development Phase` | Code layout & reusability notes, coding & solution docs, feature list |
| `6. Project Testing` | Performance testing report |
|`7.Project_Documentation/crop` | ✅ **The actual application code** — notebooks, trained model, Flask app, and templates
| `8.Project Demonstration` | Demo planning, feature walkthrough, team involvement, scalability & future plans |


👉 To try the app itself, go to [`7.Project_Documentation/crop`](./7.Project_Documentation/crop).

## 🌟 Key Features
- **Data-driven recommendations** — predicts the best crop from soil and environmental parameters
- **High-accuracy ML model** — Logistic Regression trained on 2,200+ samples, ~96% test accuracy
- **Clean web UI** — glassmorphism-styled Flask front end
- **22 supported crops** — spanning cereals, pulses, and cash crops

## 🛠️ Technology Stack
- **Backend**: Python, Flask
- **Machine Learning**: scikit-learn (Logistic Regression, K-Means)
- **Data Processing**: Pandas, NumPy
- **Frontend**: HTML5, CSS3
- **Environment**: Jupyter Notebooks for EDA, preprocessing, and model building

## 🚀 Quick Start

```bash
git clone https://github.com/Bhavana-1006/Opti_crop.git
cd Opti_crop/Project_Documentation/crop/data_collection_analysis

pip install flask scikit-learn pandas numpy jupyter
python app.py
```

Then open `http://127.0.0.1:5000/` in your browser.

> If `model.pkl` / `scaler.pkl` are missing, run `model building.ipynb` (or `model building.py`) first to regenerate them.

## 📊 Dataset
- **Samples**: 2,200 agricultural records
- **Features**: Nitrogen (N), Phosphorus (P), Potassium (K), Temperature, Humidity, pH, Rainfall
- **Target**: Recommended crop (22 classes)

## 📈 Objective
To give farmers a simple, data-backed way to choose crops that maximize yield and use resources sustainably — reducing guesswork in crop selection.

## 📄 Documentation
Detailed phase-wise documentation (PDFs) for ideation, design, planning, development, testing, and demonstration is available in the numbered folders above.git 