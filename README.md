# Data Collection - Web Scraping and Data Extraction

## Overview

This project demonstrates web scraping techniques for e-commerce data collection, featuring an interactive Streamlit application for visualizing and analyzing scraped data from various online retail sources.

## Objectives

- Scrape product data from e-commerce websites
- Handle dynamic web content and pagination
- Store scraped data in structured formats (CSV)
- Build interactive data visualization dashboard
- Implement ethical web scraping practices

## Datasets Collected

Located in /data/ directory:

- chaussure_enfant.csv - Children's shoes data
- chaussure_homme.csv - Men's shoes data
- vetement_enfants.csv - Children's clothing data
- vetement_hommes.csv - Men's clothing data
- nigerian_banking_data.csv - Financial dataset (supplementary)

Total Records: 1000+ products across multiple categories

## Technologies Used

- Python 3.8+
- BeautifulSoup4 (HTML parsing)
- Requests (HTTP requests)
- Selenium (Dynamic content handling)
- Pandas (Data processing)
- Streamlit (Interactive dashboard)
- Plotly (Advanced visualizations)

## Project Structure

```
.
├── my_data_app.py                    # Streamlit dashboard application
├── requirements.txt                  # Python dependencies
├── LICENSE                           # Project license
├── data/                             # Scraped datasets
│   ├── chaussure_enfant.csv
│   ├── chaussure_homme.csv
│   ├── vetement_enfants.csv
│   └── vetement_hommes.csv
├── nigerian_banking_data.csv         # Additional dataset
└── README.md
```

## Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

Requirements include:
- streamlit
- pandas
- plotly
- beautifulsoup4
- requests
- selenium

### Running the Streamlit App

```bash
streamlit run my_data_app.py
```

The app will open in your browser at http://localhost:8501

## Web Scraping Pipeline

### 1. Target Identification
- Identify e-commerce websites
- Analyze HTML structure
- Plan data extraction strategy

### 2. Data Extraction
- Send HTTP requests
- Parse HTML with BeautifulSoup
- Extract product information (name, price, category)
- Handle pagination

### 3. Data Storage
- Clean extracted data
- Validate data quality
- Save to CSV format
- Organize by category

### 4. Visualization (Streamlit)
- Load datasets
- Create interactive charts
- Filter and analyze data
- Export results

## Streamlit Dashboard Features

- Multi-dataset support - Load and switch between datasets
- Interactive filtering - Filter by price, category, brand
- Visualizations - Price distributions, category breakdowns
- Data tables - Sortable and searchable product listings
- Export functionality - Download filtered results

## Data Fields Collected

- Product Name: Item title
- Price: Product price
- Category: Product category
- Brand: Manufacturer
- Availability: Stock status

## Ethical Considerations

- Respecting robots.txt files
- Implementing rate limiting (delays between requests)
- Not overloading servers
- Using data for educational purposes only
- Citing data sources

## Documentation

- Main application: my_data_app.py
- Dependencies: requirements.txt

## Learning Outcomes

- Web scraping fundamentals (BeautifulSoup, Requests)
- Handling dynamic content with Selenium
- Data cleaning and validation
- Building interactive dashboards with Streamlit
- Ethical web scraping practices

## License

See LICENSE file for details.
