# Trajectory Analysis Toolkit

A Python-based framework for **trajectory visualization, preprocessing, similarity analysis, and spatial querying**.  

This project demonstrates how to handle large collections of movement data by combining classical algorithms, efficient spatial indexing, and meaningful visualizations.

---

## ✨ Features

### 1. **Visualization**
- **Animated playback** of multiple trajectories using their real timestamps.
- Distinct colors for each trajectory.
- Useful for visually inspecting movement patterns over time.

Example:  
![trajectories](https://github.com/user-attachments/assets/e3802ae2-f3a4-4e7c-b70b-5d42755c881d)


---

### 2. **Preprocessing – Data Reduction**

Raw trajectory datasets can be large and redundant.  
We use two classic algorithms to simplify them while retaining the key geometric shape:

#### **Douglas–Peucker Algorithm**  
Recursively splits a trajectory and removes intermediate points whose perpendicular distance to the segment is below a threshold (`epsilon`).  
- Pros: Preserves key turning points.  
- Cons: May distort temporal consistency.

#### **Sliding-Window Algorithm**  
Maintains a window of consecutive points and extends it while the maximum deviation from the line is below `epsilon`.  
- Pros: Efficient for streaming or ordered data.  
- Cons: May be sensitive to noise.

Example comparison:  
<img width="1440" height="792" alt="reduction" src="https://github.com/user-attachments/assets/0d3876c1-7481-4b56-aeb9-c8a55fa5614b" />

---

### 3. **Distance Measures Between Trajectories**

Quantifying trajectory similarity is essential for clustering, retrieval, or anomaly detection:

#### **Closest-Pair Distance (CPD)**  
Finds the minimum Euclidean distance between any two points belonging to two different trajectories.  
- Measures proximity but ignores the sequence of points.  

#### **Dynamic Time Warping (DTW)**  
Aligns two trajectories by stretching/compressing the time axis to minimize cumulative distance between matched points.  
- Captures both spatial and temporal similarities.  
- Useful when trajectories have different sampling rates or speeds.

---

### 4. **Spatial Indexing with R-Tree**

An **R-Tree** is a balanced tree structure for indexing multi-dimensional spatial objects.  
Here, each trajectory point is indexed by its `(x, y)` coordinates to allow:  
- Fast range queries.  
- Significant performance improvement over brute-force search for large datasets.

---

### 5. **Trajectory Querying**

Find all trajectories that intersect a **circular query region**:
- **With R-Tree** → logarithmic-time lookups for large datasets.  
- **Without R-Tree** → full scan of all points (for benchmarking).  

Example:  
<img width="1440" height="792" alt="query" src="https://github.com/user-attachments/assets/9784c15f-31c3-4ddf-9aa0-e36b8aedb097" />

---

## 📂 Project Structure

```

TrajectoryAnalysis/
│
├── Trajectories\_dataset/         # Example trajectory files (.txt)
│   ├── extractedTrace1.txt
│   ├── extractedTrace2.txt
│   └── ...
│
├── main.py                       # Entry point – run analysis & visualization
├── functions\_template.py         # Core algorithms (reduction, distance, query)
├── utils.py                      # Import, plotting, animation utilities
├── trajectory.py                 # Trajectory class
├── point.py                      # Point class with coordinates & timestamp
├── region.py                     # Circular query region class
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation

```

---

## 📊 Example Dataset
Each trajectory file contains lines in the format:
```

X\_coordinate   Y\_coordinate   Date   Time   ...

```
Example (`extractedTrace1.txt`):
```

0.0014788576577  0.0037183030576  2000-01-01  01:09:13
0.0014788576577  0.0037183030576  2000-01-01  01:09:14
...

````

---

## ⚙️ Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/TrajectoryAnalysis.git
cd TrajectoryAnalysis
````

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the main script

```bash
python main.py
```

This will:

1. Import the dataset.
2. Visualize all trajectories as an animation.
3. Apply both reduction algorithms and compare results.
4. Compute trajectory similarity with CPD and DTW.
5. Perform spatial queries with and without R-Tree, comparing runtimes.
6. Visualize query results.

---

## 📚 Algorithms Overview

| Algorithm                 | Purpose                                            | Key Idea                                                    |
| ------------------------- | -------------------------------------------------- | ----------------------------------------------------------- |
| **Douglas–Peucker**       | Reduce trajectory points while preserving shape.   | Recursively split and remove points close to line segments. |
| **Sliding-Window**        | Sequentially reduce points in order of occurrence. | Keep adding points while deviation ≤ threshold.             |
| **Closest-Pair Distance** | Measure proximity of two trajectories.             | Find min Euclidean distance among all point pairs.          |
| **Dynamic Time Warping**  | Compare trajectories with temporal shifts.         | Align sequences to minimize cumulative distance.            |
| **R-Tree Spatial Index**  | Speed up spatial queries.                          | Store points in bounding boxes in a balanced tree.          |

---

## 👥 Contributors

* **Ahmed Aly**
* Anastasia Igitova
* Nouran Armanazi

---
