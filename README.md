# BlazeFix - Forest Fire Prediction System  

## 🌲🔥 Project Overview  
**BlazeFix** is an AI-powered forest fire prediction system designed to provide early warnings and risk mitigation by analyzing real-time environmental data, satellite imagery, and historical fire patterns. The system helps authorities and communities take preventive measures to minimize environmental and economic damage caused by wildfires.  

### 🎯 **Objective**  
To develop a predictive model that identifies fire-prone zones, forecasts fire spread, and reduces false alarms using weather conditions, vegetation dryness, and geospatial data.  

### 🛠 **Technical Problem Solved**  
- Enhances wildfire prevention through AI-driven risk assessment.  
- Integrates multiple data sources for accurate predictions.  
- Provides real-time monitoring and alerts.  

---

## 📌 **Features**  
✅ **Fire Risk Prediction** – Uses weather and environmental data to assess fire risk.  
✅ **Real-time Monitoring** – Fetches live weather and geolocation data.  
✅ **Interactive Map** – Visualizes fire-prone zones using geocoding.  
✅ **Early Warning System** – Alerts users about high-risk areas.  

---

## 🛠 **Tech Stack**  
- **Frontend**: HTML, CSS, JavaScript  
- **APIs Used**:  
  - [WeatherAPI](https://www.weatherapi.com/) – Fetches real-time weather data.  
  - [OpenCage Geocoding API](https://opencagedata.com/) – Converts coordinates into location data.  

---


## 🔧 **Setup & Installation**  
1. **Clone the repository**  
   ```sh
   git clone [https://github.com/yourusername/BlazeFix.git](https://github.com/SanjanaGharat/BlazeFix.git)
   cd BlazeFix
   ```

2. **Get API Keys**  
   - Sign up for [WeatherAPI](https://www.weatherapi.com/) and get an API key.  
   - Register for [OpenCage Geocoding API](https://opencagedata.com/) and obtain a key.  

3. **Configure API Keys**  
   Replace the placeholder API keys in `script.js` with your actual keys:  
   ```js
   const apiKey = "your_weatherapi_key";
   const apiUrl = "your_opencage_key";
   ```

4. **Run the Project**  
   - Open `index.html` in a web browser.  
   - Allow location access for real-time weather and geodata.  

---

## 🌐 **How It Works**  
1. The system fetches **real-time weather data** (temperature, humidity, wind speed).  
2. Uses **geocoding** to determine the user's location.  
3. Analyzes historical and environmental factors to **predict fire risk levels**.  
4. Displays alerts and visualizations on an interactive map.  

---

## **Credits**  
- **WeatherAPI** – For weather data.  
- **OpenCage** – For geocoding services.  

---

## 📊 **Future Enhancements**  
- Integrate satellite imagery for fire detection.  
- Implement machine learning for more accurate predictions.  
- Add multi-language support for wider accessibility.  
