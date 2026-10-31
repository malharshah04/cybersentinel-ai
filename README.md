# 🛡️ CyberSentinel AI
### AI-Assisted Cybersecurity Threat Intelligence & Network Intrusion Detection Platform

CyberSentinel AI is an AI-assisted cybersecurity platform designed to identify potentially malicious URLs, analyze phishing indicators, and detect suspicious network traffic using machine learning.

The platform integrates URL Threat Intelligence, heuristic-based URL analysis, Random Forest classification, and a Network Intrusion Detection System (NIDS) into a unified web application.

It aims to simplify initial cybersecurity analysis by providing structured results, threat indicators, and classification summaries through an intuitive dashboard.

---

## 🚀 Key Features

### 1. URL Threat Intelligence & Scanner
- Analyze submitted URLs and domain names for potential threats.
- Integrates Google Safe Browsing API to identify known malicious URLs.
- Uses rule-based heuristics to identify suspicious URL characteristics.
- Detects indicators such as:
  - Unusually long URLs.
  - Excessive subdomains.
  - IP-address-based hosts.
  - Suspicious symbols and embedded credentials.
  - Potentially misleading domain structures.
- Uses a Random Forest machine learning classifier to evaluate lexical URL features.
- Provides verdicts such as CLEAN, SUSPICIOUS, MALICIOUS, and UNVERIFIED.

### 2. Network Intrusion Detection System (NIDS)
- Upload network-flow datasets in CSV format.
- Uses a trained machine learning pipeline developed using the UNSW-NB15 dataset.
- Applies preprocessing to numerical and categorical features.
- Uses a Random Forest classifier to identify:
  - Normal network traffic.
  - Potential attack traffic.
- Displays individual predictions and summary statistics.

**Note:** The current implementation performs batch analysis of uploaded CSV files. Live packet capture and continuous network monitoring are not implemented.

### 3. AI SOC Assistant
- Dedicated interface for cybersecurity-related questions.
- Designed to assist with basic cybersecurity queries and threat-related information.
- Requires separate AI service/provider configuration.

### 4. Modular Backend Architecture
- REST API-based communication between frontend and backend.
- Separate services for URL analysis and network intrusion detection.
- Input validation and structured response handling.
- Defensive handling of unavailable external threat intelligence services.

---

## 🧠 Machine Learning

CyberSentinel AI uses two independent Random Forest-based machine learning components.

| Component | Purpose | Technology |
|---|---|---|
| URL Classifier | Analyzes lexical URL features | Random Forest |
| NIDS Classifier | Classifies network-flow records | Random Forest |
| Data Preprocessing | Handles numerical and categorical features | Scikit-learn |
| Dataset | Network intrusion detection | UNSW-NB15 |

The NIDS pipeline includes:
- ColumnTransformer
- Missing-value imputation
- OneHotEncoder
- Random Forest classifier

The trained NIDS model is loaded for inference rather than retrained during every scan.

---

## 🏗️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js |
| Backend | NestJS, Fastify |
| Runtime | Node.js |
| Machine Learning | Python, Scikit-learn |
| Classification | Random Forest |
| Threat Intelligence | Google Safe Browsing API |
| Dataset | UNSW-NB15 |
| Version Control | Git, GitHub |

---

## ⚙️ System Architecture

The application follows a modular client-server architecture.

1. The user interacts with the Next.js frontend.
2. The frontend communicates with the NestJS backend through REST APIs.
3. The backend routes requests to the appropriate analysis module.
4. The URL scanner combines threat intelligence, heuristic analysis, and URL machine learning.
5. The NIDS module validates uploaded CSV records and processes them through the trained ML pipeline.
6. The backend returns predictions and analysis results.
7. The frontend presents the results through the dashboard.

---

## 📊 Project Testing & Results

The following functional testing observations were documented during development:

### URL Scanner
- Google Safe Browsing returned NO_MATCH for Google.
- Official malware test URL was identified as MALICIOUS.
- Official social engineering test URL was identified as MALICIOUS.
- Provider configuration issues were identified and resolved during integration testing.

### NIDS Module
- Successfully processed uploaded network-flow CSV files.
- A reported mixed test containing 20 records produced:
  - 10 Normal predictions.
  - 10 Attack predictions.

### Backend Testing
- 92 tests passed across 9 test suites.
- Production backend build completed successfully.

These results represent development and functional testing observations, not independent real-world detection accuracy benchmarks.

---

## 🔒 Security & Reliability Considerations

- External threat intelligence failures are reported as UNVERIFIED rather than automatically treating URLs as safe.
- A Google Safe Browsing NO_MATCH response is not a guarantee that a URL is harmless.
- Machine learning predictions are advisory and should not independently certify a URL as safe.
- NIDS predictions apply to uploaded dataset records and do not guarantee detection of every attack.
- The Dark Web Breach Check is currently a simulated demonstration feature, not a live breach lookup service.

---

## 🔮 Future Enhancements

- Live network traffic capture and streaming intrusion detection.
- Improved ML evaluation using precision, recall, F1-score, and confusion matrices.
- Expanded phishing URL datasets and model validation.
- Historical scan records and downloadable reports.
- Role-based access control.
- Automated security alerts and incident triage.
- Improved AI SOC Assistant with a verified AI provider.
- Additional security testing and deployment hardening.

---

## 🎯 Applications

- Phishing URL identification and cybersecurity awareness.
- Initial screening of suspicious web links.
- Network intrusion detection laboratory exercises.
- Machine learning-based cybersecurity demonstrations.
- SOC workflow and incident triage demonstrations.

---

## 👨‍💻 Contributors

Developed as part of **Innovative Product Development – III (IPD-III)**.

- Malhar Shah


**Institution:** Dwarkadas J. Sanghvi College of Engineering  
**Department:** Electronics and Telecommunication Engineering  
**Academic Year:** 2026–2027

---

## 📚 References

- [UNSW-NB15 Dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)
- [Google Safe Browsing API](https://developers.google.com/safe-browsing)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [NestJS Documentation](https://docs.nestjs.com/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Fastify Documentation](https://fastify.dev/docs/latest/)

---

**CyberSentinel AI — Making Cybersecurity Analysis Smarter, Structured, and Accessible.**
