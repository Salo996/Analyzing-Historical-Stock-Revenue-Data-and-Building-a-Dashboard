# Analyzing Historical Stock Revenue Data and Building a Dashboard

This repository contains a comprehensive analysis of historical stock and revenue data for Tesla (TSLA) and GameStop (GME), featuring interactive visualizations and data extraction techniques.

## 📊 Project Overview

This project demonstrates:
- **Stock Data Extraction**: Using `yfinance` to extract historical stock prices
- **Web Scraping**: Extracting revenue data from HTML tables using BeautifulSoup
- **Data Visualization**: Creating interactive dashboards with Plotly
- **Financial Analysis**: Analyzing historical trends in stock prices and company revenues

## 🔧 Technologies Used

- **Python Libraries**:
  - `yfinance` - Stock data extraction
  - `pandas` - Data manipulation and analysis
  - `requests` & `beautifulsoup4` - Web scraping
  - `plotly` - Interactive visualizations
  - `lxml` - HTML/XML parsing

## 📈 Analysis Results

### Tesla (TSLA) Analysis
- **Stock Data**: Historical price data from 2010-2024
- **Revenue Data**: Quarterly revenue from 2009-2022
- **Visualization**: Combined stock price and revenue trends

![Tesla Analysis Preview](tesla_graph.png)

### GameStop (GME) Analysis
- **Stock Data**: Historical price data from 2002-2024
- **Revenue Data**: Quarterly revenue from 2005-2020
- **Visualization**: Combined stock price and revenue trends

![GameStop Analysis Preview](gamestop_graph.png)

## 🚀 Getting Started

### Prerequisites
```bash
pip install yfinance pandas requests beautifulsoup4 plotly lxml kaleido
```

### Running the Analysis
1. Clone this repository
2. Install required dependencies
3. Run the Jupyter notebook: `Final Assignment.ipynb`
4. Or execute the Python script: `python run_analysis.py`

## 📁 Repository Structure

```
├── Final Assignment.ipynb    # Main analysis notebook
├── tesla_graph.html         # Interactive Tesla dashboard
├── tesla_graph.png          # Tesla chart image
├── gamestop_graph.html      # Interactive GameStop dashboard
├── gamestop_graph.png       # GameStop chart image
├── run_analysis.py          # Python script version
└── README.md               # Project documentation
```

## 🎯 Key Features

1. **Question 1**: Tesla stock data extraction using yfinance
2. **Question 2**: Tesla revenue data web scraping
3. **Question 3**: GameStop stock data extraction
4. **Question 4**: GameStop revenue data web scraping
5. **Question 5**: Tesla stock and revenue dashboard
6. **Question 6**: GameStop stock and revenue dashboard

## 📊 Interactive Dashboards

The project generates interactive HTML dashboards that allow you to:
- Zoom into specific time periods
- Hover for detailed data points
- Compare stock prices with revenue trends
- Analyze historical performance patterns

## 🎨 Visualizations

Each dashboard contains:
- **Top Panel**: Historical share price trends
- **Bottom Panel**: Historical revenue trends
- **Interactive Controls**: Time range slider and zoom functionality
- **Data Period**: Filtered to show data up to June 2021 for consistency

## 💡 Key Insights

The analysis reveals interesting correlations between stock performance and revenue growth for both companies, providing valuable insights into:
- Market sentiment vs. financial performance
- Growth trajectories over different time periods
- Revenue impact on stock valuation

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements or additional analysis features.

## 📄 License

This project is open source and available under the MIT License.

---
*Generated as part of a data science portfolio project focusing on financial data analysis and visualization.*