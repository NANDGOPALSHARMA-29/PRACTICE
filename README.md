# Project Report: AI-Based Web Application Attack Detection

## 1. Project Overview
**Project Title**: AI-Based Web Application Attack Detection (AI-WAF)
**Theme**: Cybersecurity, Web Application Defense, Artificial Intelligence

## 2. Problem Statement
Web applications require intelligent systems to automatically detect and prevent cyberattacks. Developers and security administrators face the constant threat of application-layer attacks (such as SQL Injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery). There is a critical need for an automated layer of defense that not only blocks these attacks in real-time but also provides actionable security insights to administrators, without blocking legitimate user traffic.

---

## 3. Detailed Explanation of the Proposed Solution
We propose an **AI-driven Web Application Firewall (WAF)** acting as a Reverse Proxy. The system sits directly in front of the target web application, intercepting all incoming HTTP/HTTPS requests before they reach the backend server.

The solution extracts the complete request payload (URLs, queries, headers, and body) and processes it through a **Dual-Engine Detection pipeline**:
1. **Regex Pattern Matching**: Instantly catches known malicious payloads (canonical SQLi and XSS scripts) for extreme performance.
2. **Machine Learning Classifier**: An NLP-trained AI model evaluates the payload probabilistically. If it detects anomalous syntax obfuscation not covered by standard Regex, it flags the request with a confidence score.
3. **Rate Limiting Engine**: Automatically tracks requests originating from specific IP addresses using a sliding window algorithm to mitigate brute-force and DDoS spam.
4. **Real-time SoC Dashboard**: Safe traffic is forwarded to the backend smoothly, whereas malicious payloads are blocked (HTTP 403) and beamed instantly via WebSocket telemetry to a visual Security Operations Center (SoC) monitor.

## 4. How it Addresses the Problem
- **Real-time execution**: By utilizing a Reverse Proxy framework, attacks are blocked exactly when they happen, neutralizing the threat before it touches the vulnerable database.
- **Security Insights**: Security administrators are provided with a Live Monitor calculating total traffic volume, attack frequency, and the exact reasons/payloads for blocked attempts.
- **Accuracy**: It limits false positives by primarily leveraging strict grammar rules for apparent attacks, and applying the ML model to dynamically verify edge cases.

## 5. Innovation and Uniqueness of the Solution
Unlike traditional firewall software that relies solely on static, easily bypassed rigid rule-sets, this project employs a **Hybrid Analytical Engine (Rules + AI)**. The primary innovation is bringing high-end enterprise security features (Machine Learning traffic evaluation & Web Socket real-time log ingestion) into a lightweight, plug-and-play middleware. Developers do not need to rewrite their vulnerable legacy code; they simply place this proxy in front of it.

---

## 6. Technologies to be Used
- **Programming Language**: Python 3.11+
- **Web/Proxy Framework**: Flask (Python)
- **Machine Learning**: Scikit-Learn (Logistic Regression / TF-IDF Vectorization)
- **Real-Time Communication**: Flask-SocketIO (WebSocket Protocol)
- **Database**: SQLite (for persistent logging telemetry)
- **Frontend / Dashboard**: Vanilla HTML5, CSS3, JavaScript (Inter font styling, SOC aesthetics)

## 7. Methodology and Process for Implementation

### System Architecture & Workflow
```mermaid
graph TD
    A[Client Browser / Hacker] -->|HTTP Request| B(AI WAF: Port 5000)
    B --> C{Rate Limiter Check}
    C -->|Exceeded Limit| D[403 Block + Alert]
    C -->|Within Limit| E[Payload Extractor]
    E --> F{Rule / ML Engine}
    F -->|Attack Detected| D
    F -->|Traffic Safe| G[Proxy Forward Header]
    G --> H((Vulnerable Web Server))
    H -->|Normal Response| B
    
    D -.->|Socket.IO Emit| I[Real-Time Analytics Dashboard]
    G -.->|Socket.IO Emit| I
```
**Working Prototype Flow:**
1. A client initiates a web request to `localhost:5000`.
2. `rate_limiter.py` evaluates the IP.
3. `detector.py` merges the request and scans it.
4. `app.py` makes the final decision to forward the request to the upstream target (e.g., `localhost:5001`) or drop the packet entirely.
5. The `logger.py` stores the sequence in SQLite and beams it to the visual UI.

---

## 8. Analysis of the Feasibility of the Idea
This project is highly feasible. 
- Technical execution uses highly optimized and concurrent native Python libraries. 
- Machine learning models for text classification (like Logistic Regression and Naive Bayes) are very fast at inference, resolving the traditional bottleneck of ML-based cybersecurity. No costly GPUs are required.

## 9. Potential Challenges and Risks
1. **Latency Overhead**: Processing every HTTP request via an AI model might slow down normal web page loading speeds for safe users.
2. **False Positives**: The ML model might mistake a genuinely safe, long, or complex query string (like a code snippet posted on a forum) as an attack. 
3. **Scalability**: While SQLite works for a prototype, standard database locks might struggle under 10,000+ requests per second.

## 10. Strategies for Overcoming These Challenges
1. **Resolving Latency**: The ML model is kept strictly lightweight (TF-IDF with low token geometry) and is only invoked heavily if the rule-engine falls short.
2. **Resolving False Positives**: We enforce a **Confidence Threshold** (e.g., checking that the prediction probability of malware exceeds `>70%`) before triggering an outright block based purely on AI evaluation.
3. **Resolving Scalability**: Implementation of memory-bound sliding-window rate limiting ensures malicious flooding is dropped out of the pipeline immediately (Level-1 block) before reaching the database or AI compute.

---

## 11. Potential Impact on the Target Audience
Target Audience: Web Developers, IT Administrators, Network Engineers.
- Developers can secure legacy environments instantly without the massive cost of an enterprise WAF.
- They gain immediate visibility as to who is attacking their services and with what payloads, allowing them to patch code holes contextually.

## 12. Benefits of the Solution
- **Economic**: Nullifies the threat of massive financial breaches via SQL data dumps or Ransomware initial access footholds. 
- **Operational**: Because of the proxy nature, server uptime is maintained, and server administration is relieved from scanning server logs manually for anomalies.
- **Social**: Protects end-users passing their data (like passwords and credit cards) through the web application from having their telemetry intercepted or stolen via Cross-Site Scripting.

---

## 13. Details / Links of the reference and research work
1. **OWASP Top 10 Web Application Security Risks**: Baseline for determining target threat signatures (Injection & XSS). [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)
2. **Scikit-Learn Text Feature Extraction**: Research heavily leveraged TF-IDF mapping to classify payload string text into ML probability tokens. [https://scikit-learn.org/stable/modules/feature_extraction.html](https://scikit-learn.org/stable/modules/feature_extraction.html)
3. **WebSocket/Socket.IO Telemetry**: Applied architectural concepts from modern IoT systems to facilitate zero-latency logging.
