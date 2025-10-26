# 🪶 Windows Log File Analyzer for Intrusion Detection

This project analyzes **Windows Security Event Logs** to detect suspicious activities such as failed login attempts and privilege escalations.  
It uses **Python**, **pandas**, and **matplotlib** to automate log inspection and visualize threat patterns.

---

## 🚀 Features
- Detects:
  - Brute-force login attempts (Event ID 4625)
  - Successful logons (Event ID 4624)
  - Privilege escalation (Event ID 4672)
- Extracts IP addresses and usernames using Regex.
- Visualizes logon trends using matplotlib.
- Exports an **Incident Report (CSV)** of suspicious IPs/users.

---

## 🧰 Tools Used
- **Python 3**
- **pandas**
- **matplotlib**
- **regex**
- **Google Colab / Jupyter Notebook**

---

## 📂 How to Run
1. Open the notebook (`analyzer.ipynb`) in **Google Colab** or **Jupyter Notebook**.
2. Upload your `SecurityLogs.csv` file.
3. Run all cells.
4. Check for:
   - Visual plots for logon activities.
   - Generated `Incident_Report.csv` file.

---

## 📄 Project Report
A detailed 2-page project summary is provided in `report.pdf`.

---

**Yalala Hemanth Kumar (Partha)**  
B.Tech Cyber Security | Malla Reddy Engineering College & Management Sciences  
[LinkedIn](https://www.linkedin.com/in/hemanth814241)

---
