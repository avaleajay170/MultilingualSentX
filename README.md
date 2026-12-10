# 🌐 MultilingualSentX
### Explainable Sentiment & Aspect Analysis of Indian Multilingual Code-Mixed Text

<p align="center">
  <strong>Understanding Hindi • Marathi • English • One Review at a Time</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Flask-3.1-black?logo=flask" />
  <img src="https://img.shields.io/badge/PyTorch-2-orange?logo=pytorch" />
  <img src="https://img.shields.io/badge/Transformers-MuRIL-yellow" />
  <img src="https://img.shields.io/badge/Database-MongoDB-green?logo=mongodb" />
  <img src="https://img.shields.io/badge/Explainable%20AI-SHAP%20%7C%20LIME-purple" />
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-machine-learning">Machine Learning</a> •
  <a href="#-installation-and-setup">Installation</a> •
  <a href="#-api-documentation">API</a>
</p>

---

## 📌 Overview

**MultilingualSentX** is an Explainable Artificial Intelligence (XAI) based sentiment and aspect analysis system designed to understand customer feedback written in Hindi, Marathi, English and code-mixed combinations of these languages.

In Indian digital commerce, customers frequently combine multiple languages within a single sentence, use Romanized regional-language words, and express opinions through emojis.

For example:

> "Product khup mast aahe but delivery late zali 😕"

Traditional sentiment analysis systems may struggle to understand such linguistic combinations.

MultilingualSentX addresses this challenge using two independently fine-tuned **MuRIL Transformer models**, supported by SHAP and LIME explainability techniques.

The application provides a complete workflow for analysing individual comments, processing large CSV files, viewing analytics and generating downloadable PDF reports.

### 🎯 Project Highlights

| Capability | Description |
|---|---|
| Multilingual NLP | Hindi, Marathi, English and code-mixed text |
| Sentiment Analysis | Positive, Negative and Neutral classification |
| Aspect Classification | Six product-related aspect categories |
| Explainable AI | SHAP and LIME word-level explanations |
| Single Analysis | Real-time individual comment analysis |
| Bulk Analysis | CSV-based batch processing |
| Analytics Dashboard | Sentiment and aspect-wise visualisation |
| PDF Reporting | Downloadable batch analysis reports |

---

## 🖥️ System Preview

> Add actual application screenshots to the repository under `docs/screenshots/` and replace these placeholders with their corresponding image paths.

| Module | Screenshot |
|---|---|
| Home Page | `docs/screenshots/home.png` |
| Single Comment Analysis | `docs/screenshots/analysis.png` |
| Explainability Results | `docs/screenshots/results.png` |
| Bulk CSV Analysis | `docs/screenshots/bulk.png` |
| Analytics Dashboard | `docs/screenshots/dashboard.png` |

---

## 🚀 Features

### 1. Multilingual Sentiment Analysis

The sentiment classifier predicts the overall emotional polarity of a customer review.

**Three sentiment categories:**

- 🟢 Positive
- 🔴 Negative
- 🟡 Neutral

Example:

| Input | Predicted sentiment |
|---|---|
| Product khup mast aahe! | Positive |
| Product bahut kharab hai | Negative |
| Product is okay, nothing special | Neutral |

Each prediction includes a confidence score obtained from the model's softmax probabilities.

### 2. Aspect Classification

The second independently fine-tuned MuRIL model identifies the product aspect discussed in the review.

**Six supported aspect categories:**

| Aspect | Meaning |
|---|---|
| Quality | Overall product quality |
| Sound | Audio and sound performance |
| Performance | Product functionality and speed |
| Comfort | Ease of use and comfort |
| Battery | Battery life and charging |
| Camera | Camera quality and performance |

The current implementation assigns one aspect and one overall sentiment to each review.

### 3. Explainable AI (XAI)

MultilingualSentX integrates two explainability techniques to identify words influencing sentiment predictions.

**SHAP – SHapley Additive exPlanations**

- Uses Shapley-value-based feature attribution.
- Identifies words contributing to the predicted sentiment.
- Helps understand the contribution of individual words.

**LIME – Local Interpretable Model-Agnostic Explanations**

