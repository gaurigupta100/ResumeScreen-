# ResumeScreen AI

An intelligent, full-stack **Resume Screening System** built with Flask and Machine Learning. Upload a resume (PDF/DOCX), and the system instantly classifies it into one of 25 job categories, extracts technical skills, calculates an ATS compatibility score, and provides actionable career insights.

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.6-orange.svg)
![License](https://img.shields.io/badge/License-MIT-purple.svg)

---

## Screenshots

| Homepage | Upload Page |
|:--------:|:-----------:|
| ![Homepage](static/images/screenshot-home.png) | ![Upload](static/images/screenshot-upload.png) |

| Result Page | Dashboard |
|:-----------:|:---------:|
| ![Result](static/images/screenshot-result.png) | ![Dashboard](static/images/screenshot-dashboard.png) |

> **Note:** Add your own screenshots to `static/images/` after running the application.

---

## Features

- **ML-Powered Classification** — Predicts resume category using a pre-trained Linear SVM model with TF-IDF vectorization across 25 job categories
- **Confidence Scoring** — Computes prediction confidence via `decision_function()` with softmax normalization
- **Skills Extraction** — Detects 200+ technical skills and displays them as colorful badges
- **ATS Score** — Generates an ATS compatibility score (0–100) with ratings and improvement tips
- **Job Recommendations** — Suggests 5 tailored job roles based on the predicted category
- **Missing Skills Analysis** — Identifies skill gaps for the predicted career path
- **PDF Report Download** — Export a comprehensive screening report as PDF
- **Analytics Dashboard** — Interactive charts (Chart.js) for category distribution and upload trends
- **Screening History** — SQLite-backed history with view, download, and delete functionality
- **Drag & Drop Upload** — Modern file upload with PDF/DOCX validation (max 5 MB)
- **Premium SaaS UI** — Bootstrap 5, Poppins font, glassmorphism, gradients, and smooth animations

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask |
| Machine Learning | Scikit-learn, TF-IDF, Linear SVM, Joblib |
| Database | SQLite |
| Frontend | HTML5, CSS3, JavaScript, Bootstrap 5 |
| Charts | Chart.js |
| PDF Parsing | PyMuPDF |
| DOCX Parsing | python-docx |
| PDF Reports | ReportLab |

---

## Installation

### Prerequisites

- Python 3.9 or higher
- pip (Python package manager)

### Steps

1. **Clone or download the project**

```bash
cd ResumeScreeningSystem
```

2. **Create a virtual environment (recommended)**

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Verify model files exist**

Ensure the following files are present in the `models/` folder:

```
models/
├── resume_classifier.pkl
├── tfidf_vectorizer.pkl
└── label_encoder.pkl
```

---

## How to Run

```bash
python app.py
```

Open your browser and navigate to:

```
http://127.0.0.1:5000
```

---

## Usage

1. Navigate to the **Upload** page
2. Drag & drop or browse for a PDF/DOCX resume (max 5 MB)
3. Click **Analyze Resume**
4. View the screening result with prediction, confidence, skills, ATS score, and recommendations
5. Download a **PDF Report** or check the **Dashboard** for analytics
6. Browse **History** to review past screenings

---

## Folder Structure

```
ResumeScreeningSystem/
│
├── app.py                      # Flask application entry point
├── config.py                   # Application configuration
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
│
├── models/                     # Pre-trained ML models
│   ├── resume_classifier.pkl   # Linear SVM classifier
│   ├── tfidf_vectorizer.pkl    # TF-IDF vectorizer
│   └── label_encoder.pkl       # Label encoder (25 categories)
│
├── database/
│   └── database.db             # SQLite database (auto-created)
│
├── uploads/                    # Uploaded resume files
│
├── utils/
│   ├── resume_parser.py        # PDF & DOCX text extraction
│   ├── text_cleaner.py         # Text preprocessing pipeline
│   ├── skills.py               # Skills detection & recommendations
│   ├── ml_predictor.py         # ML model loading & prediction
│   ├── ats_scorer.py           # ATS score calculation
│   ├── pdf_report.py           # PDF report generation
│   └── database.py             # SQLite database operations
│
├── templates/
│   ├── base.html               # Base layout template
│   ├── index.html              # Homepage
│   ├── upload.html             # Upload page
│   ├── result.html             # Screening result page
│   ├── dashboard.html          # Analytics dashboard
│   ├── history.html            # Screening history
│   ├── about.html              # About page
│   ├── contact.html            # Contact page
│   ├── 404.html                # Not found page
│   └── 500.html                # Server error page
│
└── static/
    ├── css/
    │   └── style.css           # Custom styles
    ├── js/
    │   └── script.js           # Client-side JavaScript
    └── images/                 # Image assets
```

---

## Job Categories (25)

| Category | Category | Category |
|----------|----------|----------|
| Advocate | Arts | Automation Testing |
| Blockchain | Business Analyst | Civil Engineer |
| Data Science | Database | DevOps Engineer |
| DotNet Developer | ETL Developer | Electrical Engineering |
| HR | Hadoop | Health and fitness |
| Java Developer | Mechanical Engineer | Network Security Engineer |
| Operations Manager | PMO | Python Developer |
| SAP Developer | Sales | Testing |
| Web Designing | | |

---

## Machine Learning Pipeline

```
Resume File (PDF/DOCX)
        │
        ▼
  Text Extraction (PyMuPDF / python-docx)
        │
        ▼
  Text Preprocessing (lowercase, remove URLs, punctuation,
                      numbers, stopwords, extra spaces)
        │
        ▼
  TF-IDF Vectorization
        │
        ▼
  Linear SVM Classification
        │
        ▼
  Label Decoding + Confidence Scoring (decision_function)
        │
        ▼
  Skills Extraction + ATS Scoring + Job Recommendations
```

---

## Future Scope

- User authentication and role-based access (recruiter vs. candidate)
- Batch resume upload and bulk screening
- REST API endpoints for third-party integrations
- Resume-vs-Job-Description matching score
- Integration with LinkedIn and job portals
- Multi-language resume support
- Model retraining pipeline with admin dashboard
- Email notifications for screening results
- Docker containerization and cloud deployment (AWS/GCP/Azure)
- Real-time screening with WebSocket updates

---

## License

This project is open source and available for educational and portfolio purposes.

---

## Author

Built as a portfolio-grade full-stack ML application demonstrating clean architecture, modular coding, and production-ready web development practices.
