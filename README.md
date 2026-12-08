<div align="center">

# 💧 AquaSetu AI

### *An Intelligent Platform for Groundwater Prediction, Water Quality Assessment and Geospatial Water Resource Management*

An integrated geospatial intelligence and machine learning platform engineered to forecast aquifer table depths, evaluate drinking water potability against national standards, index statewide monitoring wells, and execute directed road network pathfinding for emergency water distribution.

<br />

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.6.1-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-2.0%2B-EB5424?style=for-the-badge&logo=xgboost&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-3.2%2B-00599C?style=for-the-badge)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

<br />

[Quick Links](#quick-links) • [Project Overview](#project-overview) • [Core Modules](#core-modules) • [Application Features](#application-features) • [Technology Stack](#technology-stack) • [Datasets & Data Provenance](#datasets-and-data-provenance) • [System Architecture](#system-architecture) • [Model Results & Benchmarks](#model-results-and-benchmarks) • [Project Structure](#project-structure) • [Installation and Setup](#installation-and-setup) • [API Documentation](#api-documentation) • [Screenshots](#screenshots) • [Deployment Status](#deployment-status) • [Team Contributions](#team-contributions) • [Limitations & Future Scope](#limitations-and-future-scope) • [License](#license)

---

 
</div>

 
<a id="quick-links"></a>
## 📌  Quick Links

- **Repository**: [https://github.com/Ragini-telange/AquaGuard-AI.git](https://github.com/Ragini-telange/AquaGuard-AI.git)
- **Interactive API Documentation (Swagger UI)**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **Alternative API Reference (ReDoc)**: [http://localhost:8000/redoc](http://localhost:8000/redoc)
- **Backend Health Diagnostic Endpoint**: [http://localhost:8000/api/v1/health](http://localhost:8000/api/v1/health)
- **Frontend Web Dashboard**: [http://localhost:5173](http://localhost:5173)
- **Local Setup Instructions**: Jump to [Installation and Setup](#installation-and-setup)
- **Architecture Flowchart**: Jump to [System Architecture](#system-architecture)

---

<a id="project-overview"></a>
## 🎯 Project Overview

Groundwater depletion, erratic monsoon precipitation, and agricultural or industrial contamination present acute challenges for water resource planners and agrarian communities across Maharashtra, India. Decision-makers frequently lack unified, data-driven platforms to anticipate groundwater table decline, screen water potability before human consumption, locate operational monitoring stations, and plan emergency water logistics.

**AquaSetu AI** addresses this challenge by integrating four specialized, empirical engineering modules into a single, cohesive full-stack web application:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                               AQUASETU AI PLATFORM                           │
├─────────────────────┬─────────────────────┬───────────────────┬──────────────┤
│      MODULE 1       │      MODULE 2       │     MODULE 3      │   MODULE 4   │
│  Groundwater Level  │    Water Quality    │   Nearest Well    │ Road Routing │
│     Prediction      │    Classification   │  Spatial Search   │ Optimization │
│                     │                     │                   │              │
│  KNN Regressor      │  XGBoost Classifier │  2D KDTree Index  │  6 Graph     │
│  (k=7, Weighted)    │  + BIS IS 10500     │  + Haversine      │  Pathfinding │
│  Depth in m BGL     │  Potability Verdict │  4,381 Well Sites │  Algorithms  │
│  Water Column (m)   │  Exceedance Audit   │  33 Districts     │  Pune OSM    │
└─────────────────────┴─────────────────────┴───────────────────┴──────────────┘
```

### How the Four Modules Interact

1. **Hydrological Forecasting**: Environmental planners monitor well stations and forecast the future depth to the groundwater table in metres below ground level (`m BGL`) based on antecedent rainfall and autoregressive lag readings.
2. **Potability Verification**: When extracting groundwater, technicians input laboratory or field physicochemical parameters to classify whether the sample is safe for consumption and check compliance against Indian Standard limits (BIS IS 10500:2012).
3. **Geospatial Discovery**: When local wells run dry or fail quality standards, the spatial search engine instantly discovers the geographically nearest recorded well stations across all 33 Maharashtra districts in sub-millisecond query time.
4. **Logistics & Emergency Routing**: Supply tankers and emergency maintenance crews leverage directed road network pathfinding on the 170,253-node Pune OpenStreetMap road network to compute optimal distribution routes respecting one-way streets and real turn restrictions.

---

<a id="core-modules"></a>
## 🔬 Core Modules

AquaSetu AI integrates four verified domain modules into one production application:

### 💧 Module 1: Groundwater Level Prediction
*Lead: **Ragini Telange***

- **Algorithm**: **$K$-Nearest Neighbors Regressor ($k=7$)** with distance-weighted interpolation (`weights='distance'`) encapsulated in a scikit-learn pipeline featuring median imputation, standard scaling, and one-hot categorical encoding.
- **Target Variable**: Depth to water table in **metres below ground level ($\text{m BGL}$)**.
  - **Hydrological Interpretation**: A **larger positive value** indicates a **deeper water table** (depleted aquifer, water is farther from the surface). A **smaller positive value** indicates a **shallower water table** (recharged aquifer, water is closer to the surface).
  - **Effective Water Column**: Automatically calculated as:
    $$\text{Effective Water Column (m)} = \text{Well Depth (m)} - \text{Predicted Water Level (m BGL)}$$
- **Distinction Between Borewell Depth and Groundwater Level**:
  - **Borewell / Well Depth ($\text{m}$)**: The total physical excavation depth of the well from the ground surface down to the base of the borehole. This is a static physical structure metric.
  - **Groundwater Level ($\text{m BGL}$)**: The dynamic distance from the ground surface down to the equilibrium water surface in the aquifer.
- **Important Physical Scope Limitation**:
  > [!IMPORTANT]
  > **Hydrogeological Advisory**: The model predicts **groundwater depth ($\text{m BGL}$)**, *not* total aquifer water volume, storage capacity, flow rate, or guaranteed borehole water yield/availability.
- **16 Strict Past-Only Engineered Features (Preventing Data Leakage)**:
  - *Autoregressive Lags*: $\text{Lag}_1$ ($t-1$), $\text{Lag}_2$ ($t-2$), $\text{Lag}_4$ ($t-4 \approx 1\text{ year prior}$).
  - *Past Rolling Statistics*: $\text{Past\_Rolling\_Mean}_3$, $\text{Past\_Rolling\_Std}_3$ (computed over past 3 periods, shifted by 1 period).
  - *Antecedent Rainfall Accumulators*: Cumulative district precipitation: $\text{Rain\_Prior\_30d}$, $\text{Rain\_Prior\_60d}$, $\text{Rain\_Prior\_90d}$, $\text{Rain\_Prior\_180d}$.
  - *Cyclical Time Encoding*: $\text{Month\_Sin} = \sin(2\pi \cdot m / 12)$, $\text{Month\_Cos} = \cos(2\pi \cdot m / 12)$.
  - *Geographical & Physical Features*: $\text{Well Depth (m)}$, $\text{Latitude}$, $\text{Longitude}$, $\text{Season}$, $\text{District Name}$.
- **Dual Prediction Modes**:
  1. **Historical Well Lookup Mode**: Select from 3,737 pre-indexed CGWB monitoring wells across Maharashtra to automatically retrieve actual past water table observations, autoregressive lag readings, and rainfall accumulators for a selected date.
  2. **Custom Scenario Prediction Mode**: Input hypothetical hydrological variables (e.g., severe drought conditions, low prior rainfall, altered lag readings, custom well depths) to simulate water table response.
  - *Data Integrity Safeguard*: Historical actual values and error metrics are strictly suppressed when no real ground observation exists for a custom date or scenario.
- **Verified Benchmark Performance (Holdout Test 2024–2025)**:
  - **$R^2$ Score**: **0.7766**
  - **Root Mean Squared Error (RMSE)**: **1.9295 m**
  - **Mean Absolute Error (MAE)**: **1.3247 m**
  - *5-Fold TimeSeriesSplit Cross-Validation*: Mean $R^2 = 0.7110$, Mean $\text{RMSE} = 1.9066\text{ m}$ (Decisive winner across all expanding time-series folds).

---

### 🧪 Module 2: Water Quality Potability Classification
*Lead: **Sakshi***

- **Algorithm**: **XGBoost Classifier** (`max_depth=4`, `learning_rate=0.1`, `n_estimators=100`) encapsulated in a pipeline with median imputation and standard scaling.
- **Classification Objective**: Binary potability decision:
  - **Class 0: Non-Potable** — Unsafe for drinking; violates acceptable physicochemical drinking water criteria.
  - **Class 1: Potable** — Compliant with statutory drinking water safety parameters.
- **11 Verified Physicochemical Input Parameters**:
  1. **pH**: Potential of Hydrogen ($6.5 - 8.5$)
  2. **Electrical Conductivity (EC)**: $\mu\text{S/cm}$ at 25°C
  3. **Total Dissolved Solids (TDS)**: $\text{mg/L}$ ($\le 500\text{ mg/L}$)
  4. **Total Hardness**: $\text{mg/L}$ as $\text{CaCO}_3$ ($\le 200\text{ mg/L}$)
  5. **Calcium ($\text{Ca}^{2+}$)**: $\text{mg/L}$ ($\le 75\text{ mg/L}$)
  6. **Magnesium ($\text{Mg}^{2+}$)**: $\text{mg/L}$ ($\le 30\text{ mg/L}$)
  7. **Chloride ($\text{Cl}^{-}$)**: $\text{mg/L}$ ($\le 250\text{ mg/L}$)
  8. **Sulphate ($\text{SO}_4^{2-}$)**: $\text{mg/L}$ ($\le 200\text{ mg/L}$)
  9. **Dissolved Iron ($\text{Fe}$)**: $\text{mg/L}$ ($\le 1.0\text{ mg/L}$)
  10. **Bicarbonate ($\text{HCO}_3^{-}$)**: $\text{mg/L}$
  11. **Sodium ($\text{Na}^{+}$)**: $\text{mg/L}$
- **Domain Fallback Ratio for Missing TDS**:
  - When direct laboratory TDS measurements are omitted, the backend automatically estimates TDS using the verified hydrological conversion:
    $$\text{TDS} = 0.64 \times \text{Electrical Conductivity (EC)}$$
- **Bureau of Indian Standards (BIS IS 10500:2012) Rule Engine**:
  - The service executes an itemized rule check against statutory limits for 8 regulated parameters (pH, TDS, Hardness, Calcium, Magnesium, Chloride, Sulphate, Iron).
  - Returns an itemized list of exceeded parameters with observed values, acceptable limits, and descriptions.
- **Verified Evaluation Metrics**:
  - **5-Fold Stratified Cross-Validation Accuracy**: **$98.81\% \pm 1.46\%$** ($0.9881$)
  - **Holdout Test Accuracy**: **$100.0\%$** ($1.0$)
  - **Holdout Test Precision**: **$100.0\%$** ($1.0$)
  - **Holdout Test Recall (Potable & Non-Potable)**: **$100.0\%$** ($1.0$)
  - **Holdout Test F1 Score**: **$100.0\%$** ($1.0$)
- **Statutory Regulatory Advisory**:
  > [!NOTE]
  > **Advisory Notice**: Machine learning classifications reflect statistical modeling of physicochemical features against BIS IS 10500:2012 limits. Machine learning inferences do not guarantee microbiological purity and never substitute for certified microbiological, virological, and heavy-metal toxicological laboratory assays.

---

### 📍 Module 3: Nearest Groundwater Well Search
*Lead: **Vedangi***

- **Spatial Indexing Algorithm**: 2D **$k$-d Tree (`scipy.spatial.KDTree`)** built over geographic coordinate pairs $(\text{Latitude}, \text{Longitude})$.
- **Geographic Coverage**: **4,381 distinct groundwater monitoring locations** spanning all **33 administrative districts** of Maharashtra.
- **Geodesic Distance Metric**: Spherical **Haversine formula** ($R = 6,371\text{ km}$):
  $$a = \sin^2\left(\frac{\Delta\phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta\lambda}{2}\right), \quad d = 2R \cdot \text{atan2}(\sqrt{a}, \sqrt{1-a})$$
- **Spatial Filtering & Querying**:
  - Query statewide by latitude and longitude to retrieve the $k$ nearest candidate stations in $< 1\text{ ms}$.
  - Optional administrative district filter (e.g., restrict search to Pune, Wardha, Solapur, Nagpur).
- **Road Network Snapping Integration**:
  - Well locations located within Pune District (252 locations) are pre-snapped to their nearest OpenStreetMap road network node ID with recorded snap distances in metres (`snap_distance_m`), serving as the direct input bridge into Module 4 routing.

---

### 🛣️ Module 4: Pune Route Optimization
*Lead: **Vedangi***

- **Network Topology**: Directed OpenStreetMap road network graph of Pune District represented as a **NetworkX `MultiDiGraph`**.
  - **Graph Scale**: **170,253 nodes** and **409,399 directed edges**.
  - **Edge Weights**: Segment road length measured in metres ($\text{m}$).
  - **Directional Constraints**: Strictly enforces one-way street directions and turn restrictions.
- **Binary Graph Cache**:
  - The raw XML GraphML (`199.50 MB`) is pre-parsed and serialized into a compressed binary joblib cache (`10.17 MB`, `backend/cache/pune_road_network_cached.joblib`), accelerating backend startup from **28.6 seconds to 7.0 seconds** (4.1x speedup).
- **Six Search Algorithms Implemented**:
  1. **A\* Search**: Distance-optimal pathfinding combining accumulated road cost $g(n)$ with Euclidean distance heuristic $h(n)$ to destination.
  2. **Bidirectional Search**: Simultaneous exploration forward from source and backward from destination, yielding hop-optimal paths with drastically reduced node expansion.
  3. **Breadth First Search (BFS)**: Unweighted benchmark exploring level-by-level to guarantee the minimal number of road segments (hops).
  4. **Greedy Best First Search (GBFS)**: Purely heuristic-driven search expanding the node closest to the target in Euclidean space.
  5. **Iterative Deepening DFS (IDDFS)**: Depth-bounded search combining DFS space efficiency with BFS completeness, iteratively searching up to `max_depth` (default: 25).
  6. **Depth First Search (DFS)**: Uninformed baseline traversing deep branches before backtracking.
- **Returned Route Comparison Metrics**:
  - `total_distance_m`: Accumulated route distance in metres.
  - `total_distance_km`: Route distance converted to kilometres.
  - `edge_count`: Number of road segments traversed.
  - `expanded_nodes`: Total graph nodes evaluated during search.
  - `execution_time_ms`: Algorithm search latency in milliseconds.
  - `route_node_ids`: Ordered sequence of road network node IDs.
  - `route_geometry`: Ordered $[[\text{lat}, \text{lon}], \dots]$ coordinate pairs for interactive Leaflet polyline cartography.

---

<a id="application-features"></a>
## 🖥️ Application Features

AquaSetu AI features a responsive single-page frontend built with React 19, TypeScript, and Tailwind CSS v4, containing eight integrated viewports:

| Viewport / Feature | Description | Implemented Details |
|:---|:---|:---|
| **Dashboard Overview** | Executive monitoring dashboard with real-time KPI metric cards, module overview cards, and system status indicators. | Displays 65,738 records, 3,737 monitored wells, 4,381 statewide locations, 170,253 road nodes, and live backend health diagnostic. |
| **Maharashtra Map Intelligence** | Interactive statewide GIS choropleth and station visualization. | High-resolution 33-district SVG map of Maharashtra with color-coded potability status, sample counts, and verified monitoring stations. |
| **Groundwater Regression View** | Dual-mode water table prediction interface. | Toggle between **Historical Well Lookup** (with pre-populated well metadata and past observations) and **Custom Scenario Simulation**; displays predicted depth ($\text{m BGL}$), effective water column ($\text{m}$), and 16-feature input vector. |
| **Water Quality Classification View** | 11-parameter water potability testing panel. | Input forms for all 11 physicochemical ions, potability badge (Potable / Non-Potable), class probability gauge, automatic TDS estimation toggle, and itemized BIS IS 10500:2012 limit exceedance table. |
| **Statewide Spatial Search View** | Coordinate-based nearest well finder on interactive Leaflet map. | Input latitude/longitude or click on map, select max results ($1 - 50$), optional district filter dropdown, displays nearest wells sorted by Haversine distance with Pune road snap node IDs. |
| **Pune Road Network Routing View** | Directed road network logistics and pathfinding interface. | Select start node ID, destination node ID, algorithm (A\*, Bidirectional, BFS, GBFS, IDDFS, DFS), and IDDFS depth limit; renders interactive blue polyline on Leaflet map with complete latency and node expansion statistics. |
| **Reports & Audits View** | Statutory and scientific data reports explorer. | Browse four verified technical audit reports (Groundwater Depth Audit, Potability Screening, Spatial Topology, Pune Road Routing) with quick print/export capabilities. |
| **About & Specifications View** | Technical documentation and architectural specifications. | Complete mathematical formulations, model R² scores, data integrity commitments, and research citations. |

---

<a id="technology-stack"></a>
## 🛠️ Technology Stack

Only technologies actually utilized in the codebase are documented:

### Frontend
- **Framework**: [React 19.3.1](https://react.dev/) — Declarative component architecture
- **Language**: [TypeScript 5.x](https://www.typescriptlang.org/) — Strict static typing for API contracts and geospatial payloads
- **Build Tool**: [Vite 8.3.6](https://vitejs.dev/) — Fast Hot Module Replacement (HMR) and optimized ES bundle generation
- **Styling**: [Tailwind CSS v4.3.5](https://tailwindcss.com/) — Modern utility-first CSS framework
- **Icons**: [Lucide React 1.77.0](https://lucide.dev/) — Clean iconography across dashboard panels
- **Mapping**: [Leaflet 1.9.4](https://leafletjs.com/) & [@types/leaflet](https://www.npmjs.com/package/@types/leaflet) — Interactive OpenStreetMap tile rendering, custom SVG markers, and polyline route geometry
- **Linter**: [Oxlint 1.90.0](https://oxc.rs/) — High-performance JavaScript/TypeScript linter

### Backend
- **Framework**: [FastAPI 0.110+](https://fastapi.tiangolo.com/) — Asynchronous Python REST API framework
- **ASGI Server**: [Uvicorn 0.29+](https://www.uvicorn.org/) — High-performance ASGI production server
- **Validation**: [Pydantic v2.7+](https://docs.pydantic.dev/) & [pydantic-settings 2.2+](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) — Strict request/response schema serialization and type safety
- **Configuration**: [python-dotenv 1.0+](https://github.com/motdotla/dotenv) — Environment variable management

### Machine Learning & Data Processing
- **Model Training & Evaluation**: [Scikit-Learn 1.6.1](https://scikit-learn.org/) — *Strictly pinned for pipeline serialization compatibility*
- **Gradient Boosting**: [XGBoost 2.0+](https://xgboost.readthedocs.io/) — Extreme Gradient Boosting for water potability classification
- **Data Manipulation**: [Pandas 2.2+](https://pandas.pydata.org/) — Tabular data processing, time-series alignment, and lookup indexing
- **Numerical Computing**: [NumPy 1.26+](https://numpy.org/) — Vectorized calculations and cyclical trigonometric encoding
- **Spatial Indexing**: [SciPy 1.12+](https://scipy.org/) (`scipy.spatial.KDTree`) — Logarithmic-time nearest-neighbor coordinate spatial searches
- **Model Serialization**: [Joblib 1.4+](https://joblib.readthedocs.io/) — Pipeline unpickling and compressed binary graph caching

### Spatial Search & Network Graph
- **Graph Modeling**: [NetworkX 3.2+](https://networkx.org/) — Directed multigraph modeling (`MultiDiGraph`)
- **Geographic Data**: [OpenStreetMap (OSM)](https://www.openstreetmap.org/) — Pune District road geometry (GraphML)
- **Spherical Geodesy**: Custom vectorized Haversine distance implementation

### Testing
- **Test Framework**: [Pytest 8.0+](https://docs.pytest.org/) & [HTTPX 0.27+](https://www.python-httpx.org/) — Automated API integration test suite

---

<a id="datasets-and-data-provenance"></a>
## 📊 Datasets & Data Provenance

All datasets used across the four modules are verified from the repository:

| Dataset Filename | Module | Verified Records | Key Columns | Description of One Row | Original Source / Attribution |
|:---|:---:|:---:|:---|:---|:---|
| `experiment_B_groundwater_rainfall.csv` | Module 1 | 65,738 | `Well ID`, `District Name`, `Date`, `Water Level, m bgl`, `Well Depth, m`, `Lag_1`, `Lag_2`, `Lag_4`, `Past_Rolling_Mean_3`, `Past_Rolling_Std_3`, `Rain_Prior_30d`, `Rain_Prior_60d`, `Rain_Prior_90d`, `Rain_Prior_180d`, `Season`, `Latitude`, `Longitude` | One quarterly water table observation for a specific CGWB monitoring well merged with antecedent rainfall accumulators. | CGWB + IMD Precipitation Data (2021–2025) |
| `cleaned_groundwater_level.csv` | Module 1 Research | 631,973 | `Well ID`, `District Name`, `Block Name`, `Village`, `Latitude`, `Longitude`, `Well Type`, `Well Depth, m`, `Date of Monitoring`, `Water Level, m bgl`, `Season` | One quarterly physical groundwater table depth reading from a verified observation well. | Central Ground Water Board (CGWB), Ministry of Jal Shakti (1970–2025) |
| `cleaned_rainfall_daily.csv` | Module 1 Research | 121,904 | `Station Name`, `District`, `Date`, `Rainfall_mm`, `Latitude`, `Longitude` | One daily precipitation measurement recorded at a rainfall station in Maharashtra. | India Meteorological Department (IMD) / State Hydrology Project (2021–2025) |
| `gwq_chemical_parameter_manual_cgwb_an_1961_2025.csv` | Module 2 | 634 | `Station`, `District`, `Potential of Hydrogen (pH)`, `Electric Conductivity (μS/cm)`, `Total Dissolved Solids (mg/L)`, `Total Hardness (mgCaCO3/L)`, `Calcium (mg/L)`, `Magnesium (mg/L)`, `Chloride (mg/L)`, `Sulphate (mg/L)`, `Iron(mg/L)`, `Bicarbonate (mg/L)`, `Sodium (mg/L)` | One comprehensive physicochemical laboratory water quality test sample. | Central Ground Water Board (CGWB) Chemical Quality Database (1961–2025) |
| `maharashtra_simulated_water_quality.csv` | Module 2 Coverage | 165 | `State`, `District`, `Station`, `Latitude`, `Longitude`, 11 chemical ion columns, `Source` | Five simulated 11-parameter chemical water samples for each of Maharashtra's 33 districts for coverage testing. | Synthesized benchmark for statewide GIS coverage verification |
| `groundwater_locations.csv` | Module 3 | 4,381 | `location_id`, `Latitude `, `Longitude `, `districts`, `blocks`, `villages`, `well_ids`, `num_well_ids` | One distinct geographic coordinate cluster representing one or more CGWB monitoring wells. | Central Ground Water Board (CGWB) Geo-Coordinates |
| `pune_location_node_snap.csv` | Modules 3 & 4 | 252 | `location_id`, `Latitude`, `Longitude`, `districts`, `nearest_node_id`, `snap_distance_m`, `match_status` | One Pune well location cross-referenced to its nearest OpenStreetMap road network node ID with snap distance. | Derived via OSM Spatial Cross-Matching |
| `pune_road_network.graphml` / `pune_road_network_cached.joblib` | Module 4 | 170,253 nodes, 409,399 edges | Node attributes: `x` (lon), `y` (lat); Edge attributes: `length` (m), `key`, directionality | One road intersection / waypoint (node) and one directed road segment (edge) in Pune District. | OpenStreetMap (OSM) via OSMnx Extraction |

---

<a id="system-architecture"></a>
## 🏗️ System Architecture

The following Mermaid diagram accurately illustrates the end-to-end dataflow from the React 19 user interface through FastAPI routers, business services, serialized models, datasets, and back to visual map/dashboard components:

```mermaid
flowchart TD
    subgraph Client["Frontend Client (React 19 + TypeScript + Vite - Port 5173)"]
        UI["User Web Interface"]
        Nav["Sidebar & Header Navigation"]
        
        subgraph Views["Application Viewports"]
            DashView["Dashboard Overview\n(KPI Cards & Service Status)"]
            RegView["Groundwater Regression View\n(Lookup & Scenario Modes)"]
            ClassView["Water Quality View\n(11 Ion Inputs & Exceedance Table)"]
            SpatialView["Spatial Search View\n(Leaflet Map & KDTree Nearest Wells)"]
            RouteView["Route Optimization View\n(6 Pathfinding Algos & Polyline)"]
            MapView["Maharashtra Map Intelligence\n(33-District Potability SVG)"]
            ReportView["Reports & Audits View\n(4 State Water Audits)"]
        end
        
        UI --> Nav
        Nav --> DashView
        Nav --> RegView
        Nav --> ClassView
        Nav --> SpatialView
        Nav --> RouteView
        Nav --> MapView
        Nav --> ReportView
    end

    subgraph API["FastAPI Backend Gateway (Port 8000)"]
        HealthEndpoint["GET /api/v1/health"]
        RegPredictEndpoint["POST /api/v1/predict/water-level"]
        RegWellsEndpoint["GET /api/v1/regression/wells"]
        ClassEndpoint["POST /api/v1/classify/water-potability"]
        ClassCoverageEndpoint["GET /api/v1/classification/district-coverage"]
        SpatialEndpoint["POST /api/v1/spatial/nearest-well"]
        SpatialDistrictsEndpoint["GET /api/v1/spatial/districts"]
        RouteEndpoint["POST /api/v1/routing/pune"]
    end

    subgraph Services["Core Domain Services"]
        RegService["Regression Service\n• KNN Regressor (k=7, distance-weighted)\n• Effective Water Column Calculation\n• 3,737 Indexed Wells"]
        ClassService["Classification Service\n• XGBoost Pipeline\n• BIS IS 10500:2012 Engine\n• TDS Fallback (0.64 * EC)"]
        SpatialService["Spatial Service\n• 2D KDTree Index (<1ms)\n• Vectorized Haversine Trigonometry\n• 33-District Spatial Filtering"]
        RouteService["Routing Service\n• NetworkX MultiDiGraph (170k Nodes)\n• A*, Bidirectional, BFS, GBFS, IDDFS, DFS\n• Directed One-Way Road Flow"]
    end

    subgraph DataArtifacts["Data Layer & Serialized Artifacts"]
        RegModel[("best_model_experiment_b_\ngroundwater_rainfall.joblib")]
        RegData[("experiment_B_\ngroundwater_rainfall.csv\n(65,738 Records)")]
        ClassModel[("water_quality_model.pkl\n(XGBoost Pipeline)")]
        SpatialData[("groundwater_locations.csv\n(4,381 Sites in 33 Districts)")]
        SnapData[("pune_location_node_snap.csv\n(252 Pune Road Snaps)")]
        GraphCache[("pune_road_network_cached.joblib\n(170,253 Nodes / 409,399 Edges)")]
    end

    %% Client View to API Connections
    DashView -.->|GET Health| HealthEndpoint
    RegView -->|POST Request JSON| RegPredictEndpoint
    RegView -->|GET Wells & Districts| RegWellsEndpoint
    ClassView -->|POST 11 Parameters| ClassEndpoint
    MapView -->|GET District Coverage| ClassCoverageEndpoint
    SpatialView -->|POST Coordinates| SpatialEndpoint
    SpatialView -->|GET Districts| SpatialDistrictsEndpoint
    RouteView -->|POST Start & Target Nodes| RouteEndpoint

    %% API to Service Connections
    RegPredictEndpoint --> RegService
    RegWellsEndpoint --> RegService
    ClassEndpoint --> ClassService
    ClassCoverageEndpoint --> ClassService
    SpatialEndpoint --> SpatialService
    SpatialDistrictsEndpoint --> SpatialService
    RouteEndpoint --> RouteService

    %% Service to Data/Model Connections
    RegService --> RegModel
    RegService --> RegData
    ClassService --> ClassModel
    SpatialService --> SpatialData
    SpatialService --> SnapData
    RouteService --> GraphCache
```

---

<a id="model-results-and-benchmarks"></a>
## 📈 Model Results & Benchmarks

All metrics and evaluation benchmarks are transcribed directly from project audit logs and reports:

### 1. Groundwater Level Prediction (Module 1 — Ragini Telange)

Models were evaluated using **5-Fold TimeSeriesSplit Cross-Validation** (strictly expanding chronological folds to prevent temporal data leakage) on 65,738 chronologically aligned records (2021–2025). The holdout test evaluation was performed on 2024–2025 observations:

| Model | Holdout MAE (m) | Holdout RMSE (m) | Holdout $R^2$ | CV MAE (m) | CV RMSE (m) | CV $R^2$ | Train Time (s) | Validation Outcome |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **1. Baseline (Persistence)** | 2.4870 | 3.5165 | 0.2579 | 2.7726 | 3.5820 | 0.0333 | 0.03 | Benchmark Only |
| **2. Simple Linear Regression** | 2.3992 | 3.2171 | 0.3789 | 2.7635 | 3.6221 | 0.0043 | 0.08 | Underfitting |
| **3. Multiple Linear Regression** | 1.3741 | 1.9740 | 0.7661 | 1.9859 | 2.6054 | 0.2332 | 0.72 | Weak CV Generalization |
| **4. Polynomial Regression (Deg 2)** | 1.2715 | 1.8306 | 0.7989 | 1.7349 | 2.2669 | 0.4743 | 0.65 | Moderate CV Overfitting |
| **5. Ridge Regression (L2)** | 1.3741 | 1.9740 | 0.7661 | 2.0204 | 2.6331 | 0.2061 | 0.57 | Weak CV Generalization |
| **6. Lasso Regression (L1)** | 1.3710 | 1.9886 | 0.7627 | 1.4720 | 2.0447 | 0.6402 | 8.44 | High Regularization Bias |
| **7. KNN Regressor ($k=7$, Weighted)** | **1.3333** | **1.9391** | **0.7743** | **1.3823** | **1.9241** | **0.7070** | **2.24** | **Selected Production Winner (Most Stable Across All CV Folds)** |
| **8. Decision Tree Regressor** | 1.3831 | 2.1015 | 0.7350 | 1.6341 | 2.3649 | 0.5096 | 2.50 | High Variance |
| **9. Random Forest Regressor** | 1.2855 | 1.9239 | 0.7779 | 1.5243 | 2.1761 | 0.5408 | 21.40 | Large Model Footprint |
| **10. XGBoost Regressor** | 1.2462 | 1.8470 | 0.7953 | 1.4930 | 2.1282 | 0.5713 | 3.03 | Lower CV Stability than KNN |

> **Why KNN Regressor was Selected**: While tree ensembles exhibited slightly higher test set $R^2$, the distance-weighted KNN ($k=7$) demonstrated decisively superior stability across all expanding chronological TimeSeriesSplit folds (CV $R^2 = 0.7070$, CV RMSE = $1.9241\text{ m}$), proving that local spatial and hydrological neighbor interpolation minimizes out-of-fold generalization error.

---

### 2. Water Quality Classification (Module 2 — Sakshi)

Models were trained and evaluated on 634 verified CGWB physicochemical samples using a Stratified 80/20 train/test split with 5-Fold Stratified Cross-Validation:

| Model | 5-Fold CV Accuracy (Mean $\pm$ Std) | Test Accuracy | Test Precision | Test Recall (Potable) | Test Recall (Non-Potable) | Test F1 Score | Test Balanced Accuracy |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Dummy Baseline** | $54.43\% \pm 2.69\%$ | 44.88% | 37.74% | 35.09% | 52.86% | 0.3636 | 0.4397 |
| **K-Nearest Neighbors** | $89.94\% \pm 1.70\%$ | 86.61% | 82.26% | 89.47% | 84.29% | 0.8571 | 0.8688 |
| **Decision Tree** | $99.21\% \pm 1.58\%$ | 99.21% | 98.28% | 100.0% | 98.57% | 0.9913 | 0.9929 |
| **Gaussian Naive Bayes** | $76.72\% \pm 3.63\%$ | 73.23% | 62.64% | 100.0% | 51.43% | 0.7703 | 0.7571 |
| **Random Forest** | $98.22\% \pm 1.71\%$ | 97.64% | 95.00% | 100.0% | 95.71% | 0.9744 | 0.9786 |
| **XGBoost Classifier** | **$98.81\% \pm 1.46\%$** | **100.0%** | **100.0%** | **100.0%** | **100.0%** | **1.0000** | **1.0000** |

---

### 3. Pune Road Network Pathfinding Benchmarks (Module 4 — Vedangi)

Benchmarked on the 170,253-node directed Pune OpenStreetMap road network across five real test pairs:

| Algorithm | Success Rate | Average Distance (m) | Average Edges (Hops) | Average Expanded Nodes | Average Latency (ms) | Operational Characteristics |
|:---|:---:|:---:|:---:|:---:|:---:|:---|
| **A\* Search** | **5/5 (100%)** | **5,088.74 m** | 14.2 | 350.2 | 1.84 ms | **Distance-Optimal**. Consistently produces the shortest true road route. |
| **Bidirectional Search** | **5/5 (100%)** | 5,821.52 m | **9.4** | **77.0** | **0.16 ms** | **Low-Expansion Winner**. Simultaneous two-way exploration minimizes search space. |
| **Breadth First Search (BFS)** | **5/5 (100%)** | 5,821.52 m | **9.4** | 241.8 | 0.23 ms | **Hop-Optimal**. Finds path with minimum road segments (unweighted). |
| **Greedy Best-First (GBFS)** | **5/5 (100%)** | 5,477.07 m | 14.4 | 19.4 | 0.11 ms | Heuristic-driven; fast but non-optimal. |
| **IDDFS** | 4/5 (80%) | 5,278.79 m | 7.0 | 1,595.2 | 1.51 ms | Depth-bounded ($d \le 25$). Succeeded on pairs 1–4; pair 5 required $d = 32$. |
| **Depth First Search (DFS)** | 5/5 (100%) | 1,141,240.03 m | 3,561.0 | 49,401.0 | 57.63 ms | Uninformed baseline; explores circuitous non-optimal trajectories. |

---

<a id="project-structure"></a>
## 📂 Project Structure

```text
AquaSetu-AI/
├── backend/                             # Production FastAPI Backend Application
│   ├── app/
│   │   ├── main.py                     # FastAPI application factory & lifespan startup loader
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── api_router.py       # Central v1 endpoint router mounting all 4 sub-routers
│   │   │       └── endpoints/
│   │   │           ├── regression.py   # Module 1: Groundwater Level prediction endpoints
│   │   │           ├── classification.py # Module 2: Water Quality & District Coverage endpoints
│   │   │           ├── spatial.py      # Module 3: Nearest Well Spatial Search endpoints
│   │   │           └── routing.py      # Module 4: Pune Road Network Routing endpoints
│   │   ├── core/
│   │   │   └── config.py               # Pydantic BaseSettings & cross-platform path resolution
│   │   ├── schemas/                    # Pydantic v2 request & response validation models
│   │   │   ├── regression.py           # Request, response, and EvaluationContext models
│   │   │   ├── classification.py       # Request, response, and ExceededParameter models
│   │   │   ├── spatial.py              # Request, response, and WellLocationItem models
│   │   │   └── routing.py              # Request, response, and SearchAlgorithm enum
│   │   └── services/                   # Core business and machine learning inference logic
│   │       ├── regression_service.py   # KNN (k=7) predictor & 65k historical feature lookups
│   │       ├── classification_service.py # XGBoost classifier & BIS IS 10500:2012 compliance engine
│   │       ├── spatial_service.py      # 4,381 well locations index & KDTree Haversine search
│   │       └── routing_service.py      # 170k-node Pune OSM graph & 6 pathfinding algorithms
│   ├── cache/
│   │   └── pune_road_network_cached.joblib # Serialized compressed binary graph cache (10.17 MB)
│   ├── scripts/
│   │   └── build_graph_cache.py        # Standalone cache regeneration & route parity script
│   ├── tests/
│   │   ├── __init__.py
│   │   └── test_api_endpoints.py       # Comprehensive Pytest suite covering all 4 endpoints
│   ├── .env.example                    # Environment variable template with artifact paths
│   ├── requirements.txt                # Pinned backend Python dependencies (scikit-learn==1.6.1)
│   └── README.md                       # Backend technical documentation
│
├── frontend/                            # Modern React 19 Single-Page Web Application
│   ├── public/
│   │   ├── favicon.svg                 # Application browser icon
│   │   └── icons.svg                   # Vector icon symbols
│   ├── src/
│   │   ├── assets/                     # Static UI assets and banners
│   │   │   └── hero.png                # Hero dashboard illustration
│   │   ├── components/                 # Reusable React UI components
│   │   │   ├── Header.tsx              # Top header bar with quick navigation & mobile trigger
│   │   │   ├── MaharashtraMap.tsx      # Interactive 33-district Maharashtra SVG GIS map
│   │   │   ├── MapHelper.ts            # Leaflet custom SVG marker pin factories
│   │   │   ├── Navbar.tsx              # Navigation bar with active tab indicators
│   │   │   └── Sidebar.tsx             # Collapsible environmental left sidebar
│   │   ├── pages/                      # 8 Top-level application viewports
│   │   │   ├── AboutPage.tsx           # Technical architecture and data integrity statements
│   │   │   ├── ClassificationPage.tsx  # 11-ion water potability testing & BIS compliance panel
│   │   │   ├── DashboardOverview.tsx   # System KPI metric cards & module overview cards
│   │   │   ├── MapIntelligencePage.tsx # Maharashtra statewide GIS potability map
│   │   │   ├── RegressionPage.tsx      # Groundwater prediction (Historical & Scenario modes)
│   │   │   ├── ReportsPage.tsx         # 4 State water resource audit reports
│   │   │   ├── RoutingPage.tsx         # Pune directed road network 6-algorithm pathfinding
│   │   │   └── SpatialSearchPage.tsx   # Statewide 33-district nearest-well interactive map
│   │   ├── services/
│   │   │   └── api.ts                  # Typed client service communicating with backend
│   │   ├── App.css                     # Universal layout and styling overrides
│   │   ├── App.tsx                     # Main layout, view router & footer
│   │   ├── index.css                   # Tailwind CSS v4 directives & root theme variables
│   │   └── main.tsx                    # React DOM entry point
│   ├── index.html                      # HTML5 application shell
│   ├── package.json                    # Frontend dependencies and npm scripts
│   ├── tsconfig.json                   # TypeScript project configuration
│   └── vite.config.ts                  # Vite bundler configuration with Tailwind plugin
│
├── audit/                               # Research Source Code, Notebooks & Model Artifacts
│   ├── ragini_regression/              # Module 1: Groundwater Level Regression research
│   │   └── 01_Ragini_Regression/
│   │       ├── clean_data/             # Cleaned historical groundwater and rainfall datasets
│   │       ├── models/                 # Serialized joblib pipelines (Exp A & Exp B KNN/XGB)
│   │       ├── notebooks/              # Jupyter research and modeling notebooks
│   │       ├── plots/                  # Diagnostic time-series, boxplots, and scatter charts
│   │       └── README.md               # Ragini's experimental methodology & CV evaluation audit
│   ├── sakshi_classification/          # Module 2: Water Quality Classification research
│   │   └── project_aiml/
│   │       ├── data/                   # Raw CGWB chemical datasets & simulated test sets
│   │       ├── models/                 # Serialized water_quality_model.pkl artifact
│   │       ├── notebooks/              # Jupyter water quality research notebooks
│   │       ├── reports/                # Model comparison and BIS evaluation CSV summaries
│   │       └── src/                    # Feature extraction and training pipelines
│   ├── vedangi_geographical_search/    # Modules 3 & 4: Spatial Search & Routing research
│   │   └── AquaGuard_AI1/
│   │       └── vedangi_search_module/
│   │           ├── processed_data/     # groundwater_locations.csv & pune_location_node_snap.csv
│   │           ├── pune_road_network.graphml # Original raw 199.5 MB OpenStreetMap GraphML
│   │           ├── outputs/            # 5-pair benchmark summary tables & comparison charts
│   │           └── AI_Search_Algorithms.ipynb # Notebook exploring all 6 search algorithms
│   └── test_modules.py                 # Automated verification test script across all modules
│
├── .gitattributes                      # Git LFS & line ending attributes
├── .gitignore                          # Git ignored patterns
└── README.md                           # Master project documentation
```

---

<a id="installation-and-setup"></a>
## 💻 Installation and Setup

Follow these exact local setup instructions for Windows PowerShell:

### Prerequisites
- **Python**: Version **3.10.x** or **3.11.x** (64-bit recommended; *ensures serialization compatibility with scikit-learn 1.6.1 model artifacts*)
- **Node.js**: Version **18.x+** or **20.x+** (with `npm`)
- **Git**: Installed and configured

---

### Step 1: Clone the Repository

Open a **Windows PowerShell** terminal:

```powershell
git clone https://github.com/Ragini-telange/AquaGuard-AI.git AquaSetu-AI
cd AquaSetu-AI
```

---

### Step 2: Backend Setup & Launch

1. Navigate to the backend directory:
   ```powershell
   cd backend
   ```

2. Create a Python virtual environment:
   ```powershell
   python -m venv .venv
   ```

3. Activate the virtual environment:
   ```powershell
   .\.venv\Scripts\Activate.ps1
   # If execution policy blocks script execution:
   # Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   ```

4. Install the pinned backend dependencies:
   ```powershell
   pip install -r requirements.txt
   ```

5. Configure backend environment variables:
   ```powershell
   Copy-Item .env.example .env
   ```
   *The default paths in `.env.example` automatically resolve relative to the repository root.*

6. Start the FastAPI backend server:
   ```powershell
   python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
   ```

*Upon startup, the lifespan loader initializes all four domain services and loads the pre-cached graph in ~7.0 seconds. The backend will be accessible at `http://127.0.0.1:8000`.*

---

### Step 3: Frontend Setup & Launch

Open a **second Windows PowerShell terminal** (keep the backend server running in the first terminal):

1. Navigate to the frontend directory:
   ```powershell
   cd AquaSetu-AI\frontend
   ```

2. Install frontend dependencies:
   ```powershell
   npm install
   ```

3. *(Optional)* Configure the backend API URL:
   By default, `frontend/src/services/api.ts` connects to `http://localhost:8000`. To customize, create a `.env` file in the `frontend` folder:
   ```env
   VITE_API_BASE_URL=http://localhost:8000
   ```

4. Start the Vite development server:
   ```powershell
   npm run dev
   ```

*The Vite server will launch and display the local URL, typically `http://localhost:5173`.*

---

### Step 4: Open Application and Documentation

Open your browser and navigate to:

| Interface | URL | Purpose |
|:---|:---|:---|
| **AquaSetu AI Web Interface** | [http://localhost:5173](http://localhost:5173) | Interactive React 19 single-page dashboard |
| **Interactive API Documentation** | [http://localhost:8000/docs](http://localhost:8000/docs) | Interactive Swagger UI testing console |
| **Structured OpenAPI Reference** | [http://localhost:8000/redoc](http://localhost:8000/redoc) | ReDoc structured API reference |
| **System Health Endpoint** | [http://localhost:8000/api/v1/health](http://localhost:8000/api/v1/health) | Live JSON health check for all 4 services |

---

### Step 5: (Optional) Run Integration Tests

Verify that all four machine learning models, spatial search trees, and road routing algorithms execute properly:

```powershell
cd AquaSetu-AI\backend
pytest tests/test_api_endpoints.py -v
```

---

<a id="api-documentation"></a>
## 📡 API Documentation

AquaSetu AI exposes a fully documented, versioned RESTful API under `/api/v1`.

### Endpoints Summary

| Method | Endpoint | Module Owner | Purpose | Key Inputs | Expected Response Summary |
|:---:|:---|:---:|:---|:---|:---|
| `GET` | `/` | System | Service discovery and status | None | JSON with app name, status (`"online"`), and version |
| `GET` | `/api/v1/health` | System | Live diagnostic health check | None | JSON with status (`"healthy"`) and boolean status for all 4 services |
| `POST` | `/api/v1/predict/water-level` | **Ragini** | Predict groundwater depth in $\text{m BGL}$ | `mode` (`"historical_lookup"` or `"custom_scenario"`), `well_id`, `prediction_date`, OR 16 scenario features | Predicted depth ($\text{m BGL}$), well depth, effective water column ($\text{m}$), historical actual, error |
| `GET` | `/api/v1/regression/wells` | **Ragini** | List CGWB monitoring wells | `district` (optional), `limit` (optional) | Array of wells with coordinates, block, village, and depth |
| `GET` | `/api/v1/regression/wells/{well_id}` | **Ragini** | Get well details & historical series | `well_id` (path parameter) | Well metadata and quarterly historical observation list |
| `GET` | `/api/v1/regression/districts` | **Ragini** | List districts in regression repository | None | Alphabetical list of unique Maharashtra district names |
| `POST` | `/api/v1/classify/water-potability` | **Sakshi** | Classify water potability & check BIS limits | 11 physicochemical ion concentrations (`pH`, `EC`, `TDS` optional, `Hardness`, etc.) | Potability code ($0/1$), label, class probabilities, itemized BIS limit exceedance list |
| `GET` | `/api/v1/classification/district-coverage` | **Sakshi** | Statewide 33-district potability coverage | None | 33-district summary with coordinates, tested samples, dominant classification, and verified stations |
| `POST` | `/api/v1/spatial/nearest-well` | **Vedangi** | Statewide nearest-well spatial search | `latitude`, `longitude`, `max_results` ($1-50$), `filter_district` (optional) | $k$-nearest wells sorted by Haversine distance with Pune road snap node IDs |
| `GET` | `/api/v1/spatial/locations` | **Vedangi** | List statewide well locations | `district` (optional), `limit` (optional) | Array of 4,381 location records with coordinates and snap details |
| `GET` | `/api/v1/spatial/districts` | **Vedangi** | List districts in spatial repository | None | Alphabetical list of all 33 Maharashtra districts |
| `POST` | `/api/v1/routing/pune` | **Vedangi** | Directed road network pathfinding | `start_node_id`, `target_node_id`, `algorithm`, `max_depth` (for IDDFS) | Route success, distance ($\text{m}$ and $\text{km}$), edge count, expanded nodes, latency, geometry polyline |

---

### Sample API Requests & Responses

#### 1. Predict Groundwater Level (`POST /api/v1/predict/water-level`)

**Request Payload (Historical Lookup Mode):**
```json
{
  "mode": "historical_lookup",
  "well_id": "W153803073591301",
  "prediction_date": "2024-05-15"
}
```

**Response Payload:**
```json
{
  "mode": "historical_lookup",
  "well_id": "W153803073591301",
  "prediction_date": "2024-05-15",
  "model_used": "7. KNN Regressor (k=7)",
  "predicted_water_level_m_bgl": 9.42,
  "well_depth_m": 12.0,
  "effective_water_column_m": 2.58,
  "historical_actual_m_bgl": 9.85,
  "absolute_error_m": 0.43,
  "features_used": {
    "Lag_1": 8.7,
    "Lag_2": 9.1,
    "Lag_4": 9.5,
    "Rain_Prior_30d": 12.4,
    "Rain_Prior_60d": 45.2,
    "Rain_Prior_90d": 110.0,
    "Rain_Prior_180d": 350.0,
    "Season": "Pre-Monsoon",
    "District Name": "Sindhudurg"
  },
  "evaluation_context": {
    "test_r2": 0.7766,
    "test_mae_m": 1.3247,
    "test_rmse_m": 1.9295,
    "cv_r2_mean": 0.711,
    "cv_rmse_mean_m": 1.9066,
    "selection_basis": "Decisive Winner across all TimeSeriesSplit Cross-Validation Metrics"
  }
}
```

#### 2. Classify Water Potability (`POST /api/v1/classify/water-potability`)

**Request Payload (TDS Omitted to trigger $0.64 \times \text{EC}$ fallback):**
```json
{
  "pH": 7.2,
  "Electrical_Conductivity": 600.0,
  "Total_Hardness": 180.0,
  "Calcium": 50.0,
  "Magnesium": 25.0,
  "Chloride": 140.0,
  "Sulphate": 90.0,
  "Iron": 0.1,
  "Bicarbonate": 200.0,
  "Sodium": 45.0
}
```

**Response Payload:**
```json
{
  "potability_code": 1,
  "potability_label": "Potable",
  "probability_potable": 0.9412,
  "probability_non_potable": 0.0588,
  "confidence_score": 0.9412,
  "standards_basis": "BIS IS 10500:2012 Drinking Water Specification",
  "exceeded_parameters": [],
  "input_tds_calculated": true,
  "regulatory_advisory": "Advisory: Model outputs reflect statistical classification against BIS IS 10500:2012 physicochemical limits. They do not replace comprehensive certified microbiological and toxicological laboratory testing."
}
```

#### 3. Spatial Nearest Well Search (`POST /api/v1/spatial/nearest-well`)

**Request Payload:**
```json
{
  "latitude": 18.5204,
  "longitude": 73.8567,
  "max_results": 2
}
```

**Response Payload:**
```json
{
  "query_coords": {
    "latitude": 18.5204,
    "longitude": 73.8567
  },
  "total_found": 2,
  "filter_district": null,
  "nearest_wells": [
    {
      "location_id": 312,
      "district": "Pune",
      "block": "HAVELI",
      "village": "Shivajinagar",
      "latitude": 18.5312,
      "longitude": 73.8445,
      "distance_km": 1.74,
      "well_ids": ["W183100073510001"],
      "num_wells": 1,
      "pune_road_node_id": 2542090919,
      "snap_distance_m": 42.15
    }
  ],
  "coverage_note": "Statewide spatial nearest-neighbor search across all 33 Maharashtra districts (4,381 well locations)."
}
```

#### 4. Directed Road Routing (`POST /api/v1/routing/pune`)

**Request Payload:**
```json
{
  "start_node_id": 12788595845,
  "target_node_id": 12788595830,
  "algorithm": "A*"
}
```

**Response Payload:**
```json
{
  "success": true,
  "algorithm": "A*",
  "start_node_id": 12788595845,
  "target_node_id": 12788595830,
  "total_distance_m": 227.06,
  "total_distance_km": 0.227,
  "edge_count": 5,
  "expanded_nodes": 12,
  "execution_time_ms": 0.04,
  "route_node_ids": [12788595845, 12788595840, 12788595835, 12788595832, 12788595831, 12788595830],
  "route_geometry": [
    [17.981245, 74.912340],
    [17.981410, 74.912480],
    [17.981550, 74.912620],
    [17.981700, 74.912750],
    [17.981820, 74.912880],
    [17.981950, 74.913010]
  ],
  "error_message": null,
  "network_scope": "Strictly Pune District Road Network (170,253 nodes). Routing outside Pune is not supported."
}
```

---

<a id="screenshots"></a>
## 📸 Screenshots

> [!NOTE]
> Application UI screenshots are currently being curated for documentation. Capture the live browser viewports from [http://localhost:5173](http://localhost:5173) and place the `.png` files in `assets/screenshots/` using the exact relative paths below.

| Viewport | Relative Path Placeholder | Description |
|:---|:---|:---|
| **Executive Dashboard** | `assets/screenshots/01-dashboard.png` | Comprehensive overview showing system KPI cards (65,738 records, 3,737 wells), quick action navigation, and backend health status. |
| **Maharashtra Map Intelligence** | `assets/screenshots/02-map-intelligence.png` | Interactive 33-district Maharashtra SVG choropleth map showing potability breakdown and verified monitoring stations. |
| **Groundwater Regression View** | `assets/screenshots/03-regression.png` | Historical well lookup and custom scenario simulation panels with effective water column metric and 16-feature inspection. |
| **Water Quality Testing View** | `assets/screenshots/04-classification.png` | 11 physicochemical ion input fields, potability verdict badge, class probability gauge, and itemized BIS IS 10500:2012 limit exceedance table. |
| **Statewide Spatial Search View** | `assets/screenshots/05-spatial.png` | Leaflet map viewport displaying nearest candidate wells across 33 districts with Haversine distance and Pune road snap node IDs. |
| **Pune Road Network Routing View** | `assets/screenshots/06-routing.png` | Directed road pathfinding on the 170k-node Pune network showing rendered blue route polyline, start/target pins, and algorithm comparison metrics. |

---

<a id="deployment-status"></a>
## 🌐 Deployment Status

- **Current Status**: **Fully Developed & Verified Locally**.
- **Live URL**: There is currently **no public live website URL** deployed. The platform runs entirely on local development environments (`localhost:8000` for backend, `localhost:5173` for frontend).
- **Intended Production Deployment Arrangement**:
  - **Frontend Client**: Designed for zero-configuration static edge deployment on **Vercel** or Netlify with `VITE_API_BASE_URL` pointing to the cloud backend.
  - **Backend API**: Intended for containerized cloud deployment on **Google Cloud Run**, AWS EC2, or Render using a Docker container with:
    - Multi-stage Python 3.10 / 3.11 image.
    - Persistent volume or cloud storage mounting for model artifacts and the 10.17 MB compressed binary graph cache (`pune_road_network_cached.joblib`).
    - Configured CORS whitelist origins in `.env` matching the production Vercel frontend domain.

---

<a id="team-contributions"></a>
## 👥 Team Contributions

AquaSetu AI was engineered by a three-member research team:

| Contributor | Domain Ownership | Core Technical Contributions |
|:---|:---|:---|
| **Ragini Telange**<br />([@Ragini-telange](https://github.com/Ragini-telange)) | **Module 1 Lead**<br />*Groundwater Level Prediction & Full-Stack System Architecture* | • Curated and cleaned 631,973 CGWB monitoring records (1970–2025) and 121,904 daily rainfall records.<br />• Designed 16 strict past-only engineered features (autoregressive lags $t-1, t-2, t-4$, rolling stats, cyclical month encoding, and 30d/60d/90d/180d antecedent rainfall accumulators).<br />• Evaluated 10 regression models across 5 expanding-window TimeSeriesSplit cross-validation folds.<br />• Engineered the production distance-weighted KNN ($k=7$) pipeline ($R^2 = 0.7766$, $\text{RMSE} = 1.9295\text{ m}$).<br />• Built the full-stack FastAPI asynchronous backend architecture, CORS configuration, Pydantic schemas, and React 19 UI integration. |
| **Sakshi** | **Module 2 Lead**<br />*Water Quality Potability Classification* | • Curated physicochemical water quality datasets spanning 11 ion parameters.<br />• Trained and tuned gradient boosted decision trees (XGBoost) achieving $98.81\% \pm 1.46\%$ 5-fold CV accuracy and $100\%$ test accuracy.<br />• Integrated automated compliance auditing against Bureau of Indian Standards (BIS IS 10500:2012) acceptable drinking limits.<br />• Engineered the domain-specific conversion fallback equation ($\text{TDS} = 0.64 \times \text{EC}$). |
| **Vedangi** | **Modules 3 & 4 Lead**<br />*Geographical Search & Road Routing Optimization* | • Curated 4,381 verified groundwater well locations across all 33 Maharashtra districts.<br />• Constructed the 2D $k\text{-d Tree}$ spatial search engine with spherical Haversine distance calculations ($< 1\text{ ms}$ retrieval).<br />• Processed the directed OpenStreetMap road network of Pune District (170,253 nodes, 409,399 edges).<br />• Implemented and benchmarked six graph pathfinding algorithms (A\*, Bidirectional, BFS, Greedy Best-First, IDDFS, DFS).<br />• Pre-snapped 252 Pune well sites to road network nodes and generated the 10.17 MB compressed binary graph cache. |

---

<a id="limitations-and-future-scope"></a>
## ⚠️ Limitations & Future Scope

### Realistic Limitations
1. **Historical Data Dependency**: Machine learning predictions are contingent on the accuracy, reporting frequency, and spatial coverage of Central Ground Water Board (CGWB) monitoring records.
2. **Antecedent Rainfall Timeframe**: Merged rainfall feature engineering is anchored to the 2021–2025 daily rainfall dataset. Predictions outside this window rely on user-provided scenario rainfall accumulators.
3. **Groundwater Depth vs. Water Volume**: The regression model forecasts **depth to the water table ($\text{m BGL}$)**. It does not measure total aquifer volume, hydrogeological storativity, or guaranteed borehole water discharge.
4. **Physicochemical vs. Microbiological Potability**: The classification engine evaluates 11 inorganic physicochemical parameters against BIS IS 10500:2012. It does not replace microbiological, virological, or toxic heavy-metal laboratory assays.
5. **Geographic Routing Scope**: Directed road network pathfinding is currently bounded strictly to Pune District (170,253 nodes). Routing outside Pune District returns standard HTTP 404/422 responses.

### Planned Future Enhancements
- [ ] **Real-Time IoT Telemetry Integration**: Ingesting automated telemetry from Digital Water Level Recorders (DWLR) installed across Maharashtra.
- [ ] **Statewide Road Graph Caching**: Expanding the OpenStreetMap directed road graph cache from Pune District to encompass all 36 administrative districts of Maharashtra.
- [ ] **Deep Sequence Modeling**: Benchmarking Long Short-Term Memory (LSTM) and Temporal Fusion Transformers (TFT) for multi-year aquifer drought forecasting.
- [ ] **Hydrogeological Kriging Contours**: Generating live GIS spatial heatmaps and 2D Voronoi polygons of aquifer depletion zones across rural talukas.
- [ ] **Progressive Web App (PWA) with Offline Caching**: Enabling offline field data entry for groundwater survey officers in rural areas with low network connectivity.
- [ ] **Capacitated Vehicle Routing (CVRP)**: Extending point-to-point road routing into multi-stop fleet optimization for emergency water tanker dispatch.

---

<a id="license"></a>
## 📄 License

This project is developed as an academic and engineering research initiative. It is made available for educational, evaluation, and research purposes.

<div align="center">

---

<sub>Developed by **Ragini Telange**, **Sakshi**, and **Vedangi** &bull; AquaSetu AI Platform.</sub>

</div>
