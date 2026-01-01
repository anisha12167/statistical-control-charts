# Statistical Control Charts (X-bar and R)

## Project Overview
This project focuses on implementing Statistical Process Control (SPC) using X-bar and R control charts.  
The objective is to analyze manufacturing measurement data and check whether the process is stable or not.

The project helps in identifying abnormal variations in the process and understanding whether corrective action is required.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Project Structure
statistical-control-charts/
│
├── statistical_control_charts.ipynb
├── manufacturing_measurements.csv
└── README.md

---

## Dataset Description
The dataset contains measurements collected from different manufacturing batches.

- **Batch**: Represents the subgroup number  
- **M1 to M5**: Five measurements taken for each batch  

Each batch has a subgroup size of **5**, which is used for calculating control limits.

---

## Methodology
- Imported the dataset using Pandas
- Calculated:
  - Subgroup mean (X-bar)
  - Subgroup range (R)
- Computed control limits using 3-sigma rules:
  - A2 = 0.577
  - D3 = 0
  - D4 = 2.114
- Plotted:
  - X-bar control chart
  - R control chart
- Identified out-of-control points
- Analyzed process stability

---

## Results and Interpretation
- Points outside control limits indicate possible assignable causes
- If the R chart is stable and the X-bar chart shows violations, it suggests a shift in process mean
- If the R chart is out of control, it indicates unstable process variability

These results help in monitoring manufacturing quality effectively.

---

## How to Run the Project
1. Clone or download the repository
2. Open `statistical_control_charts.ipynb` in Jupyter Notebook
3. Make sure the CSV file is in the same folder
4. Run all cells to view calculations and charts

---

## Key Learnings
- Understanding of Statistical Process Control concepts
- Practical implementation of X-bar and R charts
- Experience in data analysis and visualization using Python

---

## Author
**Anisha Saini**  
Aspiring Data Analyst
