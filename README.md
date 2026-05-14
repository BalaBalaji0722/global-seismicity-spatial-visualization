# global-seismicity-spatial-visualization
Python-based geospatial visualization workflow for global earthquake catalog data using Basemap and Matplotlib for spatial seismicity analysis.

## Overview

This repository presents a Python-based geospatial visualization workflow for global earthquake catalog data using Basemap and Matplotlib. The workflow demonstrates spatial seismicity mapping and exploratory visualization of earthquake events using longitude, latitude, and magnitude information.

The project is designed to support:
- geospatial seismic analysis,
- exploratory earthquake visualization,
- tectonic interpretation,
- and scientific visualization workflows.

---

## Objectives

- Visualize the global spatial distribution of earthquake events
- Explore seismicity patterns across tectonic regions
- Generate publication-style seismicity maps
- Demonstrate geospatial visualization workflows using Python
- Support exploratory seismic analytics and spatial interpretation

---

## Earthquake Catalog Data Sources

Global earthquake catalog data used for spatial seismicity visualization can be obtained from multiple seismic databases and institutional repositories, including:

- USGS — United States Geological Survey  
  https://earthquake.usgs.gov/earthquakes/search/

- ISC — International Seismological Centre  
  https://www.isc.ac.uk/

- NCSS — National Center for Seismological Studies

These databases provide earthquake event information including:
- origin time,
- magnitude,
- latitude,
- longitude,
- depth,
- and seismic metadata.

The present workflow demonstrates spatial seismicity visualization using earthquake catalog data in CSV format.

---

## Installation

Install the required Python libraries before running the notebook.

```python
!pip install basemap basemap-data-hires
```

---

## Important Note

After installing Basemap in Google Colab, restart the runtime/session before executing the remaining notebook cells.

Runtime → Restart session

This ensures proper loading of the Basemap dependencies and projection libraries.

---

## Workflow

The notebook includes the following workflow:

1. Importing required Python libraries
2. Reading earthquake catalog data from CSV files
3. Cleaning and preparing seismic data
4. Extracting longitude, latitude, and magnitude information
5. Creating global map projections using Basemap
6. Plotting spatial seismicity distribution
7. Scaling marker size using earthquake magnitude
8. Generating publication-style seismicity maps
9. Exporting high-resolution output images

---

## Spatial Seismicity Visualization

The generated map visualizes:
- global earthquake distribution,
- tectonic plate boundary activity,
- seismic clustering regions,
- and spatial variation of earthquake magnitude.

The spatial clustering of earthquake events is clearly visible along:
- the Pacific Ring of Fire,
- Himalayan tectonic regions,
- mid-oceanic ridge systems,
- and other active tectonic boundaries.

---

## Output

The workflow generates high-resolution seismicity visualization outputs in image format.

<img width="1358" height="749" alt="seismicity_map" src="https://github.com/user-attachments/assets/29285752-7106-4da4-af5a-9af64ff0eef3" />

---

## Applications

The generated seismicity maps can support:
- exploratory seismic analysis,
- tectonic interpretation,
- earthquake clustering studies,
- geospatial analytics,
- seismic hazard visualization,
- and scientific communication workflows.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Basemap
- Google Colab

---

## Collaboration

I am open to collaborations involving:
- seismic analytics,
- geospatial visualization,
- spatiotemporal earthquake analysis,
- scientific visualization workflows,
- and AI-driven seismic data analytics.

---

## Related Publications

1. Yarramsetty, B. B., & Baladhandapani, K. (2026). *Machine Learning Models for Seismic Energy Forecasting and Spatial Correlation Analysis for the Himalayan and Indo-Burmese Regions*. Natural Hazards Review, 27(3). https://doi.org/10.1061/NHREFO.NHENG-2647

2. Yarramsetty, B. B., & Baladhandapani, K. (2026). *Data-driven prediction of global annual seismic energy using machine learning models*. Journal of Earth System Science, 135(2), 60. https://doi.org/10.1007/s12040-026-02788-2

3. Bala Balaji, Y., Hema Sundara, R. V., & Kavitha, B. (2025). *Spatial Variation of Seismic Energy Release of Himachal Pradesh*. Disaster Advances, 3(19), 15. https://doi.org/10.25303/193da15023

4. Yarramsetty, B. B., & Kavitha, B. (2025). *Statistical Study on Seismicity of the Indian Tectonic Plate Interactions*. Disaster Advances, 10(18), 12. https://doi.org/10.25303/1810da012021

---

## Author

**Bala Balaji Y**

Applied ML Researcher | Seismic Analytics | Geospatial Visualization | Spatiotemporal Forecasting

GitHub: https://github.com/BalaBalaji0722
