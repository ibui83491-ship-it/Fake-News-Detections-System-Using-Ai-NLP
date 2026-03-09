# Fake News Detector (Production-Style Flask + ML)

End-to-end fake news detection web app using:
- Python + Flask (backend)
- HTML/CSS/JavaScript (frontend)
- Scikit-learn + TF-IDF + Logistic Regression (ML)

## Project Structure

```text
fake-news-detector/
|
|-- dataset/
|   |-- Fake.csv
|   `-- True.csv
|
|-- model/
|   |-- train_model.py
|   |-- model.pkl                (generated after training)
|   `-- model_metrics.json       (generated after training)
|
|-- app.py
|-- wsgi.py
|-- templates/
|   `-- index.html
|-- static/
|   `-- style.css
`-- requirements.txt
```

## 1) Dataset Download Instructions

Dataset source:
`https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset`

Steps:
1. Open the dataset URL.
2. Download and extract.
3. Copy the files into:
   - `dataset/Fake.csv`
   - `dataset/True.csv`

## 2) Setup in VS Code

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 3) Train the Model

```powershell
python model/train_model.py
```

Training output:
- `model/model.pkl` (model + vectorizer + metadata)
- `model/model_metrics.json` (accuracy + classification report)

## 4) Run the Web App

Development:
```powershell
python app.py
```

Production-style (Waitress):
```powershell
python wsgi.py
```

App URL:
`http://127.0.0.1:5000`

## 5) API Endpoints

- `GET /healthz` -> liveness probe
- `GET /readyz` -> readiness probe (model loaded)
- `POST /api/predict` -> prediction endpoint
- `POST /reload-model` -> reload model without restart

Example request:
```json
{
  "news_text": "Your news content here..."
}
```

Example response:
```json
{
  "result": "REAL",
  "confidence": 93.42,
  "class_probabilities": {
    "FAKE": 6.58,
    "REAL": 93.42
  },
  "model": {
    "version": "1.0.0",
    "metadata": {
      "algorithm": "LogisticRegression"
    }
  },
  "request_id": "..."
}
```

## 6) Expected Output Screenshots (Reference)

Home page:
- Title: `Fake News Detection`
- Text area + `Check News` button

Prediction view:
- `Result: REAL` or `Result: FAKE`
- `Confidence: XX.XX%`
- FAKE/REAL probability rows

Error examples:
- Input too short -> validation error
- Missing model -> instruction to run training script
- `/readyz` returns not ready until model exists

