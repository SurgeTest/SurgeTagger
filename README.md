
# Bench Tagger (Streamlit)

A super-simple live tagging app for assistant coaches and video staff.

## Features
- Add your own tag buttons on the fly
- Two-click logging: pick a tag, then pick the Result
- Results supported: Made 2, Missed 2, Made 3, Missed 3, Foul, Miss
- Live bar chart of results and a table of all entries
- Export to CSV

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy to Streamlit Cloud
1. Create a new public GitHub repo and add `app.py` and `requirements.txt`.
2. Go to Streamlit Community Cloud and create a new app pointing to your repo.
3. Set the main file to `app.py` and deploy.
