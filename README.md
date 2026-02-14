# 🔄 Automated Agenda Extractor & Legacy ETL Pipeline

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GTerrence/automated-agenda-extractor/blob/main/notebooks/church_agenda_etl.ipynb)

### 🚀 Executive Summary
This project is an **Automated ETL (Extract, Transform, Load) Pipeline** engineered to bridge the gap between a legacy ASP.NET infrastructure and modern data analysis workflows.

The target organization relied on a monolithic web portal (circa 2010s) with **no API access**, locking critical operational data inside unstructured HTML tables. This tool autonomously navigates the legacy pagination logic, extracts the data, normalizes it, and delivers a structured **Excel Dashboard** for administrative staff.

**Impact:** Reduced manual data entry time by **100%**.
**Deployment:** Google Colab (Serverless / Zero-Setup).

---

### 💡 Engineering Decision: Why Google Colab?
While a standard Python script or Docker container is typical for scraping, the end-users for this tool were **non-technical administrative staff**.

I chose **Google Colab** as the delivery mechanism to prioritize **User Experience (UX)**:
1.  **Zero-Environment Setup:** The client does not need to install Python, pip, or manage dependencies.
2.  **Auditability:** The notebook interface provides visual logs of the extraction process, giving the user confidence that the data is being processed correctly.
3.  **Cloud Execution:** Bypasses local firewall or IP restrictions often found on office networks.

---

### 🧠 Technical Challenges Solved

#### 1. The "ASP.NET ViewState" Hurdle
Legacy ASP.NET sites rely on a hidden `__VIEWSTATE` token to maintain state across postbacks. A standard `requests.get()` fails because it lacks this cryptographic token.
* **Solution:** The pipeline implements a session-aware crawler that extracts the `__VIEWSTATE` and `__EVENTVALIDATION` tokens from the initial DOM and injects them into subsequent pagination requests, mimicking a real browser session.

#### 2. Unstructured Data Normalization
The source HTML contained inconsistent date formats (e.g., "12th Jan" vs "Jan 12, 2024") and merged table cells.
* **Solution:** Integrated a **Pandas** transformation layer using `Regex` to standardize dates into ISO 8601 format and split merged cells into distinct database-ready rows.

---

### 🛠️ Tech Stack

* **Extraction:** `Python` (Requests / BeautifulSoup)
* **Transformation:** `Pandas` (DataFrames, Pivot Tables)
* **Delivery:** `Google Colab` (Jupyter Environment)
* **Output:** `.xlsx` (Excel) with auto-filters applied.

---

### 📖 Usage Instructions (For Admins)

1.  Click the **"Open in Colab"** badge at the top of this README.
2.  In the notebook, find the cell labeled **"User Configuration"**.
3.  Enter the Target URL (if changed) or leave as default.
4.  Go to **Runtime** > **Run all**.
5.  Wait for the process to finish (approx. 30 seconds).
6.  The `agenda_export.xlsx` file will automatically download to your machine.

---

### ⚠️ Privacy & Ethics Note
To respect the privacy and server load of the original organization:
1.  **Anonymization:** The specific target URL and sensitive headers have been replaced with environment variables/placeholders in this public repository.
2.  **Rate Limiting:** The scraper includes a polite delay (`time.sleep`) between requests to prevent overwhelming the legacy server.

---

### 👨‍💻 Author
**[Your Name]**
*Software Engineer | Specializing in Legacy Migration & Data Pipelines*
