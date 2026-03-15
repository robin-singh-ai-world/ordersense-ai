# OrderSense AI

OrderSense AI is an AI-powered analytics assistant that analyzes e-commerce order data and answers business questions using natural language.
The system combines Python-based data analysis with a local Large Language Model (LLM) running through Ollama to generate insights from Amazon order datasets.

## Features

* Analyze e-commerce order datasets using Python and Pandas
* Ask business questions in natural language
* AI-powered insights using a local LLM
* Works fully locally using Ollama and Phi3
* Interactive analysis through Jupyter notebooks

## Architecture

Orders CSV
   ↓
Pandas Analytics
   ↓
Prompt Builder
   ↓
Ollama (Phi3)
   ↓
AI Insights

## Tech Stack

* Python
* Pandas
* Jupyter Notebook
* Ollama
* Phi3 LLM

## Project Structure

ordersense-ai
│
├── 01_orders_analysis.ipynb       # Data exploration and analysis
├── 02_ask_your_orders.ipynb      # AI assistant for querying order data
├── amazon_order_analytics.csv    # Sample order dataset
├── requirements.txt              # Project dependencies
├── images/                       # Screenshots and outputs
└── README.md

## Setup

1. Clone the repository

git clone https://github.com/robin-singh-ai-world/ordersense-ai.git

2. Install dependencies

pip install -r requirements.txt

3. Install and start Ollama

Pull the Phi3 model

ollama pull phi3

4. Launch the notebooks

jupyter notebook

Open:

01_orders_analysis.ipynb
02_ask_your_orders.ipynb

## Example Questions

* Which month generated the highest revenue?
* What are the top-selling products?
* How many orders were placed per month?

The AI assistant analyzes the dataset and generates insights using a local LLM.

## Future Improvements

* Add a web interface using Streamlit
* Support multiple datasets
* Add visualization dashboards
* Integrate RAG for document-based analytics

## Author

Robin Singh