- Generates perturbed versions of the input.
- Builds a locally interpretable approximation of the model.
- Identifies influential words for an individual prediction.

Both methods are used for single-comment sentiment explanations.

The application also generates a short template-based rationale from influential words. This is not currently an LLM-generated explanation.

### 4. Bulk CSV Analysis

- Upload CSV files containing customer comments.
- Validate the required `comment` column.
- Process comments individually.
- Track successfully processed and failed records.
- Generate batch-level sentiment summaries.
- Download a PDF report.

Explainability is skipped in bulk processing to reduce computational overhead.

### 5. Interactive Analytics Dashboard

The dashboard provides:

- Total analysed comments.
- Sentiment distribution.
- Aspect-wise sentiment breakdown.
- Recently analysed comments.
- Aggregated analysis statistics.

### 6. PDF Report Generation

The reporting module uses ReportLab to generate downloadable PDF reports containing:

- Overall analysis summary.
- Sentiment distribution.
- Aspect distribution.
- Comment-level predictions.
- Hindi and Marathi Devanagari font support.
- Emoji rendering using Twemoji images.

---

## 🏗️ Architecture

MultilingualSentX follows a layered client-server architecture with REST API communication.

### High-Level System Architecture

```mermaid
flowchart TB
    U["👤 User / Analyst"]

    subgraph FRONTEND["Presentation Layer"]
        R["React + Vite"]
        P["Home | Analysis | Bulk Upload"]
        D["Results | Dashboard"]
        API["api.js"]
        R --> P
        R --> D
        P --> API
        D --> API
    end

    subgraph BACKEND["Application Layer"]
        F["Flask Application"]
        A["Single Analysis Blueprint"]
        B["Bulk Analysis Blueprint"]
        C["Dashboard Blueprint"]
        F --> A
        F --> B
        F --> C
    end

    subgraph ML["Machine Learning Layer"]
        S["MuRIL Sentiment Model"]
        AS["MuRIL Aspect Model"]
        X["SHAP + LIME"]
        PDF["PDF Report Generator"]
    end

    subgraph DATA["Data Layer"]
        M[("MongoDB")]
        SM[("Saved Model Files")]
    end

    U --> R
    API <-->|"REST / JSON"| F
    A --> S
    A --> AS
    A --> X
    B --> S
    B --> AS
    B --> PDF
    A --> M
    B --> M
    C --> M
    S <--> SM
    AS <--> SM
```

### Single Comment Analysis Workflow

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Flask API
    participant DB as MongoDB
    participant S as MuRIL Sentiment
    participant A as MuRIL Aspect
    participant X as SHAP + LIME

    User->>UI: Enter customer review
    UI->>API: POST /analyze/single
    API->>DB: Store comment
    API->>S: Predict sentiment
    S-->>API: Label + confidence
    API->>A: Predict aspect
    A-->>API: Aspect + confidence
    API->>X: Generate explanation
    X-->>API: SHAP and LIME words
    API->>DB: Store analysis result
    API-->>UI: Return complete result
    UI-->>User: Display predictions and explanations
```

### Bulk Analysis Workflow

```mermaid
flowchart TD
    A["Upload CSV File"] --> B["Validate CSV"]
    B --> C{"Contains comment column?"}
    C -->|No| D["Return Validation Error"]
    C -->|Yes| E["Create Batch Record"]
    E --> F["Read and Validate Rows"]
    F --> G["MuRIL Sentiment Prediction"]
    G --> H["MuRIL Aspect Prediction"]
    H --> I["Save Results in MongoDB"]
    I --> J{"More Comments?"}
    J -->|Yes| F
    J -->|No| K["Generate Batch Summary"]
    K --> L["Generate PDF Report"]
    L --> M["Display Results and Dashboard"]
```

### Machine Learning Training Pipeline

```mermaid
flowchart TD
    A["Labelled Review Datasets"] --> B["Text and Label Preparation"]
    B --> C["MuRIL Tokenizer"]
    C --> D["WordPiece Tokenization"]
    D --> E["Fine-tuning with PyTorch"]
    E --> F["Validation After Each Epoch"]
    F --> G["Select Best Macro-F1 Checkpoint"]
    G --> H["Save Model and Tokenizer"]
    H --> I["Flask Inference Pipeline"]
