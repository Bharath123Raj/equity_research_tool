
📈 Equity Research Tool – News Research Assistant

The Equity Research Tool is a user-friendly AI-powered news research application designed for effortless financial information retrieval. Users can provide news article URLs and ask questions to receive intelligent insights related to the stock market and finance domain.

This project leverages LangChain, OpenAI embeddings, and FAISS to enable fast semantic search over financial news articles, all wrapped inside an interactive Streamlit web interface.

🚀 Features

Load article URLs or upload text files containing URLs

Fetch and process article content using LangChain’s UnstructuredURLLoader

Split text and generate embedding vectors using OpenAI embeddings

Store and index embeddings using FAISS for lightning-fast similarity search

Ask natural language questions and receive AI-generated answers

Display source URLs along with answers for transparency

Persist FAISS index locally for future reuse

🛠️ Tech Stack

Python

Streamlit

LangChain

OpenAI Embeddings

FAISS

Pickle
Steps inside the app:

Enter news article URLs in the sidebar

Click “Process URLs”

The system will:

Load article content

Split text into chunks

Generate embeddings

Index them using FAISS

The FAISS index is saved locally in pickle format

Ask any question related to those articles and get AI-powered answers with sources

📰 Sample Articles Used in Tutorial

https://www.moneycontrol.com/news/business/tata-motors-mahindra-gain-certificates-for-production-linked-payouts-11281691.html

https://www.moneycontrol.com/news/business/tata-motors-launches-punch-icng-price-starts-at-rs-7-1-lakh-11098751.html

https://www.moneycontrol.com/news/business/stocks/buy-tata-motors-target-of-rs-743-kr-choksey-11080811.html

📁 Project Structure
├── main.py                   # Main Streamlit application
├── requirements.txt         # Python dependencies
├── faiss_store_openai.pkl   # Saved FAISS index
├── .env                     # OpenAI API key (not committed)
└── README.md

✅ How It Works (High Level)

URLs are loaded using LangChain

Content is split into chunks

OpenAI embeddings convert text into vectors

FAISS indexes vectors for semantic search

User questions are matched against vectors

ChatGPT generates answers with source links
