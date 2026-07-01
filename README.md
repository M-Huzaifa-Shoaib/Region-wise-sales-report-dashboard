# 📊 Region-Wise Sales Performance Dashboard

An interactive Excel dashboard tracking sales executive performance across regions, built using **PivotTables**, **PivotCharts**, **Slicers**, and **Form Control Checkboxes** for dynamic, selective filtering.

![Sales Dashboard Overview](images/01-sales-dashboard-overview.png)

---

## 📌 Project Overview

This dashboard analyzes a company's regional sales data to answer a key operational question: **which sales executives are hitting their targets, and which are falling behind?**

It presents four linked views side by side:
- **Top 5 Sales Executives** by total sales
- **Bottom 5 Sales Executives** by total sales
- **Target Hit %** per executive
- **% Away From Target** per executive

A region slicer (Chennai, Delhi, Mumbai, Nagpur, Patna, Pune, Ranchi, Surat) lets users filter the entire report by region — with fine-grained control over which tables respond to it.

---

## 🔧 Tools & Skills Used

| Feature | Skill Demonstrated |
|---|---|
| PivotTables | Aggregating and ranking sales data (Top 5 / Bottom 5, % calculations) |
| PivotCharts | Bar chart, donut chart, and line chart visualizations |
| Slicers | Region-based interactive filtering |
| Form Control Checkboxes + Cell Linking | Selectively connecting/disconnecting individual tables from the slicer |
| Dashboard Layout Design | Clean, presentation-ready single-page report |

---

## 🎛️ Key Feature: Selective Slicer Control

Each of the four tables has its own **checkbox** above it. This was the core interactive design challenge of this project:

- Each checkbox is linked to a cell via **Form Control** properties
- That linked cell feeds into a condition (checked via helper logic) controlling whether that specific PivotTable is connected to the region slicer
- **Result:** a user can choose exactly which table(s) respond when they filter by region — e.g. compare Top 5 performers in Delhi while keeping the Bottom 5 table showing company-wide data

This turns a standard slicer (which normally filters everything at once) into a much more flexible, user-controlled reporting tool.

---

## 📈 Visualizations Included

- **Horizontal bar chart** — Total sales of Top 5 executives
- **Donut chart** — Percentage share of target hit across executives
- **Line chart** — Percentage away from target, trended across executives

---

## 📁 Repository Structure

```
sales-dashboard/
├── README.md
├── images/                # Dashboard screenshot(s)
├── data/                  # Sample/dummy sales data
└── excel/
    └── Sales_Dashboard.xlsx   # Full workbook
```

> **Note:** This project used a pre-cleaned dataset (data cleaning was not part of this exercise — the focus was on PivotTable/PivotChart design and interactive slicer control). Data used is anonymized/synthetic for learning purposes.

---

## 🚀 What I Learned

- Building multiple linked PivotTables/PivotCharts from a single data source
- Using Form Controls (checkboxes) with cell linking to create conditional, user-controlled interactivity — beyond what a standard slicer offers out of the box
- Designing a compact, single-screen executive dashboard that's easy to scan at a glance

---

## 📬 Contact

If you'd like to discuss this project or see a live walkthrough, feel free to connect with me on [LinkedIn](#) or reach out directly.
