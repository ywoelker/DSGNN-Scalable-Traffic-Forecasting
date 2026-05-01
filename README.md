# DSGNN-Scalable-Traffic-Forecasting


## Overview

This repository contains the implementation accompanying our VLDB 2027 paper:

> "Small Graph is All You Need for Scalable Traffic Forecasting"

Traffic forecasting systems in real-world deployments face three persistent challenges:

- Incomplete and noisy observations
- Dynamically changing sensor infrastructures
- Scalability to large urban networks

Most existing approaches rely on fixed sensor graphs, limiting their ability to generalize beyond the training setup.
This project introduces DeepStateGNN, a framework designed to address these limitations through a compact latent representation that decouples learning from the physical sensor topology.

## Credits 

The code structure is based on the great benchmark repository of [LargeST](https://github.com/liuxu77/LargeST). We thank the auhtors of the repository and the attached paper for their great work in making our research structured and comparable!

## Key Idea

Instead of modeling traffic directly on a large and fixed sensor graph, we:

1. Compress observations into a small latent graph
2. Decompress predictions for arbitrary query locations

This allows:

- Generalization to unseen sensors
- Robustness to missing data
- Constant memory usage regardless of sensor count

## Architecture
DeepStateGNN consists of two main components:

1. Compression Stage

  - Maps sparse, noisy observations into a fixed-size latent graph
  - Independent of the number or identity of sensors

2. Query-Driven Decompression Stage

  - Generates predictions for any target location
  - Supports unseen sensors not present during training


## Benchmark Setting

We evaluate under realistic conditions:

- Fully observed sensor networks
- Randomly missing observations
- Unseen sensor scenarios

This setup reflects real-world deployment challenges often ignored in standard benchmarks.
