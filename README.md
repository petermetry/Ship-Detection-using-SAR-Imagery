# SAR Ship Detection - Strait of Hormuz

A Google Earth Engine (GEE) application that identifies and tracks ships in the Strait of Hormuz using Sentinel-1 Synthetic Aperture Radar (SAR) imagery. 

![Ship detections (green dots) on Sentinel-1 SAR imagery in the Strait of Hormuz, before the closure](images/hormuz_detections.jpg)
*Ship detections (green dots) on Sentinel-1 VV backscatter in a zoomed area of the Strait, before the closure.*

## Features
* **SAR Processing**: Uses Copernicus Sentinel-1 GRD imagery (VV polarization, IW mode).
* **Land Masking**: Implements ALOS World 3D-30 Digital Surface Model (DSM) to filter out landmasses above sea level (0m), ensuring detection only runs on water bodies.
* **Interactive UI**: Includes a date slider to analyze specific periods, an interactive chart showing daily ship counts, and a scale slider to adjust the ship detection threshold.
* **Custom Area of Interest**: Users can draw a custom rectangle on the map to run the ship counting algorithm on a targeted region.

## Results

### Daily ship traffic before and after the closure

![Daily number of ships detected in the Strait of Hormuz, before and after the war](images/daily_ship_counts.png)

Average detections fell from about **32 ships/day** (December to January) to **12 ships/day** once the war started, and to **9 ships/day** in March to April 2026. SAR detects ships whether or not they broadcast AIS, so these counts include the "dark fleet" sailing with transponders switched off.

### How detections are made

<table>
  <tr>
    <td width="40%"><img src="images/ship_sar_closeup.jpg" alt="Close-up of two ships in Sentinel-1 SAR with detection points"></td>
    <td width="60%"><img src="images/backscatter_histogram.png" alt="Histogram of VV and VH backscatter over one month"></td>
  </tr>
  <tr>
    <td><em>A single ship and its wake can produce several bright points. The ship-size (scale) slider groups them into one detection.</em></td>
    <td><em>VV and VH backscatter distribution of the scene, averaged over one month, used to choose the detection threshold.</em></td>
  </tr>
</table>

## Kharg Island oil spill

The notebook [`kharj.ipynb`](kharj.ipynb) compares Sentinel-1 and Sentinel-2 over Kharg Island (May 2026) to detect an oil spill.

<table>
  <tr>
    <td width="50%"><img src="images/kharg_sar_s1.jpg" alt="Sentinel-1 SAR image of Kharg Island showing the oil spill as a dark area"></td>
    <td width="50%"><img src="images/kharg_optical_s2.jpg" alt="Sentinel-2 true-colour image of Kharg Island showing the oil slick"></td>
  </tr>
  <tr>
    <td><em>Sentinel-1 SAR: oil damps the small surface waves, so the slick appears as a dark area (specular reflection).</em></td>
    <td><em>Sentinel-2 true colour (6 May 2026): the optical image confirms the SAR detection.</em></td>
  </tr>
</table>

<p align="center"><img src="images/kharg_speckle_histogram.png" alt="Histogram of raw and focal-median-filtered SAR backscatter with a Gaussian fit" width="600"></p>
<p align="center"><em>Raw vs. speckle-filtered (focal median) VV backscatter over the Kharg area. Filtering narrows the distribution and improves oil/water contrast.</em></p>

## Usage
1. Open the [Google Earth Engine Code Editor](https://code.earthengine.google.com/).
2. Copy the contents of `main.js`.
3. Paste the code into the center editor panel.
4. Click **Run** at the top of the editor.

## Requirements
* A valid Google Earth Engine account.

## Team
Earth Observation project, Sapienza University of Rome (Aerospace Engineering). The presentation ([PresEO.pdf](PresEO.pdf)) credits **Francesco Di Monaco** and **Jacopo Egisto Paratore**.

---
Figures are taken from the project presentation ([PresEO.pdf](PresEO.pdf)) and the [`kharj.ipynb`](kharj.ipynb) notebook. Contains modified Copernicus Sentinel data (2025–2026).
