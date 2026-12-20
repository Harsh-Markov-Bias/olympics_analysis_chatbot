# 🏅 Olympics Data Analysis & Chatbot

An interactive analysis of 120 years of Summer Olympics data, with a dashboard of charts and a Dialogflow chatbot that answers questions in plain English, such as *"How many gold medals did India win in 2008?"* or *"Who is India's best hockey player?"*

## Dataset

[120 years of Olympic history](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results) (Kaggle): 271K athlete-event records. After filtering to the Summer Games, this covers 28 editions, 205 nations, 52 sports, 651 events and 116K athletes.

## Features

- **Medal tally** by year and country, with overall stats
- **Overall analysis**: nations and events over time, events heatmap, men vs women participation
- **Country-wise analysis**: medal tally over the years, sport-by-year heatmap, top 10 athletes
- **Athlete analysis**: age distribution of medallists (overall and by sport), height vs weight of medallists
- **Chatbot** (Dialogflow): answers medal-count and top-athlete questions through a webhook, and keeps context across follow-up questions

## Architecture

```
Browser (HTML/CSS/JS + Plotly, Dialogflow Messenger)
        │
        ▼
Node.js / Express  ── serves the frontend, proxies /api/* calls
        │
        ▼
Python / Flask API ── pandas analysis over the dataset
        ▲
        └── Dialogflow webhook  (/webhook/dialogflow)
```

## Tech stack

Python · pandas · NumPy · Flask · Node.js · Express · Plotly.js · Dialogflow · HTML/CSS/JavaScript

## Project structure

```
olympics_analysis_chatbot/
├── backend/
│   ├── python/
│   │   ├── api.py                  # Flask REST API + Dialogflow webhook
│   │   ├── helper.py               # analysis functions for the dashboard
│   │   ├── chatbot_helper.py       # queries used by the chatbot
│   │   ├── chatbot_fulfillment.py  # Dialogflow intent handlers
│   │   ├── preprocessor.py         # filtering and merging the raw data
│   │   ├── data/                   # athlete_events.csv, noc_regions.csv
│   │   └── notebook/olympics_EDA.ipynb
│   └── nodejs/app.js               # Express server
├── frontend/                       # index.html, script.js, style.css
├── requirements.txt
└── package.json
```

## Run locally

Requires Python 3.10+ and Node.js 18+.

```bash
git clone https://github.com/Harsh-Markov-Bias/olympics_analysis_chatbot.git
cd olympics_analysis_chatbot

# 1. Python API (port 5001)
pip install -r requirements.txt
python backend/python/api.py

# 2. Node server (port 3000), in a second terminal
npm install
echo "PYTHON_BACKEND_URL=http://localhost:5001" > .env
node backend/nodejs/app.js
```

Open http://localhost:3000.

The chatbot needs a Dialogflow agent whose fulfillment webhook points at `/webhook/dialogflow`. For local testing, expose the Flask API with a tunnel such as ngrok.
