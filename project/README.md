# HungerHeal

HungerHeal connects local food donors with NGOs, shelters, and neighbors. Donors list surplus food with a location, quantity, and expiry time; recipients find active offers on a map.

The app includes location search, food-safety guidance, and automatic expiry. When Firebase is not configured, it runs with sample data in memory.

## Run locally

Requires Python and Streamlit. From this directory:

```bash
pip install -r requirements.txt
streamlit run app.py
```

For persistent listings, configure Firebase in `.streamlit/secrets.toml`. Keep service-account credentials out of Git.

See the [repository README](../README.md) for the project overview and live demo.
