# Background Job Alert Scraper

A lightweight backend automation tool that runs as a background task on your PC. It features a minimal graphical interface upon login to configure your job search preferences, aggregates job openings from multiple official APIs, tracks their origin, and sends curated summaries directly to your email inbox.

---

## Key Features

* **Startup Configuration UI:** Launches a quick, user-friendly interface at login to easily adjust your preferences.
* **Smart Filtering:** Filter offers by **location**, **keywords**, **distance radius (km)**, and more.
* **Multi-Source Aggregation:** Pulls data from major job boards simultaneously while tracking the exact origin site for each listing.
* **Background Worker:** Runs seamlessly in the background without consuming high system resources.
* **Automated Email Reports:** Delivers clean, formatted emails containing job details and direct application links at your chosen frequency (daily, weekly, etc.).

---

## Integrated APIs

This project aggregates data from the following platforms:

* **[France Travail API](https://francetravail.io/produits-partages/catalogue/offres-emploi)** – The official French national employment service API.
* **[Adzuna API](https://developer.adzuna.com/)** – A robust job search engine aggregator with global and local coverage.
* **[Jooble API](https://help.jooble.org/fr/support/search?term=API)** – An international job search engine API providing indexed listings.

---

## Configuration & Environment Variables

To run this application, you need to acquire API credentials from the platforms listed above. Create a `.env` file in the root directory of the project and populate it with your keys:

```env
# Email Configuration
SMTP_HOST=smtp.example.com
SMTP_PORT=587
EMAIL_USER=your-email@example.com
EMAIL_PASS=your-secure-email-password

# France Travail API Credentials (OAuth 2.0)
FRANCE_TRAVAIL_CLIENT_ID=your_client_id
FRANCE_TRAVAIL_CLIENT_SECRET=your_client_secret

# Adzuna API Credentials
ADZUNA_APP_ID=your_adzuna_app_id
ADZUNA_APP_KEY=your_adzuna_app_key

# Jooble API Credentials
JOOBLE_API_KEY=your_jooble_api_key

``````

## How It Works

1. **User Login & Preferences:** When you log into your computer, a small configuration window pops up. You set your desired location, maximum distance radius, sending frequency, and keywords.
    
2. **Background Automation:** Once saved, the UI closes, and the script slips into the background, sleeping until the next scheduled interval.
    
3. **Fetching & De-duplication:** The script queries France Travail, Adzuna, and Jooble simultaneously, combining the results and filtering out duplicates.
    
4. **Email Dispatch:** A compiled list of new matching job offers—labeled with their original source site—is generated and emailed to you automatically.
    

## Installation & Setup

### Local Deployment

1. Clone the repository:
```
   git clone [https://github.com/AyuDL/JobHunter.git](https://github.com/AyuDL/JobHunter.git)
   cd JobHunter
```

2. Install the required dependencies from the `requirements.txt` file:

```
   pip install -r requirements.txt
```

3. Set up your `.env` file using the configuration template above.
    
4. Run the application launch script.

## Running with Docker

This application can be containerized using Docker to run the background worker in an isolated environment.

### 1. Build the Docker Image

Navigate to the project root. If your Dockerfile uses a custom name, specify it using the `-f` flag:

Bash

```
docker build -f <YOUR_DOCKERFILE_NAME> -t job-alert-scraper .
```

### 2. Run the Container

To ensure the background script reads your preferences dynamically, mount your `.env` or configuration file as a volume:

```
docker run -d \
  --name job-scraper-worker \
  -v $(pwd)/.env:/app/.env \
  job-alert-scraper
```
