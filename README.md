# Hybrid-GNN-Cyber-Defense

Hybrid Graph Neural Network (GNN) and Reinforcement Learning (PPO)-based framework for dynamic attack graph prediction and adaptive cyber defense. This project integrates attack graph generation, graph representation learning, vulnerability-aware risk analysis, and intelligent defense policy optimization using cybersecurity benchmark datasets.

---

# Overview

Modern cyber infrastructures face increasingly complex attack propagation patterns that traditional static defense mechanisms struggle to handle effectively. This project proposes a hybrid cybersecurity framework combining:

- Graph Neural Networks (GNNs)
- Reinforcement Learning (PPO)
- Dynamic Attack Graph Analysis
- Adaptive Cyber Defense Strategies

The framework predicts vulnerable attack paths and dynamically learns optimal defense actions to minimize cyber risk in simulated network environments.

---

# Key Features

- Dynamic attack graph construction
- Vulnerability-aware graph representation learning
- Hybrid GNN architecture for attack prediction
- PPO-based adaptive cyber defense agent
- Automated cyber risk analysis
- Intelligent node protection and defense policy optimization
- Benchmark cybersecurity dataset integration
- Real-time attack propagation simulation
- Comparative evaluation with baseline methods

---

# Architecture

The proposed framework consists of:

1. Attack Graph Construction Module
2. Graph Feature Extraction
3. Graph Neural Network (GNN) Prediction Model
4. PPO-based Reinforcement Learning Defense Agent
5. Adaptive Defense Decision Engine
6. Evaluation and Performance Analysis Module

---

# Datasets Used

## National Vulnerability Database (NVD)
Used for:
- CVE vulnerability extraction
- CVSS-based risk scoring
- Vulnerability relationship modeling

Dataset:
- https://nvd.nist.gov/

## CIC-IDS2017
Used for:
- Network intrusion traffic analysis
- Attack behavior simulation
- Traffic pattern evaluation

Dataset:
- https://www.unb.ca/cic/datasets/ids-2017.html

---

# Technologies Used

- Python
- PyTorch
- PyTorch Geometric
- Stable-Baselines3
- NetworkX
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

---

# Methodology

## Step 1: Attack Graph Generation
Network vulnerabilities and attack paths are transformed into graph structures where:
- Nodes represent systems/assets
- Edges represent attack propagation paths

## Step 2: Graph Representation Learning
Graph Neural Networks learn:
- Node embeddings
- Vulnerability relationships
- Attack propagation patterns

## Step 3: Reinforcement Learning-Based Defense
The PPO agent learns:
- Optimal defense policies
- Node protection strategies
- Adaptive response actions

## Step 4: Cyber Defense Optimization
The framework dynamically minimizes:
- Attack spread
- Compromised nodes
- Network risk exposure

---

# Experimental Evaluation

The framework is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Policy Reward Stability
- Attack Prediction Performance
- Defense Efficiency

---

# Results

The proposed Hybrid GNN-PPO framework demonstrates:

- Improved attack graph prediction accuracy
- Better adaptive defense decision-making
- Reduced compromised nodes
- Enhanced policy learning stability
- Strong generalization across cybersecurity datasets

---

# Repository Structure

```bash
Hybrid-GNN-Cyber-Defense/
│
├── datasets/
├── preprocessing/
├── attack_graph/
├── gnn_models/
├── reinforcement_learning/
├── evaluation/
├── visualization/
├── results/
├── notebooks/
├── main.py
├── requirements.txt
└── README.md
