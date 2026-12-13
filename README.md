# 📍 Texas Field GeoLogger PWA

This Progressive Web App (PWA) is a lightweight, offline-capable mobile tool designed for field workers to accurately capture location data and transform standard GPS coordinates (WGS84 Lat/Lon) into **NAD83 State Plane Coordinate System (SPCS)** units in US Survey Feet.

The application's core function is to resolve the administrative context of any given GPS point, allowing immediate identification of the correct State Plane zone parameters needed for accurate survey calculations.

## ⚙️ How It Works: The Workflow

The process follows a five-step geo-spatial pipeline:

1.  **GPS Capture (Hardware):** Captures raw latitude, longitude, and horizontal accuracy ($\pm$ ft).
2.  **Reverse Geocoding (API Call):** Uses free public APIs (FCC Census & OpenStreetMap) to resolve the raw coordinates into structured administrative fields: **City, County Name, State**. This is crucial because standard GPS data hides the county boundary information needed for SPCS zoning.
3.  **SPCS Zone Lookup (Local JSON):** The application uses an embedded local lookup table containing all 254 Texas counties. Based on the determined `County + State`, it identifies the correct **Zone Name, FIPS Code, and official EPSG Codes**.
4.  **Coordinate Projection (Offline Math):** Using the identified zone's parameters and the raw Lat/Lon, a custom Lambert Conformal Conic (LCC) projection algorithm converts the WGS84 coordinates into the specific NAD83 SPCS Northing (Y) and Easting (X) values in **US Survey Feet**.
5.  **Output:** Displays all results in clear cards, providing an easy-to-read readout for logging or direct copy/pasting into field software like Trimble Access.

---

## 🛠️ Technical Details & Scope

### 🗺️ Covered Area:
*   The entire state of Texas (254 counties).

### 📊 Data Points Captured:
*   **WGS84 Coordinates:** Decimal Latitude / Longitude.
*   **Administrative Context:** City, County (Highlighted), State.
*   **State Plane Information:**
    *   Zone Name (e.g., Texas South Central)
    *   County FIPS Code (e.g., 4204)
    *   Official EPSG Codes for both NAD83 ftUS and metric definitions.
*   **Projected Coordinates:** Northing (Y) / Easting (X) in US Survey Feet.

### ✨ Key Architectural Advantages:
*   **Offline Reliability:** The entire county lookup table is embedded within the `index.html` file, ensuring that the zoning step works instantly, even without cell service.
*   **High Accuracy:** Uses established NAD83(2011) SPCS definitions validated by authoritative sources (EPSG/NGS).

---

## 🚀 Deployment Instructions

For this tool to function as a reliable mobile app, it **must be hosted over HTTPS**. The best options are:

1.  **GitHub Pages:** Simple and free. Push this folder's contents to a new public repository on GitHub and enable GitHub Pages for that repository.
2.  **Netlify / Vercel:** Dragging the `index.html` file (and any supporting assets) onto these platforms provides instant, reliable HTTPS deployment with zero setup fuss.

### ⚠️ Usage Notes:
*   **Mobile Testing:** Always test on a mobile device (iPhone/Android) after hosting it online for the best GPS experience.
*   **PWA Install:** On iOS Safari, use the **Share $\rightarrow$ Add to Home Screen** function.
*   **Data Latency:** The City/County resolution step relies on external APIs and may occasionally return 'N/A' if network service is unavailable or the API endpoint changes.

---
***Last Updated: 2026-12-13***
