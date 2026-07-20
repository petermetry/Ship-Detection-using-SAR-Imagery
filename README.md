# SAR Ship Detection - Strait of Hormuz

A Google Earth Engine (GEE) application that identifies and tracks ships in the Strait of Hormuz using Sentinel-1 Synthetic Aperture Radar (SAR) imagery. 

## Features
* **SAR Processing**: Uses Copernicus Sentinel-1 GRD imagery (VV polarization, IW mode).
* **Land Masking**: Implements ALOS World 3D-30 Digital Surface Model (DSM) to filter out landmasses above sea level (0m), ensuring detection only runs on water bodies.
* **Interactive UI**: Includes a date slider to analyze specific periods, an interactive chart showing daily ship counts, and a scale slider to adjust the ship detection threshold.
* **Custom Area of Interest**: Users can draw a custom rectangle on the map to run the ship counting algorithm on a targeted region.

## Usage
1. Open the [Google Earth Engine Code Editor](https://code.earthengine.google.com/).
2. Copy the contents of `src/main.js`.
3. Paste the code into the center editor panel.
4. Click **Run** at the top of the editor.

## Requirements
* A valid Google Earth Engine account.
