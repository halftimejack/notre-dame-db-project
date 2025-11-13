# Database Concepts: Flight Delay Predictor (Fall 2024)

This was a 4-person team project for my Database Concepts class at the University of Notre Dame.

The application ingests, cleans, and analyzes a 3-million-entry flight dataset to predict flight delays for users. The project involved data cleaning, schema design, a live data pipeline, and a Flask-based web front-end.

*(Note: The project is no longer runnable as the university SQL server it was tied to has since been reset for future classes.)*

---

### Tech Stack
* **Backend:** Python, Flask
* **Database:** MySQL
* **Data Pipeline:** Python, `cron`, OpenSky Network API, flightstats.com

---

### My Role & Contributions
As a **member of the backend and data team**, my specific contributions were:

* **Database Design:** I designed the complete relational schema for our **MySQL** database.
* **Data Cleaning:** I was co-responsible for cleaning and normalizing the initial 3-million-entry Kaggle dataset.
* **Data Ingestion Pipeline:** I finalized the live data scraper and **automated it with a cronjob**, correctly configuring the virtual environment path to run the Python scripts daily.
* **Backend API Layer:** I wrote the Python functions in `official_query.py` that served as the interface between the Flask server and the MySQL database, handling all data query logic.
* **Advanced SQL:** I co-developed the prediction-optimization query that used **SQL window functions (`ROW_NUMBER()`, `OVER()`)** to filter the outer 20% of data, which dramatically improved prediction accuracy.

---

### Team
* **Jack Blake**
* Chris Fakhimi
* Obioha Onwuanibe
* Alex Schumann
