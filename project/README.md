# HungerHeal app

The Streamlit app behind HungerHeal. Donors can post surplus food with a location and pickup deadline; recipients can find current offers on a map. It can run with sample data when Firebase is not configured.

## Run locally

Requires Python and Streamlit. From this directory:

```bash
pip install -r requirements.txt
streamlit run app.py
```

For persistent listings, configure Firebase in `.streamlit/secrets.toml`. Keep service-account credentials out of Git.

See the [repository README](../README.md) for the project overview and live demo.
