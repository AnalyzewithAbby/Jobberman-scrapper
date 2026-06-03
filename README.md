# Jobberman Job Listings Scraper

## Project Overview

This project is a web scraper built with Python that extracts job listing information from the Jobberman website. The scraper collects key details from available job postings and stores them in a structured Pandas DataFrame for further analysis.

The project demonstrates the use of web scraping techniques, HTML parsing, data extraction, data cleaning, and data organization using Python libraries such as Requests, BeautifulSoup, and Pandas.

## Features

* Scrapes job listings from Jobberman.
* Extracts:

  * Job Title
  * Company Name
  * Location
  * Job Type
  * Salary Information
  * Posting Time
  * Job Requirements
* Stores scraped data in a Pandas DataFrame.
* Provides a structured dataset ready for analysis and visualization.

## Technologies Used

* Python
* Requests
* BeautifulSoup4
* Pandas

## Installation

1. Clone this repository:

```bash
git clone https://github.com/yourusername/jobberman-scraper.git
```

2. Navigate to the project directory:

```bash
cd jobberman-scraper
```

3. Install the required packages:

```bash
pip install requests beautifulsoup4 pandas
```

## Usage

Import and run the scraper function:

```python
df = scrape_jobberman()
```

Display the first few records:

```python
df.head()
```

## Sample Output

| Title            | Company     | Location | Job Type  | Salary              |
| ---------------- | ----------- | -------- | --------- | ------------------- |
| Data Analyst     | ABC Company | Lagos    | Full Time | ₦300,000 - ₦500,000 |
| Business Analyst | XYZ Company | Abuja    | Contract  | Negotiable          |

## Project Structure

```text
jobberman-scraper/
│
├── scraper.py
├── README.md
└── requirements.txt
```

## Learning Outcomes

Through this project, I gained hands-on experience in:

* Web scraping with BeautifulSoup
* Sending HTTP requests using Requests
* Parsing HTML documents
* Extracting and cleaning text data
* Working with lists and dictionaries
* Creating and managing Pandas DataFrames
* Documenting Python projects using GitHub README files

## Disclaimer

This project is intended for educational and portfolio purposes only. Website structures may change over time, which may require updates to the scraping logic.
