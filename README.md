# HungerHeal

A place for local food donors to share surplus food before it expires. Restaurants and shops post what is available; nearby shelters, NGOs, and neighbors can find offers on a map. [Open the app](https://healhunger.streamlit.app/).

## Features

- Map and location search for nearby food
- Pickup deadlines and food safety guidance
- Optional identity verification for trusted posts
- Sample data mode when Firebase is not configured

## Run locally

Requires Python and Streamlit.

```bash
cd project
pip install -r requirements.txt
streamlit run app.py
```

For persistent listings, configure Firebase credentials in Streamlit secrets. Never commit service-account keys. The live app is hosted on Streamlit.
