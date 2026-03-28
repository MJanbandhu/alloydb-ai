# AI Agent for Natural Language to SQL using AlloyDB and Gemini

## Overview

This project is an AI-powered application that converts natural language queries into SQL queries using a Large Language Model (Gemini) and executes them on an AlloyDB database. The application is deployed on Google Cloud Run and exposes a REST API for interaction.

---

## Problem Statement

The goal of this project is to build an AI agent that:

- Accepts user input in natural language  
- Converts the query into SQL using an LLM  
- Executes the generated SQL on AlloyDB  
- Returns structured results via a REST API  

---

## Architecture

User → Cloud Run API → Gemini LLM → SQL Query → AlloyDB → Response

---

## Tech Stack

- Python  
- Flask  
- Google Gemini (Generative AI)  
- AlloyDB (PostgreSQL-compatible database)  
- Google Cloud Run  
- Docker  
- Gunicorn  

---

## Features

- Natural Language to SQL conversion using LLM  
- REST API for querying data  
- Integration with AlloyDB  
- Cloud-native deployment on Cloud Run  
- Secure configuration using environment variables  

---

## Project Structure

alloydb-nl-sql-app/
│
├── app/
│   ├── app.py        # Flask API
│   ├── db.py         # Database connection
│   ├── llm.py        # LLM-based SQL generation
│
├── Dockerfile
├── requirements.txt
├── README.md

---

## API Endpoint

### POST `/query`

**Request:**
{
  "query": "Show data science jobs in Pune"
}

**Response:**
{
  "input": "Show data science jobs in Pune",
  "sql": "SELECT * FROM jobs WHERE location = 'Pune' AND title ILIKE '%data science%';",
  "results": []
}

---

## Environment Variables

DB_HOST=  
DB_NAME=  
DB_USER=  
DB_PASSWORD=  
GOOGLE_API_KEY=  

---

## Local Setup

1. Clone the repository  
git clone https://github.com/<your-username>/alloydb-nl-sql-agent.git  
cd alloydb-nl-sql-agent  

2. Create a virtual environment  
python -m venv venv  
source venv/bin/activate  

3. Install dependencies  
pip install -r requirements.txt  

4. Run the application  
python app/app.py  

---

## Deployment (Cloud Run)

- Containerized using Docker  
- Deployed on Google Cloud Run  
- Uses VPC Connector for AlloyDB connectivity  
- Environment variables configured for runtime secrets  

---

## Key Learnings

- Integration of LLMs with structured databases  
- Building AI agents for query automation  
- Cloud-native application deployment using Cloud Run  
- Secure handling of credentials and environment variables  
- Working with AlloyDB and private networking  

---

## Future Improvements

- Add authentication and authorization  
- Support multiple databases  
- Improve SQL validation and safety checks  
- Build a frontend UI  
- Implement caching for frequently asked queries  
- Add query explanation / reasoning feature  

---

## Author

Mohit Janbandhu