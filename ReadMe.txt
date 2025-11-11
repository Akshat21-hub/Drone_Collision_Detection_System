# 🚁 Drone Collision Detection and Visualization

### 🔗 **Live Demo:** [Click here to view the running web app](https://claude.ai/public/artifacts/8cd3759e-8d17-445b-bcca-5337b48e1a98)

---

## 📘 Project Overview

This project simulates **multiple autonomous drones** flying through a 2D airspace and visually detects **possible mid-air collisions** between their paths.  
A **sweep line algorithm** dynamically scans the space to identify intersection points where two drone paths overlap — highlighting potential collisions in real time.

The simulation includes:
- Real-time drone movement visualization  
- Collision detection using line segment intersection logic  
- Sweep line-based scanning  
- Visual markers at intersection points  
- Clean and interactive web interface

---

## 🧠 Algorithm & DSA Concepts

The core logic is based on **Computational Geometry** and **Sweep Line Algorithms** — key topics in advanced DSA.

**Key Steps:**
1. Each drone’s flight path is represented as a series of line segments.  
2. The program checks all segment pairs for intersections using the **Counter Clockwise (CCW)** test and **line intersection equations**.  
3. The **sweep line** moves across the 2D space (like a radar), and intersections that fall under the sweep are highlighted.  
4. Collision events between drone pairs are displayed with their coordinates.

**Important DSA Concepts Used:**
- Geometry primitives: points, segments  
- Orientation (CCW test)  
- Line segment intersection detection  
- Event handling using sweep line traversal  
- Time-based animation frames for simulation

---

## ⚙️ Technologies Used
- **Python**  
- **Plotly + Dash / Streamlit (for visualization)**  
- **NumPy** (for numerical computation)  
- **Matplotlib (original simulation)**  

---

## 🚀 How to Run Locally
```bash
# Clone this repository
git clone https://github.com/yourusername/drone-collision-visualizer.git

# Navigate into the folder
cd drone-collision-visualizer

# Install dependencies
pip install -r requirements.txt

# Run the app (for Dash)
python app.py
