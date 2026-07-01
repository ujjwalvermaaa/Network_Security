# Network Security: Phishing Detection Pipeline

## Overview
- End-to-end ML system for phishing detection on tabular network/URL features.
- Provides:
  - Training pipeline triggered via an HTTP endpoint.
  - Batch prediction endpoint that accepts a CSV and returns predictions.
  - HTML preview of predicted results and a saved CSV output.

## Tech Stack
- FastAPI for the web API
- scikit-learn for modeling
- pandas, numpy for data processing
- MongoDB for data ingestion/storage (optional depending on your use)
- MLflow/Dagshub hooks available for experiment tracking

## Key Paths and Files
- app.py — FastAPI application with routes:
  - GET `/` → redirects to `/docs`
  - GET `/train` → runs TrainingPipeline
  - POST `/predict` → accepts CSV file and returns predicted table
- networksecurity/pipeline/training_pipeline.py — Orchestrates the training process.
- data_schema/schema.yaml — Expected data schema for ingestion/validation.
- prediction_output/output.csv — Batch prediction output file.
- templates/table.html — Renders the predictions table in the browser.
- final_model/ — Saved preprocessor and model used for inference.
- Network_Data/phisingData.csv — Example dataset.

## Environment Variables
- Set the MongoDB connection string so the app can access the database if needed:
  - MONGODB_URL_KEY

Example:
```bash
export MONGODB_URL_KEY="mongodb+srv://<user>:<pass>@<cluster>/<db>?retryWrites=true&w=majority"
```

## Installation
```bash
cd Network_Security
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Running the API
```bash
python app.py
```
- The server listens on 0.0.0.0:8000.
- Open http://localhost:8000/docs for the interactive Swagger UI.

### Endpoints
- GET `/train`:
  - Triggers the full training pipeline. Use when you have new data or want to refresh the model.
- POST `/predict`:
  - Body: form-data with a file field named "file" containing a CSV that matches the expected schema.
  - Output: HTML table rendered in the browser and a CSV saved to prediction_output/output.csv.

## Project Structure
- networksecurity/
  - components, utils, pipeline, cloud — modular training and utility code
- data_schema/
- final_model/
- templates/
- prediction_output/
- app.py, requirements.txt

## Notes
- Ensure your input CSV matches data_schema/schema.yaml to avoid validation issues.
- Update or retrain the model through `/train`; artifacts are saved under final_model/.
- For containerization or deployment to AWS/ECR, add Docker and CI setup as needed. EC2 Docker setup commands are standard and can be added to your infra scripts.
