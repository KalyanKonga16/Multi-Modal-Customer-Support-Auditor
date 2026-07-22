# 🎧 Vocalytics

**AI-powered, serverless customer call auditing & analytics platform.**

Vocalytics turns raw customer support call recordings into structured, searchable business intelligence — automatically transcribing, analyzing sentiment, classifying topics, and tracking resolution rates, all through a live Streamlit dashboard.

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-vocalyticsforu.streamlit.app-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://vocalyticsforu.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS-S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Whisper_%26_Llama-F55036?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📖 Overview

**Vocalytics** (aka the *Multi‑Modal Customer Support Auditor*) is an end‑to‑end, event‑driven pipeline that automatically audits customer support calls. A user uploads one or more audio recordings through the Streamlit UI; behind the scenes, a serverless AWS pipeline transcribes the audio, runs sentiment analysis, classifies the topic, and determines whether the issue was resolved — with results streaming back live to an interactive dashboard.

It's built to answer three questions every support team cares about, automatically and at scale:

- 😊 **How do customers feel** during and after a call?
- 🏷️ **What are they calling about**, and which topics dominate?
- ✅ **Are their problems actually getting resolved?**

---

## 🏗️ Architecture

Vocalytics follows a fully decoupled, event‑driven serverless design — the Streamlit app never blocks on AI processing; it uploads and then *watches* for results.

```
┌─────────────┐     upload      ┌───────────┐   S3 event   ┌───────────────┐
│  Streamlit   │ ───────────────▶│  AWS S3    │─────────────▶│  AWS Lambda    │
│  Frontend    │                 │  Bucket    │              │ (lambda_function)│
│ (main.py)    │                 └───────────┘              └───────┬───────┘
│              │                                                     │
│  polls DB    │                                                     ▼
│  for new     │                                      ┌───────────────────────────┐
│  rows every  │                                      │ 1. Groq Whisper Large v3   │
│  few seconds │                                      │    → speech-to-text        │
│              │                                      │ 2. Lightweight NumPy/TF-IDF │
│              │                                      │    sentiment model         │
│              │                                      │ 3. Groq Llama 3.1 8B       │
│              │                                      │    → topic + resolution    │
│              │                                      └──────────┬─────────────────┘
│              │                                                 ▼
│              │  reads results                     ┌───────────────────────┐
└──────┬───────┘◀───────────────────────────────────│  PostgreSQL Database   │
       │                                             │   call_analytics       │
       ▼                                             └───────────────────────┘
 📊 Live dashboard: KPIs, charts, call records
```

**Pipeline stages:**

