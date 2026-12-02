# 🛡️ CyberSense AI

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10%2B-brightgreen.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

**CyberSense AI** is an AI-powered cybersecurity assistant and threat-detection platform designed to identify phishing URLs, analyze suspicious emails, detect network anomalies, and enrich alerts with real-time threat intelligence.

---

## ✨ Key Features

- **🔍 Phishing & URL Detection:** Evaluates URLs, domains, and email content using machine learning and heuristic analysis to flag malicious links.
- **📊 Network Anomaly Detection:** Inspects traffic logs and connection patterns to surface unusual or potentially hostile activity.
- **🌐 Threat Intelligence Integration:** Connects with external APIs (such as VirusTotal, AbuseIPDB, and URLhaus) for real-time reputation checks.
- **⚡ Interactive Web Dashboard:** Clean web interface to scan inputs, view risk scores, and inspect detailed threat breakdowns.
- **☁️ Cloud-Ready Deployment:** Configured for quick deployment on platforms like Render, Railway, or Docker.

---

## 🛠️ Tech Stack

- **Backend:** Python, FastAPI / Flask
- **AI / ML:** Scikit-learn, Pandas, NumPy (or LLM-based classification)
- **Frontend:** HTML, CSS, JavaScript (or React / Tailwind CSS)
- **Threat Intel APIs:** VirusTotal, AbuseIPDB, URLhaus
- **Deployment:** Render / Docker

---

## 📁 Project Structure

```text
cybersense-ai/
├── app/
│   ├── main.py              # Application entry point & API routes
│   ├── phishing.py          # URL & email phishing detection logic
│   ├── anomaly.py           # Network/log anomaly detection module
│   └── threat_intel.py      # External threat-intelligence API wrappers
├── templates/               # Frontend HTML templates
├── static/                  # CSS, JS, and static assets
├── .env.example             # Sample environment variables
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- `pip` (Python package manager)
- API keys for any threat-intelligence providers you plan to use (optional for local heuristic mode)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/cybersense-ai.git
   cd cybersense-ai
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On macOS/Linux:
   source venv/bin/activate
   # On Windows:
   venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Copy `.env.example` to `.env` and add your API keys:
   ```env
   VIRUSTOTAL_API_KEY=your_virustotal_key_here
   ABUSEIPDB_API_KEY=your_abuseipdb_key_here
   SECRET_KEY=your_app_secret_key
   ```

5. **Run the application:**
   ```bash
   uvicorn app.main:app --reload
   ```
   *(If using Flask, run `python app/main.py` instead.)*

6. Open your browser and visit `http://127.0.0.1:8000`.

---

## 📡 Example Usage (API)

**Scan a URL for phishing:**
```bash
curl -X POST "http://127.0.0.1:8000/api/scan-url" \
  -H "Content-Type: application/json" \
  -d '{"url": "http://suspicious-login-example.com"}'
```

**Sample Response:**
```json
{
  "url": "http://suspicious-login-example.com",
  "risk_score": 87,
  "verdict": "High Risk (Phishing)",
  "signals": [
    "Suspicious keyword in domain",
    "Missing HTTPS",
    "Flagged by threat intelligence"
  ]
}
```

---

## ☁️ Deployment (Render)

1. Push this repository to GitHub.
2. Create a new **Web Service** on [Render](https://render.com/) and connect your repo.
3. Set the build and start commands:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Add your `.env` variables in the Render dashboard and deploy.

---

## 🗺️ Roadmap

- [ ] Real-time email header & attachment analysis
- [ ] Browser extension for live phishing alerts
- [ ] User authentication & scan history dashboard
- [ ] Automated PDF/JSON threat reports

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m "Add AmazingFeature"`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## ⚠️ Disclaimer

CyberSense AI is intended for educational, research, and defensive cybersecurity purposes only. Always ensure you have proper authorization before scanning external networks or systems.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.