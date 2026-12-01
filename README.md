# Geospatial Intelligent Transportation System (G-ITS)

**An integrated GeoAI framework for real-time traffic monitoring, vehicle analytics and 3D geospatial intelligence**

[![Status](https://img.shields.io/badge/Status-Research_Prototype-2E7D32.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Intelligent_Transportation_Systems-1565C0.svg)]()
[![Focus](https://img.shields.io/badge/Focus-GeoAI_%7C_Computer_Vision_%7C_3D_GIS-37474F.svg)]()

> **Intellectual Property Notice:** This repository serves as a public architectural showcase for ongoing doctoral research in Geospatial Intelligent Transportation Systems (G-ITS). To protect proprietary integration routines, trained weights, and raw field telemetry, **source code and datasets are intentionally excluded**.

---

## 1. Overview

The **Geospatial Intelligent Transportation System (G-ITS)** is an end-to-end cyber-physical monitoring framework that integrates **GeoAI**, **computer vision**, **GNSS/GPS positioning**, and **3D Geographic Information Systems (GIS)** into an interactive corridor digital twin.

Demonstrated under heterogeneous arterial traffic conditions along the **Lekki–Ajah corridor in Lagos, Nigeria**, G-ITS converts low-cost wireless optical feeds into spatially referenced traffic intelligence—bridging the gap between standalone video analytics and dynamic spatial network modeling without requiring expensive roadside loop detectors.

---

## 2. Core Objectives

* **Low-Cost Telemetry Acquisition:** Capture live arterial traffic streams via portable smartphone IP cameras paired with field GNSS/GPS coordinates.
* **Multi-Class Traffic Perception:** Detect, track, and classify heterogeneous road users (cars, buses, trucks, motorcycles) in real time.
* **Topologically Bound Spatial Discretization:** Partition continuous road networks into discrete 50-meter analytical segments linked directly to optical sensor IDs.
* **Live 3D Geospatial Visualization:** Render momentary congestion states as dynamic 3D extruded road ribbons within a contextualized urban 3D environment.
* **Structured Spatio-Temporal Logging:** Persist class-stratified traffic volumes for longitudinal corridor evaluation.

---

## 3. System Architecture

![G-ITS System Architecture](assets/system_architecture.svg)

---

## 4. Key Capabilities & Technology Stack

### Implemented Capabilities vs. Future Developments

| Capability Domain | Implemented (Current Prototype) | Planned Future Developments |
| :--- | :--- | :--- |
| **Sensing & Telemetry** | Live Wi-Fi video streaming from mobile IP cameras; field GNSS/GPS sensor georeferencing (`EPSG:4326`). | Multi-camera synchronization across consecutive arterial intersections; automated GNSS map-matching. |
| **GeoAI & Computer Vision** | Real-time multi-class vehicle detection (`YOLO26n`), persistent ID tracking (`ByteTrack`), and virtual checkpoint counting. | Embedded edge-TPU/Jetson inference offloading; cross-camera vehicle re-identification for link travel time. |
| **GIS & Spatial Modeling** | Manual 50-meter road segment discretization (`ArcGIS Pro` / `QGIS`), `Camera_ID` attribute binding, and `GeoPandas` GeoPandas coordinate reference system (CRS) transformations, including WGS 84 geographic coordinates (`EPSG:4326`). | Automated corridor segmentation pipelines and dynamic Origin–Destination (O–D) flow estimation. |
| **3D Digital Twin & Storage** | Interactive `Streamlit` + `Pydeck` dashboard with direct in-memory 3D road extrusion updates, 3D building footprints, and 30-second interval `SQLite` (`WAL`) logging. | Migration to centralized `PostgreSQL / PostGIS` spatial storage and 15–30 minute ST-GNN congestion forecasting. |

### Core Technologies
* **GeoAI & Vision:** Python, PyTorch, Ultralytics YOLO26n, OpenCV, ByteTrack
* **GIS & Spatial Data:** GeoPandas, Shapely, PyProj, ArcGIS Pro, QGIS, OpenStreetMap (OSM)
* **3D Digital Twin & Database:** Streamlit, Pydeck (deck.gl), SQLite (`WAL` mode), Pandas

---

## 5. System Demonstrations

### A. Unified 3D Spatial Digital Twin Dashboard

![G-ITS Dashboard](assets/01_dashboard_overview.png)


### B. 3D Traffic Visualization: Free-Flow State

![G-ITS Free-Flow State](assets/assets02_3d_free_flow_extrusion_state.png)


### C. 3D Traffic Visualization: Moderate-Load State

![G-ITS Moderate-Load State](assets/assets03_3d_moderate_load_extrusion_state.png)

---

## 6. Development Status & Applications

* **Current Status:** **Active Research & Development Prototype.** The end-to-end pipeline has been demonstrated using live smartphone IP-camera streams, discretized Lekki–Ajah arterial road geometries, and real-time 3D Pydeck digital twin visualization. Ongoing development focuses on multi-node corridor scaling and spatio-temporal predictive modelling.
* **Potential Applications:**
  * **Urban Traffic Management:** Real-time bottleneck detection and queue spillback monitoring for municipal transport agencies.
  * **Infrastructure & Corridor Planning:** Vehicle-class distribution analysis to support road capacity assessment, lane planning and transportation infrastructure development.
  * **GeoAI & Smart Mobility Research:** A research platform for evaluating spatial discretization granularity, edge-to-PC processing latency and 3D digital twin interpretability.

---

## Author & Contact

**Oluwaseun Temitope Ajayi**  
*Ph.D. Candidate in Surveying & Geoinformatics (Geospatial Intelligent Transportation Systems)*  
*Registered Surveyor (SURCON) | Full Member, Nigerian Institution of Surveyors (MNIS)*  

* **GitHub:** [github.com/ajaolu](https://github.com/ajaolu)
