# Medconnect-rag

## Project Objective
An AI-powered RAG platform enabling doctors across different hospitals to seamlessly discover specialist peers and collaborate professionally using **natural language search.**

## Project Overview
A **Streamlit-based web application** that allows users to search for doctor profiles from Manipal Hospitals and CDSIMER. The app leverages modern NLP toolkits (LangChain, HuggingFace, FAISS) and Retrieval-Augmented Generation (RAG) to deliver relevant results for medical professional queries.

## Features

- **Search by department, designation, expertise, or location**
- **Hybrid search:** Combines semantic vector search with retrieval-augmented answers
- **Natural language queries:** Supports complex queries like `"all doctors in pediatrics"` or `"cardiologist in Jayanagar"`
- **Detailed profile cards:** Displays name, designation, department, qualification, expertise, institution, location, KMC registration, and source URL

## Tech Stack

- **Language & UI:** Python (Pandas, Streamlit)
- **Orchestration:** LangChain for the LLM-driven RAG pipeline
- **Embeddings:** HuggingFace `sentence-transformers`
- **Vector Store:** FAISS for fast, scalable vector search
- **Local LLM:** Ollama running `deepseek-r1:1.5b`

## Setup Instructions

1. **Clone this repository:**
   ```bash
   git clone https://github.com/AMR9871/Medconnect-rag.git
   cd Medconnect-rag
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start the Ollama server and pull the model:**
   Ensure Ollama is running at `http://localhost:11434` and download the required model:
   ```bash
   ollama pull deepseek-r1:1.5b
   ```

4. **Run the Streamlit app:**
   ```bash
   streamlit run main.py
   ```

## Usage

- Open the web UI via the local URL displayed in your terminal (typically `http://localhost:8501`).
- Enter queries such as:
  - `"all doctors in pediatrics"`
  - `"endocrinologist in Bangalore"`
  - `"professor of surgery"`

## Notes

- Large data or model files are excluded from Git tracking due to repository size constraints.
- Some features (such as FAISS index export) require sufficient disk space.
- Ollama and the specified model must be running locally before launching the application.

## License

This project is licensed under the MIT License.
