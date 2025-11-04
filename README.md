# HyEdgeNet: Hierarchical Edge-Level Network Intrusion Detection

## Overview

HyEdgeNet transforms network traffic data into temporal graphs where nodes represent IP addresses and edges represent network flows. The system uses a two-stage hierarchical classification approach:

- **Stage 1**: Binary classification (Benign vs Attack)
- **Stage 2**: Multi-class attack type classification 

## Dataset
The Canadian Institute for Cybersecurity (CIC) designed this dataset for the development and evaluation of intrusion detection systems (IDS). 
**[CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)** contains network traffic captured over 5 days (Monday July 3, 2017 - Friday July 7,2017) with various attack scenarios

## Key Features

- **Temporal Graph Construction**: Converts CICIDS-2017 network traffic into time-windowed graphs (1-minute windows)
- **Dual-Level Classification**: Performs both graph-level and edge-level predictions
- **Hierarchical Learning**: Two-stage training pipeline with specialized optimizers and loss functions
- **Class Imbalance Handling**: 
  - Weighted BCE loss for Stage 1
  - Focal loss for Stage 2
  - Data augmentation for minority attack classes
- **Stratified Splitting**: Maintains balance across graph types and density categories
- **Rich Node Features**: 5 statistical features per node 
- **Comprehensive Edge Features**: 14 flow-level features
