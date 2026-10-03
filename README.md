<div align="center">

# HungerHeal

**Help surplus food reach people nearby before it goes to waste.**

[Open HungerHeal](https://healhunger.streamlit.app/)

</div>

Restaurants, bakeries, and grocery stores can post available food with its location, quantity, and pickup deadline. NGOs, shelters, and neighbors can find nearby offers on a live map. Expired listings are removed automatically.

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