```

---

## 🧠 Machine Learning

### Model Selection: MuRIL

MultilingualSentX uses **MuRIL (Multilingual Representations for Indian Languages)** developed by Google Research.

Pretrained model:

`google/muril-base-cased`

MuRIL is based on the BERT-style Transformer encoder architecture and is pretrained for Indian-language understanding, including transliterated text.

It is particularly relevant to this project because customers frequently write Hindi and Marathi words using the Latin alphabet.

### Model Architecture

Both classifiers use the same pretrained MuRIL encoder architecture but have separately trained classification heads.

```mermaid
flowchart TB
    A["Input Review"]
    B["MuRIL WordPiece Tokenizer"]
    C["Token IDs + Attention Mask"]
    D["12 Transformer Encoder Layers"]
    E["[CLS] Representation"]
    F["Classification Head"]

    A --> B --> C --> D --> E --> F

    F --> G["Sentiment: 3 Classes"]
    F --> H["Aspect: 6 Classes"]
```

### Model Configuration

| Parameter | Sentiment Model | Aspect Model |
|---|---:|---:|
| Base Model | MuRIL Base Cased | MuRIL Base Cased |
| Hugging Face ID | `google/muril-base-cased` | `google/muril-base-cased` |
| Number of Classes | 3 | 6 |
| Maximum Sequence Length | 128 | 128 |
| Epochs | 3 | 8 |
| Training Batch Size | 32 | 16 |
| Evaluation Batch Size | 32 | 16 |
| Optimizer | AdamW | AdamW |
| Best Model Selection | Macro-F1 | Macro-F1 |
| Mixed Precision | FP16 | FP16 when CUDA is available |
| Training Hardware | NVIDIA T4 GPU | NVIDIA T4 GPU |

The models are trained using Hugging Face Transformers and PyTorch.

### Prediction Process

1. Receive the input review.
2. Tokenize the review using the MuRIL tokenizer.
3. Generate input IDs and attention masks.
4. Pass the input through the Transformer encoder.
5. Obtain classification logits.
6. Apply the softmax function.
7. Select the class with the highest probability.
8. Return the predicted label and confidence.

Softmax:

\[
P(y=i|x)=\frac{e^{z_i}}{\sum_{j=1}^{C}e^{z_j}}
\]

Where:

- \(z_i\) represents the logit for class \(i\).
- \(C\) represents the number of classes.
- \(P(y=i|x)\) represents the predicted class probability.

---

## 📊 Datasets

Two separate datasets are used for the two classification tasks.

### Dataset 1: Sentiment Classification

**File:** `MultilingualSentX_product_reviews_FINAL_CLEAN.csv`

| Property | Value |
|---|---|
| Total Records | 60,000 |
| Negative | 20,000 |
| Neutral | 20,000 |
| Positive | 20,000 |
| Training Set | 47,991 |
| Validation Set | 5,986 |
| Testing Set | 6,023 |
| Number of Sentiment Classes | 3 |

The dataset includes:

- Raw and normalized comments.
- Language patterns.
- Script and emoji information.
- Sentiment labels.
- Aspect labels.
- Predefined dataset splits.

The dataset contains 11 combinations of English, Hindi and Marathi language patterns, and approximately 35% of comments contain emojis.

**Important:** The 60,000-comment dataset uses a separate ten-aspect taxonomy. It is not the training dataset for the six-class aspect classifier.

### Dataset 2: Aspect Classification

**File:** `MultilingualSentX_product_reviews_600_final.csv`

| Property | Value |
|---|---:|
| Total Reviews | 600 |
| Quality | 196 |
| Sound | 127 |
| Performance | 101 |
| Comfort | 65 |
| Battery | 61 |
| Camera | 50 |

**Dataset split:**

| Subset | Records |
|---|---:|
| Training | 420 |
| Validation | 90 |
| Testing | 90 |
| Total | 600 |

The dataset uses stratified splitting with random state 42.

---

## 📈 Experimental Results

### Classical Sentiment Baselines

The project evaluates three classical machine-learning models using the same predefined training and testing splits.

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| TF-IDF + Naive Bayes | 100% | 100% |
| TF-IDF + Logistic Regression | 100% | 100% |
| TF-IDF + Linear SVM | 100% | 100% |
| Fine-tuned MuRIL | Pending final evaluation | Pending final evaluation |

### Ten-Class Aspect Baseline

A separate Logistic Regression baseline was evaluated on the ten-aspect labels of the 60,000-review dataset.

| Metric | Result |
|---|---:|
| Accuracy | 98.79% |
| Macro Precision | 99.01% |
| Macro Recall | 97.74% |
| Macro-F1 | 98.30% |

These results belong to the ten-class classical baseline, not the six-class MuRIL aspect classifier.

### Dataset Audit and Limitations

An important finding during experimentation was that the sentiment dataset is highly separable using simple lexical features.

The dataset audit identified:

- 56,225 unique comments out of 60,000 records.
- 3,775 repeated comment rows.
- 580 test reviews and 629 validation reviews also appeared in training.
- Removing test-text overlap still resulted in perfect Logistic Regression accuracy.
- All 60,000 comments use Roman script; Devanagari characters are absent.

Consequently, perfect baseline scores should not be interpreted as proof of real-world generalisation.

Final MuRIL accuracy and F1 values must be inserted after the final independent evaluation.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend and ML development |
| PyTorch | Deep learning framework |
| Hugging Face Transformers | MuRIL model implementation |
| MuRIL | Indian multilingual text understanding |
| SHAP | Feature attribution |
| LIME | Local model explanations |
| Flask | REST API development |
| Flask-CORS | Cross-origin communication |
| React | Frontend development |
| Vite | Frontend build and development server |
| React Router | Page navigation |
| MongoDB | Document-based database |
| PyMongo | MongoDB connectivity |
| Pandas | CSV processing |
| Scikit-learn | Baseline ML and evaluation |
| ReportLab | PDF report generation |
| Docker | Local MongoDB deployment |
| Google Colab | Model training using GPU |
| Git & GitHub | Version control |

---

## 📁 Project Structure

```text
MultilingualSentX/
│
├── app/
│   ├── __init__.py
│   │
│   ├── routes/
│   │   ├── analyze.py
│   │   ├── bulk.py
│   │   └── dashboard.py
│   │
│   ├── models/
│   │   └── ...
│   │
│   └── db/
│       └── connection.py
│
├── configs/
│   └── ...
│
├── data/
│   └── ...
│
├── docs/
│   └── ...
│
├── fonts/
│   └── NotoSansDevanagari-Regular.ttf
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── notebooks/
│   └── ...
│
├── saved_models/
│   ├── muril_sentiment/
│   └── muril_aspect/
│
├── src/
│   ├── predict_sentiment.py
│   ├── predict_aspect.py
│   ├── explain_sentiment.py
│   └── ...
│
├── tests/
│   └── ...
│
├── .gitignore
├── README.md
├── requirements.txt
├── run.py
└── test_aspect.py
```

**Note:** The saved model weights and potentially large datasets are maintained separately from the source-code repository. The exact contents of individual folders may evolve during development.

---

## ⚙️ Installation and Setup

Follow these instructions to run MultilingualSentX locally on Windows.

### Prerequisites

Install the following:

- Python 3.10 or compatible project-supported version.
- Node.js and npm.
- Git.
- Docker Desktop.
- MongoDB tools (optional, for database inspection).

### Step 1: Clone the Repository

```bash
git clone https://github.com/avaleajay170/MultilingualSentX.git

