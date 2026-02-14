# 🔄 Automated Agenda Extractor & Legacy ETL Pipeline

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GTerrence/automated-agenda-extractor/blob/main/notebooks/church_agenda_etl.ipynb)

### 🚀 Executive Summary
This project is an **Automated ETL (Extract, Transform, Load) Pipeline** engineered to bridge the gap between a legacy ASP.NET infrastructure and modern data analysis workflows.

The target organization relied on a monolithic web portal (circa 2010s) with **no API access**, locking critical operational data inside unstructured HTML tables. This tool autonomously navigates the legacy portal structure, extracts the data, normalizes it, and delivers a csv file that can be used in administrative staff's **Excel Dashboard** (which is not published here).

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

#### 1. The "ASP.NET Session & Token" Hurdle
Legacy ASP.NET sites rely on hidden tokens to maintain state and validate requests. A standard `requests.get()` fails because it lacks these cryptographic tokens.
* **Solution:** The pipeline implements a session-aware crawler that extracts the `__RequestVerificationToken`, `AppCaption`, and `Environment` variables from the initial DOM and injects them into the login request, mimicking a real browser session.

#### 2. Unstructured Data Normalization
The source HTML contained inconsistent date formats (e.g., "12th Mei" vs "12 May") and raw text with extra whitespace.
* **Solution:** Integrated a **Python** transformation layer to standardize localized date formats (translating Indonesian months to English) and clean whitespace from text fields for database-ready rows.

---

### 🛠️ Tech Stack

* **Extraction:** `Python` (Scrapy)
* **Delivery:** `Google Colab` (Jupyter Environment)
* **Output:** `.csv`

---

### 📖 Usage Instructions (For Admins)

1.  Click the **"Open in Colab"** badge at the top of this README.
2.  Go to **Runtime** > **Run all**.
3.  **Enter Credentials:** When prompted, enter your Email, Password, and the target Domain URL.
4.  Wait for the process to finish (approx. 30 seconds).
5.  The `SAPA_{datetime}.csv` file will automatically download to your machine.

---

### ⚠️ Privacy & Ethics Note
To respect the privacy and server load of the original organization:
1.  **Anonymization:** The specific target URL and sensitive headers have been replaced with variable input in this public repository.
2.  **Rate Limiting:** The scraper includes a polite delay (`DOWNLOAD_DELAY`) between requests to prevent overwhelming the legacy server.
