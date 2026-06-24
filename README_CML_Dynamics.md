# 🌀 Coupled Map Lattice (CML) & Nonlinear Dynamics

**Course: IDC621 | Term Paper 3 | Roll No: MS21107**

A computational exploration of **nonlinear dynamics and spatiotemporal chaos** using Coupled Map Lattices (CML) built on the logistic map. The project covers bifurcation theory, pattern formation, wave propagation, and chimera states.

---

## 📌 Project Overview

This notebook investigates how simple nonlinear maps, when coupled spatially, give rise to rich and complex emergent behaviors — from period-doubling cascades to fully developed spatiotemporal chaos. Six distinct simulations are implemented and visualized.

---

## 🔬 Simulations Implemented

### 1. Bifurcation Diagram of the Logistic Map
- Plots the classic bifurcation diagram for `r ∈ [2.5, 4.0]`
- Shows the period-doubling route to chaos
- Visualized with a plasma colormap on a black background for clarity

### 2. CML Evolution
- Basic Coupled Map Lattice simulation with the logistic map
- Coupling via nearest-neighbor averaging with coupling strength `ε`
- Spatiotemporal evolution visualized as a 2D heatmap (lattice point vs time)

### 3. Spatiotemporal Chaos — Four Pattern Types
Explores how varying coupling constant `ε` and initial conditions produce distinct dynamical regimes:

| Pattern | Coupling (ε) | Initial Condition |
|---|---|---|
| Space-regular, Time-regular | 0.05 | Uniform |
| Space-regular, Time-irregular | 0.10 | Random |
| Space-irregular, Time-regular | 0.50 | Random |
| Space-irregular, Time-irregular | 0.30 | Random |

### 4. CML Dynamical Behaviors
Four advanced CML behaviors simulated:

| Behavior | Description |
|---|---|
| **Frozen Pattern** | Lattice freezes — no temporal evolution |
| **Pattern Selection** | Moderate coupling selects a stable spatial pattern |
| **Synchronized Chaos** | High coupling leads to spatially uniform chaotic motion |
| **Brownian Motion** | Random noise drives stochastic diffusion across the lattice |

### 5. Traveling Waves in Coupled Oscillators
- Simulates a linear chain of 100 electromechanical oscillators
- Governed by Newton's second law with spring coupling and damping
- Initial wave-like displacement propagates as a traveling wave
- Visualized over 1000 time steps using finite-difference integration

### 6. Chimera States in CML
- Simulates coexistence of synchronized and desynchronized nodes in the same lattice
- Uses **nonlocal coupling** with a configurable coupling range
- Chimera states emerge naturally from random initial conditions
- Visualized as a spatiotemporal plasma plot

---

## ⚙️ Key Parameters

| Parameter | Description |
|---|---|
| `N` / `num_nodes` | Number of lattice/spatial nodes |
| `r` | Logistic map growth parameter (chaos for r > 3.57) |
| `epsilon` / `coupling_strength` | Strength of coupling between neighbors |
| `coupling_range` | Range of nonlocal interactions (chimera states) |
| `timesteps` | Number of simulation time steps |
| `noise` | Amplitude of random noise (Brownian motion) |

---

## 📊 Visualizations

- Bifurcation diagram (scatter plot, plasma colormap)
- 2D spatiotemporal heatmaps for CML evolution
- 2×2 subplot grids comparing different dynamical regimes
- Traveling wave displacement map
- Chimera state spatiotemporal plot

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** NumPy, Matplotlib
- **Environment:** Google Colab

---

## 📁 Repository Structure

```
├── termpaper3_ms21107.ipynb   # Full simulation notebook
└── README.md
```

---

## 🚀 How to Run

1. Open `termpaper3_ms21107.ipynb` in Google Colab.
2. Run all cells sequentially — no external dataset needed.
3. All plots render inline using Matplotlib.

---

## 👤 Author

**MS21107**
GitHub: [ritika3105](https://github.com/ritika3105)
