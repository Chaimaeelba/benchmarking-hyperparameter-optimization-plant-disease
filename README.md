# Plant Disease Detection & HPO Benchmarking

## Overview
This project focuses on benchmarking hyperparameter optimization (HPO) methods and proxy data selection techniques for plant disease detection using deep learning.

We address three key challenges:
- The lack of real-world plant disease datasets
- The high computational cost of HPO benchmarking
- The lack of stability evaluation in HPO methods

---

## Dataset
We built a real-world apple leaf disease dataset collected from:
- Web scraping
- PlantDoc (cleaned and re-labeled)
- Open-source datasets

The dataset contains **6 classes**:
- Healthy
- Powdery Mildew
- Rust
- Scab
- Mosaic
- Frog Eye Leaf Spot

---

##  Model
We use **EfficientNetB0** with transfer learning from ImageNet.

---

##  Key Contributions

### 1. Proxy Data Selection (Coreset)
A novel method combining:
- HDBSCAN (density-based clustering)
- K-Means (coverage enhancement)

✔ Reduces training cost by **60%+**

---

### 2. Hyperparameter Optimization Benchmark
We compare 6 metaheuristic algorithms:
- Genetic Algorithm (GA)
- Differential Evolution (DE)
- Particle Swarm Optimization (PSO)
- Ant Colony Optimization (ACO)
- Firefly Algorithm (FA)
- Grey Wolf Optimizer (GWO)

Evaluation criteria:
- Accuracy
- Convergence speed
- Stability across multiple runs

---

##  Key Results
- Best method: **Differential Evolution (DE)**
- Highest accuracy: **95.36%**
- Lowest variance: **σ = 0.0017**
- Proxy dataset matches full dataset performance while reducing computation by 60%+

---

## Conclusion
This work shows that:
- Smart data selection can replace full dataset training
- Stability is as important as accuracy in HPO
- Proxy-based benchmarking makes large-scale experiments feasible
