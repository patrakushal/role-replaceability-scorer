# role-replaceability-scorer
# Role Replaceability Scoring System

A tool that scores how replaceable a job role is by automation — 
using LLM-based skill extraction and weighted scoring across task 
complexity and AI exposure metrics.

## What it does
- Accepts a job title and description as input
- Uses an LLM pipeline (prompt engineering) to extract structured 
  role attributes from unstructured text
- Returns a replaceability score with breakdown by skill category
- REST API backend (FastAPI) + frontend interface for non-technical users

## Tech Stack
- **Backend:** Python, FastAPI, REST APIs
- **AI/LLM:** LangChain, Prompt Engineering, Foundation Models
- **Frontend:** React
- **Data:** JSON, Pandas

## How it works
1. User submits job title + description via API or UI
2. LLM extracts: task types, skill requirements, automation exposure level
3. Weighted scoring model computes replaceability score (0–100)
4. API returns structured JSON with score + per-category breakdown

## Setup
```bash
pip install fastapi langchain uvicorn
uvicorn main:app --reload
