# Landmine Pattern Prediction Using Machine Learning

## 📌 Project Overview

Landmine Pattern Prediction is a machine learning-based project that analyzes historical geographical landmine locations using latitude and longitude coordinates to identify spatial patterns and predict potential future locations.

The project uses geographical distance and directional analysis to understand the spatial distribution of landmines. It also provides map-based visualization to represent historical and predicted locations, supporting safer landmine detection and risk assessment.

## 🎯 Objectives

- Analyze historical landmine location data.
- Identify spatial patterns using geographical coordinates.
- Calculate distances between consecutive locations using the Haversine formula.
- Calculate bearing angles to understand directional movement.
- Predict potential future landmine locations.
- Visualize actual and predicted locations on an interactive map.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Folium
- Matplotlib
- Haversine Distance Calculation
- Geographical Coordinate Analysis

## 📂 Project Structure

```text
Landmine-Pattern-Prediction/
│
├── Datasets1.csv
├── Distances.csv
├── Angles.csv
├── Training_Features.csv
├── Training_Targets.csv
├── Model_Distance.pkl
├── Model_Angle.pkl
├── pattern.csv
├── distances_angles.csv
├── landmine_prediction_map.html
├── main.py
├── requirements.txt
└── README.md
```

*Update the filenames according to the files included in your final repository.*

## ⚙️ Methodology

### 1. Data Collection
Historical landmine location data containing latitude and longitude coordinates is collected from CSV files.

### 2. Data Preprocessing
- Load geographical datasets.
- Extract latitude and longitude values.
- Organize location sequences.
- Prepare data for spatial analysis.

### 3. Distance Calculation
The Haversine formula is used to calculate geographical distances between consecutive coordinates.

### 4. Bearing Angle Calculation
Bearing angles are calculated to identify the direction between geographical points.

### 5. Pattern Analysis and Prediction
Historical location sequences are analyzed to identify recurring spatial patterns and estimate subsequent locations.

### 6. Map Visualization
Folium is used to visualize geographical locations and predicted points on an interactive map.

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Landmine-Pattern-Prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Landmine-Pattern-Prediction
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Project

```bash
python main.py
```

*Replace `main.py` with your actual entry-point filename if different.*

## 📊 Expected Output

- Analysis of historical geographical coordinates.
- Distance and bearing calculations.
- Predicted future geographical coordinates.
- Interactive map displaying historical and predicted locations.

## 🔮 Future Enhancements

- Integration of advanced machine learning and deep learning models.
- Improved spatial pattern recognition.
- Integration with real-time GPS and GIS systems.
- Development of a user-friendly graphical interface.
- Enhanced prediction validation using additional geographical datasets.

## 👩‍💻 Project Domain

Machine Learning | Geospatial Analysis | Predictive Analytics | Data Visualization

## ⚠️ Disclaimer

This project is an academic research prototype. Predicted locations are experimental estimates and must not be used for operational landmine detection, clearance, or safety decisions. Real-world applications require validated datasets, rigorous testing, and qualified expert supervision.
