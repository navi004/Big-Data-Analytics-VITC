
# 💊 Medical Supplement Optimization – Linear Programming

## 🧠 Problem Statement
A patient needs to meet specific daily nutritional requirements using a combination of available medical supplements or vitamin tablets. Each supplement contains varying quantities of vitamins and minerals and has a cost associated per tablet.

The objective is to **minimize the total daily cost** while **meeting or exceeding the required intake** of:
- Vitamin C
- Iron
- Calcium
- Omega-3
- Vitamin D

The dataset contains:
- Nutrient content of 6 medicines (per tablet)
- Cost per tablet
- Minimum daily nutrient requirements for the patient

We will use **Linear Programming (LP)** to find the optimal combination.


---


## 📊 Supplement Data (per tablet)

| index       |   Vitamin C (mg) |   Iron (mg) |   Calcium (mg) |   Omega-3 (mg) |   Vitamin D (IU) |   Daily Cost (₹) |
|:------------|-----------------:|------------:|---------------:|---------------:|-----------------:|-----------------:|
| ImmunoBoost |               60 |           5 |            200 |            300 |              400 |               25 |
| NeuroMax    |               30 |          10 |            100 |            200 |              100 |               18 |
| CardioCare  |               20 |          20 |             80 |            100 |              200 |               20 |
| LiverX      |               10 |           5 |             30 |            400 |              100 |               15 |
| BoneFlex    |                0 |           3 |            500 |              0 |              800 |               22 |
| VisionPlus  |               80 |           2 |            100 |            150 |              300 |               30 |

## 📋 Daily Nutrient Requirements

| index          |   Min Requirement |
|:---------------|------------------:|
| Vitamin C (mg) |                75 |
| Iron (mg)      |                18 |
| Calcium (mg)   |               600 |
| Omega-3 (mg)   |               500 |
| Vitamin D (IU) |               800 |


---

