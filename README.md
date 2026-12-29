# AgroCare — AI Crop Disease Detection & Farmer Advisory

**AgroCare** is an AI-powered agricultural web application built for the **EWU Robofest Hackathon** to help farmers in Bangladesh quickly identify crop diseases from leaf photos and receive clear, localized treatment guidance.

---

## What It Does

1. **Crop Disease Classification (Computer Vision):** Farmers upload a photo of an affected crop leaf (corn, potato, or tomato). The Flask backend sends the image to a trained **Azure Custom Vision** classification model and selects the highest-confidence disease prediction.
2. **Actionable Farmer Advisory (Generative AI):** The predicted disease is passed to **Google Gemini (`gemini-1.5-flash`)** prompted as an agricultural specialist for Bangladesh, returning concise, practical steps farmers can follow to protect their crops.
3. **Location & Weather Scaffolding:** Integrates IP geolocation (`ipify` + `GeoAPI`) and OpenWeather configuration to support seasonal crop and weather-aware recommendations.

---

## Architecture

```text
Farmer Browser (HTML / CSS / JS)
       │  Image Upload (POST /)
       ▼
Flask Backend (app.py)
  ├──► Azure Custom Vision API   ──► Disease Classification (Top Probability Tag)
  ├──► Google Gemini 1.5 Flash   ──► Simple, Localized Treatment Steps (Bangladesh Context)
  └──► Geolocation / Weather API ──► Regional Context
```

---

## Tech Stack

- **Backend:** Python, Flask, Werkzeug, `python-dotenv`
- **Computer Vision:** Azure Cognitive Services Custom Vision SDK
- **Generative AI:** Google Generative AI (`gemini-1.5-flash`)
- **Frontend:** HTML5, CSS3, JavaScript

---

## Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Hasanul-Banna-Himel/AgroCare.git
   cd AgroCare
   ```

2. **Create a virtual environment and install dependencies**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Configure environment variables** (create a `.env` file in the root directory):
   ```env
   Prediction_KEY=your_azure_custom_vision_prediction_key
   Prediction_ENDPOINT=your_azure_custom_vision_endpoint
   Project_ID=your_azure_project_id
   Iteration_name=your_published_iteration_name
   Gemini_API_KEY=your_google_gemini_api_key
   OpenWeather_API_KEY=your_openweather_api_key
   GeoAPI_API_KEY=your_geoapi_key
   ```

4. **Run the Flask server**
   ```bash
   python app.py
   ```

---

## Hackathon Prototype Notes & Future Improvements

- Wire `get_prediction()` directly to each newly uploaded image path instead of the demo `uploads/test.JPG` path.
- Complete the `get_weather()` endpoint to combine live regional forecasts with Gemini seasonal crop recommendations.
- Add a Bangla (`বাংলা`) response toggle for broader accessibility among local farmers.
- Deduplicate `requirements.txt` and add sample prediction screenshots.

---

## Event

Built for **EWU Robofest Hackathon**.