1. **Upload** — User uploads a single file, multiple files, or a `.zip` batch via the Streamlit sidebar.
2. **Deduplication** — Each file is MD5‑hashed; duplicates already in the database (by audio hash) are skipped without re‑processing.
3. **Storage** — New audio is uploaded to an **S3 bucket**, keyed by hash to guarantee uniqueness.
4. **Trigger** — The S3 `PUT` event invokes an **AWS Lambda** function.
5. **Transcription** — Lambda calls the **Groq Whisper `large-v3`** translation endpoint, converting any spoken language into an English transcript.
6. **Content dedup** — The normalized transcript is hashed again, guarding against re-processing near-identical content uploaded under a different filename.
7. **Sentiment analysis** — A lightweight, self-contained **TF‑IDF + logistic regression** model (packaged as a pickled NumPy artifact, no heavy ML runtime needed in Lambda) classifies sentiment as positive, neutral, or negative.
8. **Topic & resolution classification** — **Groq Llama 3.1 8B Instant** reads the transcript and returns structured JSON: call topic (billing, technical support, refunds, etc.) and whether the issue was resolved.
9. **Persistence** — Results are written to a **PostgreSQL** table, `call_analytics`.
10. **Live feedback** — The Streamlit app polls the database in the background (`smart_wait_for_new_data`) and automatically reveals the new record once processing completes — no manual refresh needed.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📤 **Flexible uploads** | Single file, multiple files, or an entire `.zip` archive of calls |
| 🔁 **Smart deduplication** | Skips files already analyzed, both by exact audio hash and by transcript content |
| ⚡ **Serverless AI pipeline** | Transcription, sentiment, topic, and resolution detection run entirely on AWS Lambda |
| 🌍 **Multilingual input** | Whisper translation normalizes any spoken language into English before analysis |
| 🧠 **Dual-model intelligence** | A lightweight custom sentiment model + Llama 3.1 for topic/resolution reasoning |
| ⏳ **Live processing status** | Real-time polling UI shows upload → processing → completion without page reloads |
| 📊 **Interactive dashboard** | KPI cards, topic breakdown pie chart, sentiment bar chart, and a searchable call log |
| 🗂️ **Upload session reports** | Per-batch summary of uploaded / duplicate / failed files |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend / Dashboard** | [Streamlit](https://streamlit.io/), Plotly Express |
| **Compute (async processing)** | AWS Lambda |
| **Storage** | AWS S3 (audio files) |
| **Database** | PostgreSQL (`psycopg2`) |
| **Speech-to-Text** | Groq API — Whisper `large-v3` |
| **Topic / Resolution Reasoning** | Groq API — Llama `3.1-8b-instant` |
| **Sentiment Model** | Custom TF‑IDF + Logistic Regression (NumPy, pre-trained & pickled) |
| **Language** | Python |

---

## 📂 Project Structure

```
Vocalytics/
├── main.py               # Streamlit dashboard & upload frontend
├── lambda_function.py    # AWS Lambda handler — the AI processing pipeline
└── requirements.txt      # Python dependencies for the Streamlit app
```

> **Note:** `lambda_function.py` is deployed separately to AWS Lambda (with its own dependencies and the `sentiment_light.pkl` model artifact bundled into the deployment package/layer) — it does not run inside the Streamlit app itself.

---

## 🚀 Live Demo

The dashboard is deployed and publicly accessible on Streamlit Community Cloud:

### 👉 [vocalyticsforu.streamlit.app](https://vocalyticsforu.streamlit.app/)

Upload a sample `.mp3` / `.wav` call recording and watch it flow through transcription, sentiment scoring, and topic classification in real time.

---

## ⚙️ Getting Started (Local Setup)

### Prerequisites

- Python 3.10+
- An AWS account (S3 bucket + Lambda function configured with an S3 trigger)
- A PostgreSQL database (e.g. [Supabase](https://supabase.com/), [Neon](https://neon.tech/), or RDS)
- A [Groq API](https://groq.com/) key (for Whisper + Llama access)

### 1. Clone the repository

```bash
git clone https://github.com/KalyanKonga16/Vocalytics.git
cd Vocalytics
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure secrets

Create a `.streamlit/secrets.toml` file (used by `main.py`) with:

```toml
DATABASE_URL = "postgresql://user:password@host:port/dbname"
AWS_ACCESS_KEY = "your-aws-access-key"
AWS_SECRET_KEY = "your-aws-secret-key"
AWS_REGION = "us-east-1"
S3_BUCKET = "your-s3-bucket-name"
```

The Lambda function (`lambda_function.py`) requires its own environment variables set in the AWS Lambda console:

```
DATABASE_URL   = postgresql://user:password@host:port/dbname
GROQ_API_KEY   = your-groq-api-key
```

### 4. Set up the database table

```sql
CREATE TABLE call_analytics (
    id SERIAL PRIMARY KEY,
    filename TEXT,
    topic TEXT,
    customer_sentiment TEXT,
    problem_resolved BOOLEAN,
    transcript TEXT,
    audio_hash TEXT UNIQUE,
    transcript_hash TEXT,
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Deploy the Lambda function

Package `lambda_function.py` along with its dependencies (`boto3`, `requests`, `psycopg2`, `numpy`) and the `sentiment_light.pkl` model artifact, then deploy it to AWS Lambda with an **S3 trigger** on the `ObjectCreated` event for your upload bucket/prefix.

### 6. Run the Streamlit app locally

```bash
streamlit run main.py
```

The app will be available at `http://localhost:8501`.

---

## 📊 Dashboard at a Glance

Once calls have been processed, the dashboard surfaces:

- **📞 Total Calls** — overall volume analyzed
- **😡 Negative Calls** — count flagged with negative sentiment
- **✅ Resolved** — count of issues marked as resolved
- **📈 Resolution Rate** — resolved calls as a percentage of total
- **🏷️ Calls by Topic** — donut chart breakdown by category
- **😊 Sentiment Breakdown** — bar chart of positive / neutral / negative calls
- **📋 Call Records** — full searchable table with transcripts

---

## 🗺️ Roadmap Ideas

- [ ] Authentication & multi-tenant support for teams
- [ ] Exportable PDF/CSV audit reports
- [ ] Configurable topic taxonomy per organization
- [ ] Speaker diarization (agent vs. customer sentiment)
- [ ] Alerting for high-volume negative sentiment spikes

---

## 📄 License

This project is licensed under the MIT License — feel free to use, modify, and build on it.

---

## 🙌 Author

Built by [**Kalyan Konga**](https://github.com/KalyanKonga16)

If you find this project useful, consider ⭐ starring the repo!
