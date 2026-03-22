# 📊 Log Classification Service

A robust, multi-layered log classification system exposed as a FastAPI web service. This project intelligently categorizes system and application logs using a combination of Regular Expressions, local Machine Learning (BERT embeddings + scikit-learn), and Large Language Models (LLM via Groq).

## ✨ Features

* **Multi-Strategy Classification**: Routes logs through different processing pipelines depending on their source and complexity.
* **FastAPI Backend**: Provides a simple `/classify/` endpoint to upload a CSV file and receive an annotated CSV in return.
* **Regex Processing**: Extremely fast, rule-based matching for standard system notifications and user actions.
* **BERT Embeddings Classifier**: Utilizes lightweight `all-MiniLM-L6-v2` sentence transformers combined with a trained scikit-learn model for generalized log classification.
* **LLM Agent Processing**: Connects to Groq to contextually understand and classify complex or legacy logs (e.g., from `LegacyCRM`) into specific categories like "Workflow Error" and "Deprecation Warning".

## 🏗️ Architecture

The classification logic follows this fallback structure:
1. **Source Check**: If the log source is `LegacyCRM`, it is directly routed to the **LLM Processor**.
2. **Regex First**: For all other sources, the system first attempts to match known patterns (e.g., successful backups, user logins) using the **Regex Processor**.
3. **BERT Fallback**: If the Regex processor fails to find a match, the log is converted to embeddings and classified using the pre-trained **BERT Processor**.

## 🛠️ Tech Stack

* **Framework**: FastAPI (v0.115.6)
* **Data Processing**: Pandas
* **Machine Learning**: Scikit-learn, Sentence-Transformers, Joblib
* **LLM Integration**: Groq API

## 🚀 Getting Started

### Prerequisites

* Python 3.8+
* A Groq API Key (for LLM processing)

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/log-classification.git](https://github.com/your-username/log-classification.git)
   cd log-classification
   ```

   ### Installation

1. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

   Configure Environment Variables:
Create a .env file in the root directory and add your Groq API key:

Code snippet
GROQ_API_KEY=your_api_key_here
Running the Application
Start the FastAPI server using Uvicorn:

Bash
uvicorn server:app --reload
The server will start on http://127.0.0.1:8000.

📡 API Usage
POST /classify/
Upload a CSV file containing your raw logs.

Requirements:

The uploaded file must be in .csv format.

It must contain two specific columns: source and log_message.

Example using curl:

Bash
curl -X 'POST' \
  '[http://127.0.0.1:8000/classify/](http://127.0.0.1:8000/classify/)' \
  -H 'accept: application/json' \
  -H 'Content-Type: multipart/form-data' \
  -F 'file=@your_logs.csv'
Response:
Returns a downloadable CSV file (output.csv) that includes a newly appended target_label column containing the classification results.

🤝 Contributing
Contributions, issues, and feature requests are welcome!
Feel free to check the issues page.
