# 📡 Network Analysis of the LastFM Asia Dataset

A comprehensive analysis of the **LastFM Asia** social network using NetworkX, comparing real-world network behavior with classical synthetic models and performing centrality analysis.

---

## 📁 Dataset

| File | Description |
|------|-------------|
| `lastfm_asia_edges.csv` | Edges between users + optional edge attributes |
| `lastfm_asia_target.csv` | Node IDs + user attributes |

Both files must be placed in the project directory.

---

## 🛠 Technologies Used

- **Python 3**
- **NetworkX**
- **NumPy**
- **Pandas**
- **Matplotlib**

---

## 📌 Project Overview

This project performs:

- Construction of a real-world network from CSV data  
- Visualization of the network  
- Generation of three synthetic networks:  
  - Erdős–Rényi (ER)  
  - Barabási–Albert (BA)  
  - Watts–Strogatz (WS)  
- Structural metrics comparison  
- Degree distribution analysis  
- Ranking of synthetic networks to find the closest match  
- Betweenness centrality computation  
- Identification of the top influential nodes  

---

## 🏗️ 1. Loading and Building the Network

The script loads the two CSV files and builds a NetworkX graph:

- Nodes are added with attributes from `lastfm_asia_target.csv`
- Edges are added with attributes from `lastfm_asia_edges.csv`


## 🎨 2. Network Visualization
A spring (force-directed) layout is used:

nx.draw(G, pos, with_labels=False, node_size=2, alpha=0.7)
This allows seeing the cluster structure and overall topology.

## 🔬 3. Synthetic Network Models
Three synthetic graphs are generated to match the size and approximate density of the real network:

Model	Description
Erdős–Rényi (ER)	Random connection probability model
Barabási–Albert (BA)	Scale-free preferential attachment
Watts–Strogatz (WS)	Small-world rewiring model

All statistics (nodes and edges) are printed for verification.

## 📊 4. Network Metrics Computed
A custom function computes key structural metrics:

Metric	Description
Clustering Coefficient	Average local clustering
Global Efficiency	Information exchange efficiency
Density	Edge density
Avg Path Length	Shortest path distance
Assortativity	Degree correlation

Disconnected graphs are safely handled by extracting the largest connected component.

A comparison table is generated using pandas.

## 📉 5. Degree Distribution Comparison
A log–log plot compares degree distributions of:

Real network

ER

BA

WS

This helps identify scale-free or small-world patterns.

## 🏆 6. Ranking the Synthetic Models
A robust ranking function evaluates similarity to the real network based on:

Clustering

Density

Path Length

Assortativity

NaNs are handled gracefully.

## ⭐ 7. Betweenness Centrality
Betweenness centrality is computed for:

The real-world network

The best matching synthetic network (with sampling for efficiency)

Top 10 nodes are printed with full precision.

## ▶️ Running the Project
Install dependencies:

pip install pandas numpy networkx matplotlib
Run the script:


python your_script.py
Make sure these files are present:
./lastfm_asia_edges.csv
./lastfm_asia_target.csv
