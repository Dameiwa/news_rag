📰 News Semantic Search System

A semantic search and automatic summarization tool for news articles, built with OpenAI Embeddings, FAISS, and Streamlit.

📋 Project Overview

This project is developed for the Semantic Search Applications course. It allows users to search for news articles using natural language queries and generates aggregated summaries of the top results using LLMs.

Tech Stack:

Frontend: Streamlit

Backend/Data: Python, Pandas

Vectorization: OpenAI text-embedding-ada-002

Vector Database: FAISS (Facebook AI Similarity Search)

Summarization: Hugging Face Transformers (BART/T5)

🏗️ Project Structure

The repository is organized as follows:

project_root/
├── app.py                  # Main Streamlit application entry point
├── data_loader.py          # Script for loading and cleaning the raw dataset
├── embedding.py            # Script for generating embeddings and building the FAISS index
├── search.py               # Logic for performing semantic search using FAISS
├── summarizer.py           # Logic for summarizing news articles using Transformers
├── Architecture.md         # Detailed technical architecture documentation
├── requirements.txt        # List of Python dependencies
├── .env                    # [Manual Create] API Key configuration file
└── data/
    ├── raw/                # [Manual Download] Folder for raw Kaggle JSON/CSV data
    └── processed/          # [Generated] Folder for FAISS index and metadata


🚀 Getting Started

1. Clone the Repository

git clone (https://github.com/Dameiwa/news_rag.git)
cd project_root


2. Install Dependencies

Ensure you have Python 3.8+ installed.

pip install -r requirements.txt


3. Configure API Key (Crucial)

This project uses OpenAI for generating embeddings. For security, the API Key is not included in the repository.

Create a file named .env in the root directory (same level as app.py).

Add your OpenAI API Key to the file:

OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


📂 Data Preparation Guide (Read Carefully!)

⚠️ NOTE: Due to file size limits and licensing, the raw dataset is NOT included in this Git repository.

Please follow these steps to set up the data manually:

Download Data:

Visit the Kaggle dataset: News Category Dataset

Download the archive and unzip it.

Place Data:

Move the downloaded JSON or CSV file into the data/raw/ folder.

The expected path should be: data/raw/News_Category_Dataset_v3.json

Initialize Index:

Once the data is placed, run the embedding script to generate the vector index (this may take a few minutes):

python embedding.py


Success Check: You should see new files (.faiss and .pkl) appear in the data/processed/ folder.

🖥️ Running the Application

After the environment is set up and the index is generated, launch the web interface:

streamlit run app.py


The application will open automatically in your browser at http://localhost:8501.

