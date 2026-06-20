# url-security-engine
# URL Security Intelligence Engine

## Overview
This project is a browser-based simulation system for analyzing URL safety using feature-based risk scoring, probabilistic modeling, and adversarial robustness testing.

It is designed as an educational prototype to understand how modern security systems evaluate uncertain or potentially malicious URLs.

---

## Core Functionality

- URL risk classification (Safe / Suspicious / High Risk)
- Feature-based scoring model using weighted signals
- Sigmoid-based probability mapping
- Explanation layer for human-readable reasoning
- Confidence estimation for prediction uncertainty
- Adversarial testing using URL mutation simulation
- Visualization of model stability

---

## System Design

### 1. Feature Extraction
Extracts signals from URLs such as:
- login / verify / account patterns
- financial keywords (bank, password)
- suspicious structural patterns

### 2. Risk Model
A simplified logistic regression model is used:
- weighted feature aggregation
- sigmoid activation for probability output

### 3. Trust Layer
Known domains (e.g., Google, GitHub) are assigned low baseline risk.

### 4. Explainability Layer
The system converts internal signals into human-readable reasoning.

### 5. Adversarial Testing
Generates modified versions of URLs to test model stability.

---

## Visualization
The adversarial module displays a bar graph representing:
- Risk variation across URL mutations
- Model sensitivity to input changes

---

## Limitations
- No real-world phishing dataset training
- Rule-based feature extraction
- Simplified probabilistic model
- Confidence is heuristic-based

---

## Purpose
This project is intended for learning and demonstrating:
- basic ML-style reasoning
- cybersecurity feature analysis
- explainable AI concepts
- adversarial robustness intuition