# CKD CDSS Project

**A Clinical Decision Support System for Early-Stage Chronic Kidney Disease (CKD) Identification using Vital Parameters**

## Project Overview

This project implements an intelligent Clinical Decision Support System (CDSS) for early-stage CKD identification using routine vital parameters and clinical biomarkers. The system features a machine learning pipeline with explainable AI, delivered through a cross-platform mobile application for point-of-care risk assessment.

### Key Features

- **Machine Learning Pipeline**: Ensemble of XGBoost, Random Forest, and Deep Neural Network models
- **Data Handling**: Mean imputation for missing values, Random Oversampling (ROS) for class balancing
- **Feature Selection**: Lasso (L1 regularization) + Recursive Feature Elimination (RFE)
- **Explainable AI**: SHAP and LIME explanations for every prediction
- **Threshold Tuning**: Optimized under explicit false-positive constraints (max 15% FPR)
- **Mobile Application**: React Native (Expo) cross-platform app for Android/iOS
- **Backend API**: FastAPI REST endpoints with audit logging
- **Clinical Workflow**: Designed for primary care use during patient rounds

## Architecture

```
CKD_CDSS_Project/
├── backend/                 # Python/FastAPI Backend
│   ├── api/                # REST API endpoints
│   ├── ml/                 # ML pipeline (preprocessing, models, XAI)
│   ├── config.yaml         # Configuration
│   ├── train_pipeline.py   # Training script
│   └── Dockerfile          # Container configuration
├── mobile_app/             # React Native Mobile App (Expo)
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── screens/        # App screens
│   │   ├── services/       # API & storage services
│   │   ├── store/          # Redux state management
│   │   ├── hooks/          # Custom React hooks
│   │   ├── utils/          # Utility functions
│   │   ├── types/          # TypeScript definitions
│   │   └── constants/      # App constants
│   ├── app.json            # Expo configuration
│   └── package.json        # Dependencies
├── docker-compose.yml      # Multi-container deployment
├── docker-compose.override.yml  # Development overrides
└── README.md               # This file
```

## Technology Stack

### Backend
- **Python 3.11+**
- **FastAPI** - Modern, fast web framework
- **scikit-learn** - Classical ML algorithms
- **XGBoost** - Gradient boosting
- **PyTorch** - Deep neural networks
- **SHAP/LIME** - Explainable AI
- **imbalanced-learn** - Class balancing (ROS, SMOTE)
- **Pydantic** - Data validation
- **Uvicorn** - ASGI server

### Mobile App
- **React Native** (via Expo SDK 50)
- **TypeScript** - Type safety
- **Redux Toolkit** - State management
- **React Navigation** - Navigation
- **React Hook Form + Zod** - Form handling
- **react-native-chart-kit** - Visualizations
- **AsyncStorage/SecureStore** - Local persistence
- **Axios** - HTTP client

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+ (for mobile app)
- Docker & Docker Compose (optional)

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Train models (generates synthetic data if no real data available)
python train_pipeline.py

# Start API server
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

API will be available at:
- **API**: http://localhost:8000
- **Docs**: http://localhost:8000/docs
- **Health**: http://localhost:8000/api/v1/health

### Mobile App Setup

```bash
cd mobile_app

# Install dependencies
npm install

# Start development server
npm start
```

Then:
- Press `a` for Android emulator
- Press `i` for iOS simulator
- Scan QR code with Expo Go app on physical device

### Docker Deployment (Recommended)

```bash
# Build and start all services
docker-compose up -d

# Train models (one-time)
docker-compose --profile training run trainer

# View logs
docker-compose logs -f backend
```

## API Endpoints

### Health & Info
```
GET  /api/v1/health          # Service health check
GET  /api/v1/model/info      # Model metadata & performance
GET  /api/v1/features        # Feature info for UI forms
```

### Prediction
```
POST /api/v1/predict         # Single CKD risk prediction
POST /api/v1/predict/batch   # Batch predictions
POST /api/v1/explain         # SHAP/LIME explanations
```

### Audit & Logs
```
GET  /api/v1/audit           # Paginated audit logs
```

### Example Prediction Request

```bash
curl -X POST http://localhost:8000/api/v1/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 65,
    "systolic_bp": 145,
    "diastolic_bp": 90,
    "serum_creatinine": 1.8,
    "hba1c": 7.2,
    "gfr": 42.5,
    "hemoglobin": 11.2,
    "albumin": 3.8,
    "bun": 28.0,
    "phosphorus": 4.2,
    "calcium": 9.1,
    "potassium": 4.8,
    "sodium": 138,
    "bmi": 28.5,
    "diabetes": true,
    "hypertension": true,
    "cardiovascular_disease": false
  }'
```

### Example Response

