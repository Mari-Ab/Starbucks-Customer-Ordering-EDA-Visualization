# Starbucks Customer Ordering EDA & Visualization

![image](http://res.cloudinary.com/ybmedia/image/upload/c_scale,e_improve,f_auto,q_auto,w_1.0/v1/m/c/d/cd89d67cd0f1ad651776bf7f29e4d073dfc1cd0b/thumb_16x9/24-facts-know-starbucks.jpg)

Exploratory Data Analysis (EDA) and data visualization of **100,000 Starbucks customer transactions** across a two-year period (**2024–2025**), examining purchasing behavior across digital and physical retail channels.

---

## 📌 Project Overview

This notebook explores how customers interact with Starbucks ordering channels over time and across store formats, covering:

- **Channel Performance:** Comparing order volume, total spend, and channel preferences across digital and physical channels.
- **Temporal Trends:** Identifying hourly peaks, day-of-week patterns, and year-over-year shifts between 2024 and 2025.
- **Product & Category Insights:** Reviewing drink categories, food pairings, and ordering patterns.
- **Customer Behavior & Fulfillment:** Analyzing loyalty engagement, fulfillment time, and customer satisfaction across store types.

---

## 📂 Repository Structure

```text
├── README.md                                 # Project documentation
├── requirements.txt                          # Python dependencies
└── starbucks-customer-ordering-eda.ipynb     # Jupyter Notebook for data cleaning, EDA, and visualizations
```
---

## 🛠️ Technologies & Libraries

- **Python** (`pandas`, `numpy`) for data cleaning, feature engineering, and aggregation
- **Data Visualization** (`matplotlib`, `seaborn`) for statistical plots and multi-dimensional comparisons
- **Jupyter Notebook** for interactive analysis and storytelling

---

## 📈 Key Visualizations

### 1. Average Satisfaction by Order Channel (2024–2025)

![image](https://www.kaggleusercontent.com/kf/374462795/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2In0..39fSN1VXJ_MSQlE_Ws2oAQ.9aOytf1r0V4aqw6wXUNqAWyRCFTSf4eluCFzc5L5LMgOjkoohC-ogio40HNuNC-lWVJXRTFW03qmSd4JsLrOJG_Hxgm5TArjUeithrZvn4Us89C7EHggYj5qaoMxk0_jR3xmovAbal5JctshapF76JSSStGKsduDrCD-8LKKxuIfoRO2Y12hCMmnSZOuKrR6vpzOChWjQCHcs1cGlCCs9QGZ0bpYn5IbhPPop9jLCLfkm8oTwldEQcXhDZeoxvbTrVgu0_cTkpZ5Cu7Wh3hn4MaySVMAVKmAB9HmG3spq3BZmigyywrI51rT49rDXyq56k2smlsmGWObVExrq2C6rGrQakgtFVbyD_gNl694IDVumHfVd7mKGH-Htkueqow1zZupRG0_gBAQxrs6ZwQw_8tN9j7y4uoer-wi7TdUUfiRvUJURgnyKF29Mh3VxcMpq1ru5wxK5aMY_J2WdXDrHNrfhgPCLq6_U1puvx_PANrHuSToy9CmF8o3bX0sI8E_qmr-ck7siAqSz3dxoJAC4FWro4l7NxXr1PJ6eRlAClgpCNSqFqeBbUZrLGzRb0s9vxdRWo7NInLAAyMlRSeOJ_zBjT-ePjnMzGv8etXhLVZliyvlaq08qIJ-NcYQ_45H-LXGfKzYgYYDFc8vAWziQA.Y6Ln7QVWsJKM7aeF_UlvZw/__results___files/__results___89_0.png)

### 2. Peak Ordering Hours 

![image](https://www.kaggleusercontent.com/kf/374462795/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2In0..39fSN1VXJ_MSQlE_Ws2oAQ.9aOytf1r0V4aqw6wXUNqAWyRCFTSf4eluCFzc5L5LMgOjkoohC-ogio40HNuNC-lWVJXRTFW03qmSd4JsLrOJG_Hxgm5TArjUeithrZvn4Us89C7EHggYj5qaoMxk0_jR3xmovAbal5JctshapF76JSSStGKsduDrCD-8LKKxuIfoRO2Y12hCMmnSZOuKrR6vpzOChWjQCHcs1cGlCCs9QGZ0bpYn5IbhPPop9jLCLfkm8oTwldEQcXhDZeoxvbTrVgu0_cTkpZ5Cu7Wh3hn4MaySVMAVKmAB9HmG3spq3BZmigyywrI51rT49rDXyq56k2smlsmGWObVExrq2C6rGrQakgtFVbyD_gNl694IDVumHfVd7mKGH-Htkueqow1zZupRG0_gBAQxrs6ZwQw_8tN9j7y4uoer-wi7TdUUfiRvUJURgnyKF29Mh3VxcMpq1ru5wxK5aMY_J2WdXDrHNrfhgPCLq6_U1puvx_PANrHuSToy9CmF8o3bX0sI8E_qmr-ck7siAqSz3dxoJAC4FWro4l7NxXr1PJ6eRlAClgpCNSqFqeBbUZrLGzRb0s9vxdRWo7NInLAAyMlRSeOJ_zBjT-ePjnMzGv8etXhLVZliyvlaq08qIJ-NcYQ_45H-LXGfKzYgYYDFc8vAWziQA.Y6Ln7QVWsJKM7aeF_UlvZw/__results___files/__results___42_0.png)

### 3. The Digital Venti Effect: High-Spend Rate & Customizations by Channel
![image](https://www.kaggleusercontent.com/kf/374462795/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2In0..39fSN1VXJ_MSQlE_Ws2oAQ.9aOytf1r0V4aqw6wXUNqAWyRCFTSf4eluCFzc5L5LMgOjkoohC-ogio40HNuNC-lWVJXRTFW03qmSd4JsLrOJG_Hxgm5TArjUeithrZvn4Us89C7EHggYj5qaoMxk0_jR3xmovAbal5JctshapF76JSSStGKsduDrCD-8LKKxuIfoRO2Y12hCMmnSZOuKrR6vpzOChWjQCHcs1cGlCCs9QGZ0bpYn5IbhPPop9jLCLfkm8oTwldEQcXhDZeoxvbTrVgu0_cTkpZ5Cu7Wh3hn4MaySVMAVKmAB9HmG3spq3BZmigyywrI51rT49rDXyq56k2smlsmGWObVExrq2C6rGrQakgtFVbyD_gNl694IDVumHfVd7mKGH-Htkueqow1zZupRG0_gBAQxrs6ZwQw_8tN9j7y4uoer-wi7TdUUfiRvUJURgnyKF29Mh3VxcMpq1ru5wxK5aMY_J2WdXDrHNrfhgPCLq6_U1puvx_PANrHuSToy9CmF8o3bX0sI8E_qmr-ck7siAqSz3dxoJAC4FWro4l7NxXr1PJ6eRlAClgpCNSqFqeBbUZrLGzRb0s9vxdRWo7NInLAAyMlRSeOJ_zBjT-ePjnMzGv8etXhLVZliyvlaq08qIJ-NcYQ_45H-LXGfKzYgYYDFc8vAWziQA.Y6Ln7QVWsJKM7aeF_UlvZw/__results___files/__results___34_0.png)

### 4. Store Performance by Location Type: Urban vs. Suburban vs. Rural
![image](https://www.kaggleusercontent.com/kf/374462795/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2In0..39fSN1VXJ_MSQlE_Ws2oAQ.9aOytf1r0V4aqw6wXUNqAWyRCFTSf4eluCFzc5L5LMgOjkoohC-ogio40HNuNC-lWVJXRTFW03qmSd4JsLrOJG_Hxgm5TArjUeithrZvn4Us89C7EHggYj5qaoMxk0_jR3xmovAbal5JctshapF76JSSStGKsduDrCD-8LKKxuIfoRO2Y12hCMmnSZOuKrR6vpzOChWjQCHcs1cGlCCs9QGZ0bpYn5IbhPPop9jLCLfkm8oTwldEQcXhDZeoxvbTrVgu0_cTkpZ5Cu7Wh3hn4MaySVMAVKmAB9HmG3spq3BZmigyywrI51rT49rDXyq56k2smlsmGWObVExrq2C6rGrQakgtFVbyD_gNl694IDVumHfVd7mKGH-Htkueqow1zZupRG0_gBAQxrs6ZwQw_8tN9j7y4uoer-wi7TdUUfiRvUJURgnyKF29Mh3VxcMpq1ru5wxK5aMY_J2WdXDrHNrfhgPCLq6_U1puvx_PANrHuSToy9CmF8o3bX0sI8E_qmr-ck7siAqSz3dxoJAC4FWro4l7NxXr1PJ6eRlAClgpCNSqFqeBbUZrLGzRb0s9vxdRWo7NInLAAyMlRSeOJ_zBjT-ePjnMzGv8etXhLVZliyvlaq08qIJ-NcYQ_45H-LXGfKzYgYYDFc8vAWziQA.Y6Ln7QVWsJKM7aeF_UlvZw/__results___files/__results___70_0.png)
---
## 📊 Workflow Highlights

1. **Data Cleaning & Feature Engineering:** Parsing timestamps, handling edge cases, and deriving time-based, channel, and order features.
2. **Exploratory & Multi-Dimensional Analysis:** Comparing distributions, trends, and store/channel performance with custom visualizations.
3. **Key Takeaways:** Summarizing operational and customer insights from the 2024–2025 order data.

---

## 👤 Author

**Marjan Abdi** — [GitHub](https://github.com/Mari-Ab)
