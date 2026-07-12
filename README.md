# 🛣️ RoadGuard AI Co-Pilot
### Smart City Road Damage Detection & Repair Management System

RoadGuard AI Co-Pilot is a multi-modal AI system built for the **AI Innovation Hackathon — "Build an AI Co-Pilot for Industry"**. It detects road damage from images, predicts repair priority from road-condition data, forecasts maintenance backlog, and keeps human experts in control through a full Human-in-the-Loop workflow.

---

## 🚩 Problem

Municipalities rely on manual, reactive road inspections — leading to delayed repairs, higher accident risk, and costly emergency maintenance.

## 💡 Solution

RoadGuard AI Co-Pilot processes **four data modalities** to deliver end-to-end intelligent road management:

| Modality | Model Used | Purpose |
|---|---|---|
| 🖼️ Images | CNN (Convolutional Neural Network) | Detects & classifies road damage (crack, pothole, alligator crack) |
| 📊 Tabular Data | Random Forest | Predicts repair priority (Low/Medium/High) |
| 📈 Time-Series | LSTM | Forecasts 14-day repair backlog |
| 📝 Text | Keyword/NLP analysis | Reads inspector notes for urgency signals |

An LLM is used **only** for generating human-readable recommendations and report narratives — never as the primary predictive engine.

## ✅ Human-in-the-Loop Workflow

Every AI detection goes through:
**AI Prediction → Inspector Review → Supervisor Approval**

Humans can **Approve, Reject, or Modify** any AI recommendation before action is taken.

## 🧠 Explainable AI

- **Grad-CAM** — visualizes which parts of an image influenced the CNN's decision
- **SHAP** — explains which features drove the priority-scoring model
- **Confidence scores** — shown on every prediction

## 🗺️ Other Features

- Interactive live map of detected damage points
- Analytics dashboard with KPIs and charts
- Auto-generated downloadable PDF report
- Business model & commercialization strategy page

## 🛠️ Tech Stack

`Streamlit` `TensorFlow/Keras` `scikit-learn` `SHAP` `Plotly` `Folium` `FPDF` `Python`

## ▶️ How to Run

1. Open `final_hackathon.ipynb` in Google Colab
2. Run all cells in order (top to bottom)
3. Install dependencies (Cell 1)
4. Train models (Cell 2)
5. Launch app with a public ngrok URL (Cell 5) — you'll need a free token from [ngrok.com](https://dashboard.ngrok.com/get-started/your-authtoken)
6. Open the generated link to use the live app

> Note: Google Colab's free tier may disconnect after inactivity — if this happens, simply re-run all cells from the top.

## 💼 Business Model

RoadGuard AI Co-Pilot is offered as a **B2G/B2B SaaS platform** to municipalities and road authorities on a per-lane-km/month subscription, with tiered pricing (Starter, City, Enterprise). Additional revenue via API licensing to insurance/logistics firms and predictive-maintenance analytics add-ons.

## 👤 Author

Built by **Bilal** for the AI Innovation Hackathon.
