This Python script is a simple web scraper designed as a test to extract product information from REI's camping and hiking deals pages. It fetches data like product names, item numbers, prices, and ratings from individual product pages and stores the results in CSV or JSON formats.

Uses httpx to fetch HTML content from REI product pages with custom headers.
Uses selectolax for efficient HTML parsing to extract product details.
Extracts product name, item number, price, and rating for each product
Supports exporting the scraped data to both CSV and JSON formats
Export the scraped data to either products.csv or products.json

Requirements:

httpx for making asynchronous HTTP requests.

selectolax for fast HTML parsing.
