# Zero-Day Intrusion Detection System using Graph Neural Networks and Explainable AI

A Graph Neural Network (GNN) based intrusion detection system built to identify previously unseen (zero-day) cyberattacks from network traffic, with explainable predictions so that security analysts can understand *why* traffic was flagged.

**Summer Internship Project — RV University, Bengaluru (June 2025 – July 2025)**
**Parveen** · B.Tech CSE (Artificial Intelligence & Machine Learning), 2023–2027

## Overview

Traditional intrusion detection systems rely on known attack signatures, so they struggle with new, unseen attacks. This project represents network traffic as a graph — hosts/flows as nodes and their interactions as edges — and learns patterns of normal and malicious behaviour using a Graph Attention Network (GAT). GNNExplainer is then used to identify the features and connections that most influenced each prediction, making the model's decisions interpretable.

## Tech Stack

- **Language:** Python
- **Graph ML:** PyTorch, PyTorch Geometric (Graph Attention Networks)
- **Explainable AI:** GNNExplainer
- **Data:** Network traffic datasets — CIC-IDS2017 and TON_IoT
- **Domain:** Network Security, Intrusion Detection

## Project Structure

| File | Description |
| --- | --- |
| `Preprocess.ipynb` | Data cleaning and preprocessing of the network traffic datasets |
| `graph_construction.py` | Converts preprocessed traffic data into graph representations |
| `train_gat.py` | Trains the Graph Attention Network model for intrusion detection |
| `xai_phase5.py` | Explainability phase using GNNExplainer to interpret predictions |
| `cic_ids_2017_explanations.csv` | Explanation outputs for the CIC-IDS2017 dataset |
| `ton_iot_explanations.csv` | Explanation outputs for the TON_IoT dataset |
| `gat_cicids.pt` / `gat_toniot.pt` | Trained model weights for the two datasets |

## Approach

1. **Preprocessing** — clean and prepare CIC-IDS2017 and TON_IoT network traffic data.
2. **Graph construction** — model network entities and their interactions as nodes and edges.
3. **GAT training** — train a Graph Attention Network to classify traffic and detect anomalous, previously unseen attack patterns.
4. **Explainability** — apply GNNExplainer to surface the influential features behind flagged traffic, supporting analyst trust and investigation.

## Key Ideas

- Graph representations capture relationships between hosts and flows that flat, row-wise models miss.
- Attention helps the model weigh the most relevant neighbouring connections when judging a node.
- Explainability is essential in security tooling: a detection without a reason is hard to act on.

## Author

**Parveen** — [GitHub](https://github.com/parveen-05) · [LinkedIn](https://www.linkedin.com/in/parveen-rt-0332682b2/) · [Portfolio](https://portfolio-ten-umber-69.vercel.app/)
