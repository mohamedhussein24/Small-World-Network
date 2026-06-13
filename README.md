# Small World Networks Analysis

A comprehensive implementation and analysis of the **Watts-Strogatz Small-World Model** and a comparison with a real-world scientific collaboration network. This project explores the mathematical properties of web topology and network science, specifically illustrating how regular lattices transition to random networks.

## 🌟 Visualizing the Transition: Watts-Strogatz Rewiring

The animation below showcases the transition of a regular ring lattice network to a random network as the rewiring probability $p$ increases from $0.0$ to $1.0$:

![Watts-Strogatz Rewiring Transition](assets/ws-rewiring-animation.gif)

---

## 📖 Theoretical Background

### The Watts-Strogatz Model
The Watts-Strogatz model generates networks with **small-world properties**:
1. **Short Average Path Length**: Typical distances between any two nodes are small (scaling logarithmically with network size).
2. **High Clustering Coefficient**: Neighboring nodes have a high probability of being connected to each other, forming local cliques.

A regular ring lattice has high clustering but long path lengths. A random network has short path lengths but low clustering. The small-world regime occurs at intermediate values of rewiring probability $p$ (e.g., $p = 0.2$), where a few rewired edges act as "shortcuts" to dramatically decrease the path length while keeping local clustering high.

### SNAP ca-GrQc Collaboration Network
To evaluate these principles in a real-world context, this project analyzes the **ca-GrQc (General Relativity and Quantum Cosmology)** scientific collaboration network from Stanford's SNAP database:
- **Nodes**: 4,158 (authors)
- **Edges**: 13,428 (co-authored papers)
- **Average Path Length**: ~6.05 (demonstrating efficient global connectivity)
- **Clustering Coefficient**: 0.557 (signifying tightly-knit local research communities)

This combination of a short average path length and high clustering coefficient confirms that real-world scientific collaboration topologies naturally exhibit small-world behavior rather than a regular or purely random structure.

---

## 📁 Repository Structure

- 📓 **`small-world-networks.ipynb`**: Interactive Jupyter Notebook containing the Python implementation of the Watts-Strogatz model, calculations for path lengths/clustering coefficients, degree distribution plots, and sampled subgraphs.
- 📄 **`web-topology-paper.docx`**: Academic paper detailing the analysis, findings, and theoretical discussions.
- 📊 **`web-topology-presentation.pptx`**: PowerPoint presentation deck summarizing the project results.
- 🗃️ **`data/`**:
  - `CA-GrQc.txt`: Edge list representing the General Relativity collaboration network dataset.
- 🎨 **`assets/`**:
  - `ws-rewiring-animation.gif`: Generated GIF illustrating network topology change across varying rewiring probabilities.

---

## 🛠️ Installation and Setup

To run the notebook locally, follow these steps:

1. **Clone the repository**:
   ```bash
   git clone <your-github-repo-url>
   cd <repo-name>
   ```

2. **Install dependencies**:
   Make sure you have Python installed, then run:
   ```bash
   pip install networkx matplotlib pillow
   ```

3. **Run the Jupyter Notebook**:
   ```bash
   jupyter notebook small-world-networks.ipynb
   ```