cd MultilingualSentX
```

### Step 2: Create a Python Virtual Environment

```bash
python -m venv venv
```

Activate it:

```cmd
venv\Scripts\activate
```

### Step 3: Install Backend Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

If the PDF reporting dependencies are not already included:

```bash
pip install emoji pillow requests
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root.

Example configuration (use the exact variable names expected by `app/db/connection.py`):

```env
MONGODB_URI=mongodb://localhost:27017/
DATABASE_NAME=multilingualsentx
```

Do not commit `.env` or expose database credentials publicly.

### Step 5: Start MongoDB Using Docker

```bash
docker run -d --name mongo-local -p 27017:27017 mongo:7
```

If the container already exists:

```bash
docker start mongo-local
```

Check the running container:

```bash
docker ps
```

### Step 6: Prepare the Trained Models

Place the trained model directories in:

```text
saved_models/
    muril_sentiment/
    muril_aspect/
```

Each directory should contain the model weights, configuration and tokenizer files required by its prediction module.

**Important:** Model weights are not automatically downloaded or trained by `run.py`. Training was performed separately using Google Colab.

### Step 7: Start the Flask Backend

From the project root:

```bash
python run.py
```

Backend development address:

```text
http://localhost:5000
```

### Step 8: Start the React Frontend

Open another terminal:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend address:

