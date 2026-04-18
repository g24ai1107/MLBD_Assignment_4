# Assignment 4 – Clustering, Web Search & PageRank

## Overview

This project implements three important concepts from data engineering and information retrieval:

1. Clustering Algorithms**

   * Farthest-First Traversal (k-center)
   * K-Means++ Initialization

2. Web Search Engine**

   * Inverted Index
   * TF-IDF based ranking

3. PageRank Algorithm**

   * Implemented using iterative computation
   * Spark-based logic (with Python fallback for execution)

---

## Project Structure

```
Assignment 4 - Datasets/
│
├── graph/
│   ├── small.txt
│   └── whole.txt
│
├── Q1- UCI Spam clustering/
│   ├── spambase.data
│   ├── spambase.names
│   └── spambase.DOCUMENTATION
│
├── Q2- webSearch/
│   ├── webpages/
│   ├── actions.txt
│   └── answers.txt
│
├── assgn_4.ipynb        
└── README.md
```

---

## Part 1: Clustering

### Objective

* Select optimal cluster centers
* Minimize average squared distance (k-means objective)

### Key Functions

* `load_data()` – Reads dataset
* `k_center()` – Farthest-first clustering
* `kmeans_pp()` – Smart initialization
* `kmeans_objective()` – Computes clustering cost

---

## Part 2: Web Search Engine

### Features

* Inverted Index creation
* Stop-word removal
* Word normalization (case + plural handling)
* TF-IDF based ranking

### Components

* `PageEntry` – Represents a webpage
* `WordEntry` – Stores word positions
* `InvertedIndex` – Maps words to pages
* `SearchEngine` – Handles queries


---

## Part 3: PageRank

### Description

Implements PageRank algorithm using iterative updates:

* β (damping factor) = 0.8
* Iterations = 40

### Output

* Top 5 nodes with highest rank
* Bottom 5 nodes with lowest rank

### Note

Due to Java compatibility issues on macOS (Java 17+), Spark execution encountered runtime errors.
To ensure correctness, a **Python-based implementation** of PageRank was also developed following the same logic.

---


## Results

* Clustering outputs include execution time and objective values
* Search engine returns relevant pages using TF-IDF
* PageRank outputs ranked nodes based on importance

---