```json
{
  "risk_score": 0.73,
  "risk_category": "High Risk",
  "confidence": 0.89,
  "recommendation": "Nephrology referral recommended within 4 weeks...",
  "explanation": {
    "shap": { ... },
    "lime": { ... },
    "clinical_summary": {
      "key_risk_factors": [
        {"factor": "Serum Creatinine", "impact": "high", "evidence": "SHAP"},
        {"factor": "GFR", "impact": "high", "evidence": "SHAP"},
        {"factor": "HbA1c", "impact": "moderate", "evidence": "LIME"}
      ],
      "protective_factors": [],
      "recommendation": "Nephrology referral recommended within 4 weeks...",
      "confidence": "high"
    }
  },
  "audit_id": "audit_20240115_143022_abc123",
  "model_version": "1.0.0",
  "timestamp": "2024-01-15T14:30:22.123Z"
}
```

## Input Parameters

| Parameter | Type | Range | Unit | Description |
|-----------|------|-------|------|-------------|
| age | int | 18-100 | years | Patient age |
| systolic_bp | int | 80-200 | mmHg | Systolic blood pressure |
| diastolic_bp | int | 50-130 | mmHg | Diastolic blood pressure |
| serum_creatinine | float | 0.5-15.0 | mg/dL | Serum creatinine |
| hba1c | float | 3.0-15.0 | % | HbA1c |
| gfr | float | 5.0-120.0 | mL/min/1.73m² | Glomerular filtration rate |
| hemoglobin | float | 6.0-20.0 | g/dL | Hemoglobin |
| albumin | float | 1.0-5.5 | g/dL | Serum albumin |
| bun | float | 5.0-100.0 | mg/dL | Blood urea nitrogen |
| phosphorus | float | 1.0-10.0 | mg/dL | Serum phosphorus |
| calcium | float | 7.0-12.0 | mg/dL | Serum calcium |
| potassium | float | 2.5-7.0 | mmol/L | Serum potassium |
| sodium | float | 120-160 | mmol/L | Serum sodium |
| bmi | float | 15.0-50.0 | kg/m² | Body mass index |
| diabetes | bool | - | - | Diabetes mellitus |
| hypertension | bool | - | - | Hypertension |
| cardiovascular_disease | bool | - | - | Cardiovascular disease |

## Risk Categories

| Category | Score Range | Color | Recommendation |
|----------|-------------|-------|----------------|
| Low Risk | 0.00 - 0.25 | 🟢 Green | Routine monitoring, repeat in 12 months |
| Moderate Risk | 0.25 - 0.50 | 🟠 Orange | Nephrology consult, repeat in 6 months |
| High Risk | 0.50 - 0.75 | 🔴 Red | Nephrology referral within 4 weeks |
| Very High Risk | 0.75 - 1.00 | 🟤 Dark Red | Urgent referral within 2 weeks |

## Development

### Backend Development

```bash
# Install dev dependencies
pip install -r requirements-dev.txt

# Run tests
pytest

# Lint code
black .
isort .
flake8 .

# Type check
mypy .
```

### Mobile App Development

```bash
cd mobile_app

# Type check
npm run type-check

# Lint
npm run lint

# Run tests
npm test

# Build for production
npm run build:android
npm run build:ios
```

## Project Configuration

### Backend (`backend/config.yaml`)

Key configuration sections:
- `data` - Data paths, test split, target column
- `preprocessing` - Imputation, scaling, class balancing
- `feature_selection` - Lasso alpha, RFE parameters
- `models` - XGBoost, RF, DNN hyperparameters
- `ensemble` - Voting method, weights
- `threshold_tuning` - FPR constraint, CV folds
- `explainability` - SHAP/LIME settings
- `api` - Host, port, CORS, rate limiting

### Mobile App (`mobile_app/app.json`)

- App name, version, bundle identifier
- Icons, splash screen
- Platform-specific settings (iOS/Android)
- Expo plugins

## Research Background

Based on peer-reviewed literature:

1. **Ashafuddula et al. (2023)**: Random Oversampling + Lasso feature selection improves early CKD classification
2. **Zheng et al. (2026)**: EHR-based CDSS cluster RCT in primary care (JAMA Network Open)
3. **Al-Antari et al. (2024)**: SHAP/LIME for transparent medical prediction
4. **Diagnostics (2022)**: XGBoost/DNN with SHAP/LIME/RFE for CKD biomarker evaluation

## Academic Information

- **Student**: Shreyas D S
- **USN**: 4VV25MC084
- **Course**: Master of Computer Applications (MCA), Semester 3
- **College**: Vidyavardhaka College of Engineering, Mysuru
- **Guide**: Prof. Karthik Bhardwaj

## License

This is an academic project for educational purposes only. Not intended for clinical use without proper validation and regulatory approval.

## Disclaimer

⚠️ **This system is for clinical decision support only and should not replace professional medical judgment. All predictions must be validated by qualified healthcare professionals.**

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## Support

For questions or issues, please refer to the project documentation or contact the development team.