```text
http://localhost:5173
```

### Step 9: Open the Application

Open the frontend in your browser:

```text
http://localhost:5173
```

---

## 🔌 API Documentation

The backend exposes REST endpoints for individual analysis, bulk processing and dashboard analytics.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/analyze/single` | Analyse one customer review |
| POST | `/analyze/bulk` | Upload and analyse CSV |
| GET | `/analyze/bulk/{batch_id}` | Retrieve batch analysis |
| GET | `/analyze/bulk/{batch_id}/report` | Download PDF report |
| GET | `/dashboard/stats` | Retrieve dashboard statistics |
| GET | `/dashboard/recent` | Retrieve recent analyses |

### 1. Single Comment Analysis

**Endpoint:**

```http
POST /analyze/single
```

**Request:**

```json
{
  "text": "Product khup mast aahe but delivery late zali"
}
```

The API returns the sentiment prediction, aspect prediction, confidence values and available explanation fields.

### 2. Bulk CSV Analysis

**Endpoint:**

```http
POST /analyze/bulk
```

Request type: `multipart/form-data`

Required file structure:

```csv
comment
"Product khup mast aahe"
"Battery life bahut kharab hai"
"Camera quality is excellent"
```

The CSV must contain a column named `comment`.

### 3. Retrieve Batch Results

```http
GET /analyze/bulk/{batch_id}
```

Returns the batch status and analysis summary.

### 4. Download PDF Report

```http
GET /analyze/bulk/{batch_id}/report
```

Returns the generated PDF report.

### 5. Dashboard Statistics

```http
GET /dashboard/stats
```

Returns aggregate analysis statistics and aspect-wise sentiment information.

### 6. Recent Analyses

```http
GET /dashboard/recent
```

Returns the ten most recent analyses.

---

## 🗄️ Database Design

MongoDB is used as the primary database.

Database name:

```text
multilingualsentx
```

### Collections

**1. comments**

Stores original customer comments.

Fields include:

- `text`
- `source`
- `batch_id`
- `created_at`

**2. analysis_results**

Stores model predictions and explanations.

Fields include:

- `comment_id`
- `detected_languages`
- `sentiment`
- `sentiment_confidence`
- `aspect`
- `aspect_confidence`
- `explanation`
- `model_used`
- `created_at`

**3. batches**

Stores bulk-upload information.

Fields include:

- `filename`
- `total_comments`
- `status`
- `created_at`

### Entity Relationship

```mermaid
erDiagram
    BATCHES ||--o{ COMMENTS : contains
    COMMENTS ||--|| ANALYSIS_RESULTS : produces

    BATCHES {
        string filename
        int total_comments
        string status
        datetime created_at
    }

    COMMENTS {
        string text
        string source
        string batch_id
        datetime created_at
    }

    ANALYSIS_RESULTS {
        string comment_id
        string sentiment
        float sentiment_confidence
        string aspect
        float aspect_confidence
        object explanation
        datetime created_at
    }
```

---

## 🧪 Testing

Testing focuses on backend functionality, API validation, data storage, bulk processing and PDF generation.

The project report records 12 successful backend tests using pytest, Flask's test client and mocked dependencies.

### Testing Coverage

| Test Area | Test Scenario |
|---|---|
| Application | Backend root endpoint |
| Single Analysis | Valid comment submission |
| Validation | Missing or blank text |
| Bulk Upload | Missing file |
| File Validation | Incorrect file format |
| CSV Validation | Missing comment column |
| Batch Processing | Empty CSV rows |
| Database | Comment and result storage |
| Dashboard | Statistics and recent results |
| PDF | Report generation |

The report records successful unit and integration tests. Model accuracy is evaluated separately and is not established by these mocked backend tests.

---

## ⚡ Performance and Design Decisions

### Lazy Model Loading

The models are loaded only when the first prediction request arrives and then reused through module-level cached variables.

This avoids repeatedly loading large model weights for every comment.

### Separate Models for Separate Tasks

Two independent MuRIL classifiers are used because the sentiment and aspect tasks have different datasets and different label spaces.

### Explanation Only for Single Analysis

SHAP and LIME are computationally expensive compared with ordinary inference. They are therefore skipped during bulk processing.

### Synchronous Bulk Processing

The current bulk implementation processes comments sequentially. It is reliable for smaller CSV files but can take longer for large datasets.

---

## ⚠️ Current Limitations

The following limitations are important when interpreting the current system.

1. The sentiment dataset is highly structured and achieves perfect results with classical baselines.
2. The 60,000-review dataset contains Roman-script text only; Devanagari generalisation has not been independently established.
3. The six-class aspect model is trained on a relatively small dataset of 600 reviews.
4. The final MuRIL evaluation metrics need to be added from the final Colab evaluation.
5. Real-time language detection is not implemented; the current API uses a placeholder.
6. The natural-language explanation is template-generated rather than produced by a connected LLM.
7. Bulk processing is synchronous.
8. Each review receives one overall sentiment and one aspect, so multiple aspects within a single review are not independently classified.
9. Quantitative faithfulness evaluation of SHAP and LIME has not yet been conducted.
10. Comparison with other Transformer models remains incomplete.

---

## 🔮 Future Scope

The project can be extended through the following improvements:

- [ ] Compare MuRIL with XLM-RoBERTa, mBERT and IndicBERT using identical experimental splits.
- [ ] Collect and annotate larger, naturally written Hindi–Marathi–English datasets.
- [ ] Improve Devanagari and transliteration handling through dedicated evaluation.
- [ ] Expand aspect categories to include Price, Packaging, Design, Delivery, Usability and Service.
- [ ] Implement actual language detection.
- [ ] Introduce multi-aspect sentiment classification.
- [ ] Integrate a real LLM for evidence-grounded natural-language explanations.
- [ ] Implement asynchronous bulk processing.
- [ ] Add authentication and user management.
- [ ] Improve PDF reporting and interactive analytics.
- [ ] Evaluate explanation faithfulness and model robustness.

---

## 👨‍💻 Project Team

**Vishwakarma Institute of Technology, Pune**

Department of Information Technology

Academic Year: 2026–27

| Team Member | Roll Number |
|---|---:|
| Shreya Vazarkar | 08 |
| Oshan Mitkari | 13 |
| Ajay Avale | 21 |
| Vaibhav Bhagat | 47 |

**Project Guide:** Prof. Anuja Zade

---

## 🙏 Acknowledgements

We sincerely thank our project guide, Prof. Anuja Zade, for her continuous guidance, valuable feedback and encouragement throughout the development of MultilingualSentX.

We also acknowledge the open-source technologies and research contributions that made this project possible, particularly Google Research for MuRIL, Hugging Face for Transformers, the developers of PyTorch, SHAP and LIME, and the communities behind Flask, React, MongoDB and Docker.

---

## 📚 References

1. Khanuja et al., *MuRIL: Multilingual Representations for Indian Languages*, 2021. https://arxiv.org/abs/2103.10730
2. Devlin et al., *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*, NAACL-HLT, 2019.
3. Conneau et al., *Unsupervised Cross-lingual Representation Learning at Scale*, ACL, 2020.
4. Lundberg and Lee, *A Unified Approach to Interpreting Model Predictions*, NeurIPS, 2017.
5. Ribeiro et al., *"Why Should I Trust You?": Explaining the Predictions of Any Classifier*, KDD, 2016.

---

<p align="center">
  <strong>MultilingualSentX</strong>
  <br/>
  Making Multilingual Customer Feedback More Understandable, Explainable and Actionable.
  <br/><br/>
  ⭐ If you find this project interesting, consider starring the repository!
</p>
