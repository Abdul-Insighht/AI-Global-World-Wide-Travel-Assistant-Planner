# AI Global Travel Assistant & Itinerary Planner

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Plotly%20%2B%20Gemini-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Interactive AI travel planning web application built with **Streamlit**, **Google Gemini**, and **Plotly** that generates structured multi-day itineraries, destination insights, and interactive budget visualizations.

## Key Features
- **Structured Itinerary Generation**: Captures destination, dates, budget, and travel style to build tailored day-by-day plans.
- **Interactive Plotly Charts**: Visualizes cost and activity breakdowns alongside recommendations.

## Project Structure
```
AI-Global-World-Wide-Travel-Assistant-Planner/
├── main.py            # Streamlit UI & Gemini itinerary generation
├── components.py      # Modular Streamlit & Plotly UI components
├── config.py          # App configuration
├── utils.py           # Formatting & helper utilities
├── run.py             # Automated launcher
└── requirements.txt
```

## Tech Stack
Python · Streamlit · Google Generative AI · Plotly · Pandas · `python-dotenv`

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/AI-Global-World-Wide-Travel-Assistant-Planner.git
cd AI-Global-World-Wide-Travel-Assistant-Planner
pip install -r requirements.txt
# Set GEMINI_API_KEY in a local .env file
streamlit run main.py
```

## Security Note
- A `.env` file with 4 non-empty lines is currently committed in this repository; rotate any exposed API key and remove `.env` from Git tracking.

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
