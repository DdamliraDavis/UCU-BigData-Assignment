@"
# UCU Big Data Analytics Assignment
## DSC8201 — MSDS | Customer Segmentation of a Mobile Money Platform

### Author
D and S — Uganda Christian University

### Dataset
Download the dataset from Mendeley Data:
**Synthetic Mobile Money Transaction Dataset**
Place the CSV file at: `data/synthetic_mobile_money_transaction_dataset.csv`

### Setup
1. Install Python 3.13 and Java 17
2. Install dependencies:
3. Download winutils.exe for Windows and place at `C:\hadoop\bin\`

### Running the notebooks
Run in this order — wait for each to complete before starting the next:
1. `task3_data_processing_windows.ipynb` — Batch and streaming processing
2. `task4_ml_pipeline_windows.ipynb` — ML pipeline and model training
3. `task5_analysis_insights_windows.ipynb` — Analysis and insights

### Scenario
* Role: Marketing Strategist
* Context: Private FinTech Company
* Task: Customer Segmentation using K-Means Clustering (Spark MLlib)
"@ | Out-File -FilePath README.md -Encoding utf8
