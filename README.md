# RAKSHA-F

### Risk Assessment & Knowledge System for Hydrological Alerts – Flood

> **An AI-driven flood severity prediction and early-warning system for identifying potentially severe flood events using rainfall, hydrological, catchment, climatic, geographical, and demographic data.**

---

## Overview

**RAKSHA-F** is a machine learning-based flood risk assessment system focused on predicting whether a flood event is likely to develop into a **Severe Flood**.

The system integrates historical flood events with rainfall characteristics, gauge-level information, catchment morphology, climate variables, geographical attributes, and population-related features.

A key objective of RAKSHA-F is to evaluate whether a model trained on historical river gauges can **generalize to completely unseen gauges**. This is achieved through a gauge-based train-test strategy and **GroupKFold cross-validation**, providing a more realistic evaluation than a conventional random event-level split.

---

## Problem Statement

Flood severity can vary significantly across locations depending on rainfall accumulation, catchment characteristics, climatic conditions, and local hydrological behavior.

Traditional classification approaches may perform well when training and testing data originate from the same locations, but this does not necessarily demonstrate that the model can generalize to new river gauges.

RAKSHA-F addresses this challenge by investigating:

> **Can machine learning identify potentially severe flood events using information available for early warning while generalizing to previously unseen river gauges?**

---

## Key Objectives

- Predict **Flood** vs **Severe Flood** events.
- Develop an early-warning-oriented machine learning pipeline.
- Capture rainfall accumulation and rainfall-duration patterns.
- Integrate hydrological, catchment, climatic, geographical, and demographic information.
- Evaluate generalization across unseen river gauges.
- Analyze the trade-off between severe-flood detection and false alarms.
- Develop an interpretable and deployable flood-risk prediction system.

---

## System Architecture

```text
                  INDOFLOODS DATA
                        │
                        ▼
              Data Integration
                        │
                        ▼
               Data Preprocessing
                        │
                        ▼
             Feature Engineering
                        │
                        ▼
            Gauge-Based Data Split
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
        Training Gauges      Unseen Gauges
              │                   │
              ▼                   │
       GroupKFold CV               │
              │                   │
              ▼                   │
       Model Selection             │
              │                   │
              ▼                   │
       Threshold Selection         │
              │                   │
              └─────────┬─────────┘
                        ▼
                Final Evaluation
                        │
                        ▼
              Flood Risk Prediction
