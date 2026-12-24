# 🌾 Pune District Drought Monitoring and Advisory

A Marathi, Hindi and English web app that shows monsoon drought conditions and crop advice for talukas and villages in Pune district.

> Student project. This is not an official government advisory.

## Features
- **Taluka view:** 14 talukas, 2001–2026
- **Village view:** 634 villages, each compared with its own record, plus a list of villages to watch
- **Farmer-friendly screen:** field pictures, plain words and seasonal advice
- **Voice and sharing:** listen to the advice or send it on WhatsApp
- **Help contacts:** tap-to-call agriculture numbers
- **Risk outlook:** historical drought frequency for 2027–2030 (not a forecast)

## Tech stack
Python, Streamlit, pandas, scikit-learn, Plotly, gTTS, Google Earth Engine

## Run locally
```bash
git clone https://github.com/<your-username>/pune-drought-advisory.git
cd pune-drought-advisory
pip install -r requirements.txt
streamlit run app.py
```

## Project structure
| File | Purpose |
|---|---|
| `app.py` | Main app |
| `farmer_view.py` | Picture-based advisory |
| `charts_view.py` | Gauge and comparison charts |
| `drought_level.py` | Drought level rules |
| `rabi.py` | Rabi season tips |
| `voice.py` | Audio readout |
| `contacts.py`, `taluka_officers.csv` | Helpline numbers |
| `ui_text.py`, `lang_mr_hi.py` | Translations |
| `drought_model.joblib` | Trained classifier |

## How drought levels are decided
**Taluka:** a random forest and gradient boosting classifier. The level is raised to Moderate at a 10% monsoon rainfall deficit and High at 25%.

**Village:** fixed rules against the village's 2001–2026 average.

| Level | Rule |
|---|---|
| High | Rainfall 25% or more below average |
| Moderate | Rainfall 10% or more below |
| Dry soil watch | Soil moisture z-score of -0.85 or lower |
| Low | None of the above |

## Data
- **Taluka:** rainfall, soil moisture and NDVI, 2001–2026
- **Village (June–September):** CHIRPS rainfall, MODIS NDVI and ERA5-Land soil moisture, through Google Earth Engine
- **Village names:** Local Government Directory (LGD)

## Limitations
- Shows past monsoon conditions, not today's weather, and does not predict drought.
- Levels are not yet validated against government drought declarations.
- The classifier learns labels derived from similar inputs, so its test accuracy does not measure real-world skill.
- Rainfall (about 5.5 km) and soil moisture (about 11 km) data are too coarse to separate neighbouring villages.
- 1,318 villages have no data, and some village coordinates may be wrong.
- Crop advice has not been reviewed by an agriculture expert.

## Next steps
- Validate against drought declarations
- Add a village map
- Test seasonal forecasting with ocean and El Niño data

## Author
Jay
